---
layout:     post
title:      IOMAP 写路径与回写
subtitle:   
date:       2026-12-04
author:     icecube
header-img: img/bluelinux.jpg
catalog: true
tags:
  - fs
---

> **源码基线更新（2026-12-04）**：本文行号已按 `/sdd/erofs/linux-stable` 重新校正，共 3 处。
> 相对课程原基线 7.4.0-rc1 的语义变化：

* `iomap_begin` / `iomap_end` 作为 FS 侧回调名仍用于描述语义，但当前树已不通过 `struct iomap_ops` 槽位调用，而是由 `DEFINE_IOMAP_ITER_NEXT_END()` 打包。

---

# 04 · 写路径与回写：为什么「写」之前要先「读」

> 前置知识：前三篇的映射语义与迭代协议；03 篇的 ifs 位图与「pending 计数移交」思路；   
>
> page cache 的 dirty / writeback / uptodate 三态    
> 难度：高级  
> 预计阅读时间：40 分钟

---

## 正文内容

### 1. 入口：`iomap_file_buffered_write()`

`fs/iomap/buffered-io.c`，FS 的 `.write_iter` 通常就调它：

```c
struct iomap_iter iter = {
	.inode	= iocb->ki_filp->f_mapping->host,
	.pos	= iocb->ki_pos,
	.len	= iov_iter_count(i),
	.flags	= IOMAP_WRITE,          /* ← 关键：告诉 FS 这是写，可能需要分配 */
	.private = private,
};
...
if (iocb->ki_flags & IOCB_NOWAIT)
	iter.flags |= IOMAP_NOWAIT;
if (iocb->ki_flags & IOCB_DONTCACHE)
	iter.flags |= IOMAP_DONTCACHE;

while ((ret = iomap_iter(&iter, ops)) > 0)
	iter.status = iomap_write_iter(&iter, i, write_ops);

if (unlikely(iter.pos == iocb->ki_pos))
	return ret;
ret = iter.pos - iocb->ki_pos;      /* ← 返回值 = 实际推进了多少 */
iocb->ki_pos = iter.pos;
```

三个要点：

1. **`IOMAP_WRITE` 是 FS 侧分配块的开关**。同一个 `iomap_begin`，收到 `IOMAP_WRITE` 时可能要分配块/返回 delalloc/unwritten，没收到时只要求「如实报告现在有什么」。
2. **`IOCB_*` 到 `IOMAP_*` 的转换在这里发生**，FS 不直接看 kiocb。
3. **返回值不是「写了多少」，而是「iter 推进了多少」**——因为推进量就是成功进入 page cache 的字节数，短写自然体现为较小的返回值。

### 2. `iomap_write_iter()`：真正搬字节的循环

`buffered-io.c`。骨架：

```
do {
	chunk = mapping_max_folio_size(mapping);      /* ① 单 folio 上限 */
	offset = iter->pos & (chunk - 1);
	bytes = min(chunk - offset, iov_iter_count(i));
	balance_dirty_pages_ratelimited_flags(...);    /* ② 限流 */
	bytes = min(bytes, iomap_length(iter));        /* ③ 不越过当前映射 */

	fault_in_iov_iter_readable(i, bytes);          /* ④ 先把用户页刷进来 */

	status = iomap_write_begin(iter, write_ops, &folio, &offset, &bytes);
	if (iter->iomap.flags & IOMAP_F_STALE) break;  /* ⑤ 映射失效，重取 */

	copied = copy_folio_from_iter_atomic(folio, offset, bytes, i);
	written = iomap_write_end(...) ? copied : 0;

	i_size_write(...) / pagecache_isize_extended(...);  /* ⑥ 更新 i_size */
	__iomap_put_folio(...);

	if (written == 0) { ... chunk /= 2; goto retry; }   /* ⑦ 短写退避 */
	else iomap_iter_advance(iter, written);
} while (iov_iter_count(i) && iomap_length(iter));
```

逐条说为什么：

- **① `chunk`**：一次最多写一个 folio（`mapping_max_folio_size`），这是 large folio 的粒度上限。

- **④ `fault_in_iov_iter_readable()` 必须在 `iomap_write_begin()` 之前**。  

  注释解释得很清楚：**要写的目的页可能正是要读的源页**，如果先拿了 folio 锁再去缺页，就会自己等自己。顺序反了是死锁。

- **⑤ STALE 检查在 write_begin 之后**：`iomap_write_begin()` 里若发现 `iomap_valid()` 返回 false 就打 STALE 并放弃 folio，这里直接 `break` 回到迭代器重取映射（02 篇第 7 节）。

- **⑦ 短写的退避很有意思**：`iomap_write_end()` 可能拒绝这次写（返回 false），于是 `written = 0`；处理办法是**把 chunk 减半再重试**（`chunk /= 2`，并把 bytes 收敛到 `copied`）。这是用「减小粒度」来绕开内存压力/竞争导致的短拷贝，而不是直接报错。

### 3. `iomap_write_begin()`：拿 folio、验映射、裁范围

`buffered-io.c`，顺序是：

1. `__iomap_get_folio()` 取 folio（`write_ops->get_folio` 可覆盖）；
2. **`iomap_valid()` 校验**，失效 → 打 STALE → 放 folio → 返回；
3. 若 folio 起点在 `iter->pos` 之后，先 advance 过去；
4. `iomap_trim_folio_range()` 裁到 folio 内；
5. 分三岔：INLINE → `iomap_write_begin_inline()`；带 `IOMAP_F_BUFFER_HEAD` → 退回 `__block_write_begin_int()`；否则 → `__iomap_write_begin()`。

第 5 岔里 `IOMAP_F_BUFFER_HEAD` 那条是**兼容老文件系统的逃生通道**：仍然允许用 buffer_head 做 write_begin，i_blocksize 与 folio 对齐的旧 FS 可以渐进迁移。

### 4. `__iomap_write_begin()`：核心的 read-modify-write

`buffered-io.c`。这就是标题里「写之前为什么要读」的答案所在。

**为什么必须读？** 因为 folio 是整块缓存单位，而这次写可能只覆盖 folio 的一部分（甚至只覆盖一个块的一部分）。  

没被覆盖的部分必须保持正确内容——要么从盘上读进来，要么确认为零。**不读就写，等于用垃圾填充文件的其余部分。**

它的优化有三条，都在进入真正的读之前：

```c
/* ① 全覆盖就不用管 per-block 状态（buffered-io.c） */
if (!(iter->flags & IOMAP_UNSHARE) && pos <= folio_pos(folio) &&
    pos + len >= folio_next_pos(folio))
	return 0;

/* ② 整 folio 已 uptodate，不用读（） */
if (folio_test_uptodate(folio))
	return 0;

/* ③ 这个块区间将被这次写完全覆盖 → 跳过填零/读（） */
if (!(iter->flags & IOMAP_UNSHARE) && from <= poff && to >= poff + plen)
	continue;
```

第 ③ 条是**性能关键**：一次顺序大块写，虽然要写 folio 的一部分，但每个块都会被完整覆盖，于是**一个字节都不用从盘上读**——这就是「顺序写不产生读 I/O」的实现位置。反过来说，随机小写入（4K 随机写）就躲不过第 ③ 条，必须真读，这就是 RMW 开销的来源。

真读的那一支也有两个细节：

- `IOMAP_NOWAIT` 下**直接返回 `-EAGAIN`**：异步路径不允许因为 RMW 而阻塞在盘 I/O 上。
- **优先用 `write_ops->read_folio_range()`**，没有就用 `iomap_bio_read_folio_range_sync()`。    

  注意这里是 **sync** 版本——与读路径不同，写路径的 RMW 读必须是同步的（`iomap.h` 的注释明确写了 "The read must be done synchronously"），因为要立刻接着往这个 folio 里拷数据。

### 5. `iomap_write_end()`：uptodate 与 dirty 是两件事

`buffered-io.c`：

```c
static bool __iomap_write_end(struct inode *inode, loff_t pos, size_t len,
		size_t copied, struct folio *folio)
{
	flush_dcache_folio(folio);

	if (unlikely(copied < len && !folio_test_uptodate(folio)))
		return false;                                  /* ① 拒绝 */
	iomap_set_range_uptodate(folio, offset_in_folio(folio, pos), len);
	iomap_set_range_dirty(folio, offset_in_folio(folio, pos), copied);
	filemap_dirty_folio(inode->i_mapping, folio);
	return true;
}
```

- **uptodate 标 `len`，dirty 标 `copied`**——这是两个不同的范围：uptodate 表示「内容与盘上一致」，dirty 表示「需要回写」。这正好对应 ifs 位图里的两组 bit（03 篇第 5 节）。
- **① 短写 + folio 非 uptodate → 整个拒绝**。注释说得很直白：如果只写了一半而 folio 还没 uptodate，那么之后一次 read_folio 会用盘上的旧内容**覆盖掉我们刚写的半个块**。与其留下不一致状态，不如把这次写当成 0 字节，让上层整段重来（配合第 2 节的 `chunk /= 2` 退避）。
- INLINE 分支反过来：`memcpy` 把数据拷回 `iomap_inline_data(iomap, pos)`，然后 `mark_inode_dirty()`——**内联数据的「回写」就是标记 inode 脏**，没有 folio 回写这回事。

### 6. `iomap_write_ops`：FS 在写路径上的四个扩展点

`include/linux/iomap.h`：

```c
struct iomap_write_ops {
	struct folio *(*get_folio)(struct iomap_iter *iter, loff_t pos, unsigned len);
	void (*put_folio)(struct inode *inode, loff_t pos, unsigned copied, struct folio *folio);
	bool (*iomap_valid)(struct inode *inode, const struct iomap *iomap);
	int (*read_folio_range)(const struct iomap_iter *iter, struct folio *folio,
			loff_t pos, size_t len);
};
```

| 回调                      | 覆盖什么                                 | 典型用途                                   |
| ------------------------- | ---------------------------------------- | ------------------------------------------ |
| `get_folio` / `put_folio` | folio 的获取与释放（含解锁、dirty 记账） | 需要特殊 folio 生命周期的 FS               |
| `iomap_valid`             | 判断缓存映射是否仍有效                   | XFS（inode seq）、ext4（`i_es_seq`）、ntfs |
| `read_folio_range`        | RMW 的「读」这一半怎么取数               | 非块设备后端、需要加解密/校验的场景        |

注意它与 `iomap_ops` 的分工：**`iomap_ops` 回答「在哪」，`iomap_write_ops` 回答「怎么拿/怎么验/怎么读」**。   

只读 FS 两个都不需要写路径这套东西（EROFS 就没有 `iomap_write_ops`）。

### 7. 回写：`iomap_writepages()` 与 ioend

写路径只是把数据放进 page cache 并标脏；**真正落盘在回写**。入口 `iomap_writepages()`：

```c
while ((folio = writeback_iter(mapping, wpc->wbc, folio, &error))) {
	error = iomap_writeback_folio(wpc, folio);
	folio_unlock(folio);
}
...
if (wpc->wb_ctx)
	return wpc->ops->writeback_submit(wpc, error);   /* 收尾提交 */
```

`iomap_writeback_folio()`的结构和读路径几乎**对称**：

1. `iomap_writeback_handle_eof()` 处理 EOF 之后的脏块（截断场景）；
2. 多块 folio 需要 ifs，必要时分配并**把整个 folio 标脏**；
3. `folio_start_writeback()` 尽早置位（注释 ：单块 folio 可能在提交瞬间就完成回调了）；
4. **逐脏区间提交**：`iomap_find_dirty_range()` + `iomap_writeback_range()`——注意这里**不是**按整个 folio 提交，而是按 ifs 位图里连续的脏区间，与读路径的 `iomap_adjust_read_range()` 是镜像操作；
5. 收尾用 **`write_bytes_pending` 的同一套移交协议**：扣掉没提交的部分，若还有在飞的就交给完成回调 `iomap_finish_folio_write()`，否则自己 `folio_end_writeback()`。

   

**ioend 是回写的聚合单位**（`fs/iomap/ioend.c`）：  

多个 folio 的连续写被攒进一个 `iomap_ioend`（结构见 `fs/iomap/internal.h`，   

内含 `io_offset`、`io_sector`、`io_parent`、`io_remaining` 和**末尾的 `struct bio`**），由 `iomap_ioend_writeback_submit()`（`ioend.c`）提交，  

完成时 `iomap_finish_ioends()`→ `iomap_finish_ioend()`按类型分派到 buffered write / direct / read 的收尾函数。  

**FS 的 unwritten→written 转换、i_size 落盘、元数据更新，就挂在这些收尾回调里**（XFS 的 `xfs_end_ioend` 是最完整的例子）。  



`IOMAP_F_BOUNDARY` 在这里发挥作用（`ioend.c`）：**不允许 ioend 跨过带这个标记的映射继续合并**，  

用于 FS 提示「这个 extent 到此为止，别把它跟后面的合并成一次完成回调」。

### 8. 一句话总结与三个对称性

写路径 = **分配/映射 → 取 folio → 验映射 → RMW 补齐 → 拷数据 → 标 uptodate/dirty → 推进 →（回写阶段）按脏区间攒 ioend → 完成回调里做 FS 收尾**。

读路径与写路径的三处对称，值得放在一起记：

|            | 读                                               | 写                                                     |
| ---------- | ------------------------------------------------ | ------------------------------------------------------ |
| 范围裁剪   | `iomap_adjust_read_range()` 跳过已 uptodate 块   | `iomap_find_dirty_range()` 只挑脏块                    |
| 部分完成   | `read_bytes_pending`                             | `write_bytes_pending`                                  |
| 收尾       | `iomap_finish_folio_read()` → `folio_end_read()` | `iomap_finish_folio_write()` → `folio_end_writeback()` |
| 取数可插拔 | `iomap_read_ops.read_folio_range`                | `iomap_write_ops.read_folio_range`（同步）             |

**最容易记错的一点**：`iomap_write_begin` 里的「读」用的是 **srcmap**（`iomap_iter_srcmap()`），而写的位置是 `iomap`——02 篇第 6 节那句话在写路径上第一次真正派上用场。

---

## 思考题

1. `__iomap_write_begin()` 在 `IOMAP_NOWAIT` 且需要真读时返回 `-EAGAIN`，而 `iomap_write_begin()` 在 `IOMAP_NOWAIT` 且 ifs 分配失败时也返回 `-EAGAIN`。请说明：这个 `-EAGAIN` 会经由 `iter.status` 一路传到哪里？最终用户态 `io_submit` 会看到什么？为什么设计成「返回 EAGAIN 让上层重试」而不是「就地阻塞等 I/O」？

2. `iomap_writeback_folio()` 开头有三条 `WARN_ON_ONCE`，其中一条是 `WARN_ON_ONCE(folio_test_dirty(folio))`——**调用回写时 folio 必须已经不脏**。但函数末尾又主动 `iomap_clear_range_dirty(folio, 0, folio_size(folio))`。请解释：脏标志是在哪一步被清掉的？为什么开头还要断言它已经不脏？（提示：看 `writeback_iter()` 与 `folio_clear_dirty_for_io()` 的约定。）

3. 回写时 `iomap_writeback_range()` 需要为脏区间重新取映射——也就是说**写路径里取过一次映射，回写时还要再取一次**。请说明为什么不能复用写路径那次的映射，以及这次取映射用的是什么 flags（可以从 `iomap_writepages()` 的调用者与 `wpc->iomap` 的填充方式推断）。如果你熟悉 XFS，可以对比 `xfs_writepages()` 与 `xfs_buffered_write_iomap_begin()` 的 flags 差异。

### 参考答案

**第1题：** `-EAGAIN` 从 `__iomap_write_begin()` 一路传到哪里？用户态看到什么？为什么不就地阻塞？

> 传播链：`__iomap_write_begin()` 返回 `-EAGAIN` → `iomap_write_begin()` 原样返回 → `iomap_write_iter()` 把它作为 `status` 返回（ 还会先调 `iomap_write_failed()`）→ 赋给 `iter.status` → 下一轮 `iomap_iter()` 里 `iomap_iter_continue()` 判 `iter->status < 0` 返回该负值 → `iomap_file_buffered_write()` 的 while 退出。
>
> 返回给用户的值取决于有没有推进过（`buffered-io.c`）：
>
> ```c
> if (unlikely(iter.pos == iocb->ki_pos))
> 	return ret;                    /* 一个字节都没写 → 返回 -EAGAIN */
> ret = iter.pos - iocb->ki_pos;     /* 写过一部分 → 返回已写字节数 */
> ```
>
> 也就是说 **RWF_NOWAIT 的写，要么整体失败拿 `-EAGAIN`，要么返回部分写成功的字节数**，错误留到下一次调用才暴露。用户态（`io_uring` 的 `IOSQE_ASYNC` / `RWF_NOWAIT`）看到 `-EAGAIN` 时的标准动作是**改走异步上下文重发**，而不是重试同一次调用。
>
> **为什么不就地阻塞？** 因为 `IOMAP_NOWAIT` 来自 `IOCB_NOWAIT`，它的契约就是「这次调用绝对不能等 I/O」。RMW 要读盘，读盘的时间不可控；如果就地阻塞，`io_uring` 的 worker 线程会被占住、提交者与完成者被绑死，异步语义就崩了。宁可返回 EAGAIN 让调度层换到可阻塞的上下文重来。

**第2题：** 回写时 folio 必须已不脏，可函数末尾又清一次 dirty——两层 dirty 是什么关系？

> 是**两个不同层次的 dirty**，名字一样而已：
>
> 1. **folio 级的 `PG_dirty`**：由 **mm 层**在进入文件系统回写之前清掉。路径是 `writeback_iter()` → `folio_clear_dirty_for_io()`（`mm/page-writeback.c`）。所以 `iomap_writeback_folio()` 开头的 `WARN_ON_ONCE(folio_test_dirty(folio))`断言的是这条**调用约定**：「交到我手上的 folio 已经被 mm 摘掉了 dirty 标志」。
> 2. **ifs 里的 per-block dirty 位图**：这才是 iomap 自己的账。函数末尾 `iomap_clear_range_dirty(folio, 0, folio_size(folio))`清的是它：
>
> ```c
> static void iomap_clear_range_dirty(struct folio *folio, size_t off, size_t len)
> {
> 	struct iomap_folio_state *ifs = folio->private;
> 	if (ifs)
> 		ifs_clear_range_dirty(folio, ifs, off, len);   /* 只有 ifs 时才动作 */
> }
> ```
>
> 注释解释了为什么要**无差别清整 folio**：`page_mkwrite` 路径可能在 **EOF 之外**置了 dirty bit，而回写只处理到 i_size，那些残留的 bit 必须在这里抹掉，否则下次回写会去写 EOF 之后的块。
>
> **一句话：mm 管 folio 的 PG_dirty，iomap 管 per-block 位图，两者同步但互不替代。**

**第3题：** 回写为什么要二次取映射？用什么 flags？

> 先纠正一个容易想当然的点：**在这棵 7.4 树里，回写路径压根不走 `iomap_iter()`**。看 `iomap_writeback_range()`（`buffered-io.c`）：
>
> ```c
> ret = wpc->ops->writeback_range(wpc, folio, pos, rlen, end_pos);
> ```
>
> 它调的是 FS 自己提供的 `iomap_writeback_ops.writeback_range()`（`include/linux/iomap.h`），由 FS 自己填充 `wpc->iomap`。XFS 的实现是 `xfs_map_blocks()`，它**直接调 `xfs_bmbt_to_iomap()`**（`fs/xfs/xfs_aops.c`）而不是走 `iomap_begin()` 回调。
>
> 为什么要另起炉灶：
>
> 1. **写路径那次映射早就过期了。** buffered write 时拿到的可能是 delalloc（还没真实块）或 unwritten；等到回写时，分配可能已完成、状态可能已转换，必须用最新的 extent map 才能提交 I/O。
> 2. **映射要跨多个 folio 复用。** 回写是以 ioend 为单位聚合的，`wpc->iomap` 会一直挂着，让后续 folio 能与前一个合并成同一个 ioend（对比读/写路径：一次 iter 循环内映射也会被复用，但生命周期短得多）。
> 3. **回写处于特殊上下文**：folio 已锁、可能处于内存回收路径（`iomap_writepages()` 开头就 `WARN_ON_ONCE(current->flags & PF_MEMALLOC)`，），不能承受 `iomap_begin` 那种可能触发事务/日志操作的路径。
>
> 至于 flags：XFS 在 `xfs_bmbt_to_iomap()` 里传的仍是「写」语义的映射请求，并把 **data sequence 号写进 `iomap->validity_cookie`**（`xfs_aops.c` 的 `XFS_WPC(wpc)->data_seq`）——**第 2 篇讲过的 validity cookie，在回写路径上同样在用**，因为回写期间 extent map 也会变。

---

## 源码基线

当前源码：`/sdd/erofs/linux-stable` @ `d06ce6f1eb5e`（`v7.4-rc5-103`）。
