# iomap 读路径跟踪报告（结合 EROFS）

> 源码基线：`linux-stable`，HEAD `07aa4b02beee`（`7.4.0-rc6-00040-g07aa4b02beee`）
> 内核：bzImage #26，QEMU 6.2.0，8 GiB / 4 vCPU，`console=ttyS0 rdinit=/init`
> 测试镜像：`chunk.erofs`（`--chunksize=4096`，chunk-based）、`test.erofs`（flat）

---

## 1. `read_iter` 完整执行过程

### 1.1 入口到 readahead 的调用栈（`dd` 读 `sparse16k` 时实测，stack 6）

```
entry_SYSCALL_64_after_hwframe
do_syscall_64
ksys_read
vfs_read
erofs_file_read_iter                fs/erofs/data.c        （ki_pos=0 count=16384）
filemap_read
filemap_get_pages
do_page_cache_ra
page_cache_ra_unbounded
read_pages
erofs_readahead                     fs/erofs/data.c        （rac_pos=0 rac_len=16384 nr=4）
iomap_readahead                     fs/iomap/buffered-io.c （iter{pos=0,len=16384}）
iomap_iter                          fs/iomap/iter.c
erofs_iomap_next                    （DEFINE_IOMAP_ITER_NEXT_END 生成的函数）
iomap_iter_next                     include/linux/iomap.h
erofs_iomap_begin                   fs/erofs/data.c
```

`erofs_file_read_iter()` 对普通缓冲读走 `filemap_read(iocb, to, 0)`；
`filemap_get_pages()` 在 page cache 未命中时通过 `page_cache_sync_ra()` 触发
`read_pages()`，`read_pages()` 看到 `a_ops->readahead` 存在便调用 `erofs_readahead()`，
而不是逐页调用 `erofs_read_folio()`。

### 1.2 iomap 与 EROFS 各自 begin / next / end 的调用栈

以下栈来自 `dump_stack()` 实测（stack 1~5，由目录读路径 `erofs_readdir` 触发；
调用链结构与 read_iter 路径一致，只是上层入口不同）：

**EROFS begin（stack 3）**

```
dump_stack_lvl
erofs_iomap_begin
erofs_iomap_next
iomap_iter
iomap_read_folio
erofs_read_folio
filemap_read_folio
do_read_cache_folio
erofs_bread
erofs_readdir
iterate_dir
__x64_sys_getdents64
do_syscall_64
entry_SYSCALL_64_after_hwframe
```

**EROFS next（stack 2，`iomap_iter_next` 内）**

```
dump_stack_lvl
erofs_iomap_next
iomap_iter
iomap_read_folio
erofs_read_folio
filemap_read_folio
do_read_cache_folio
erofs_bread
erofs_readdir
iterate_dir
__x64_sys_getdents64
do_syscall_64
entry_SYSCALL_64_after_hwframe
```

**EROFS end（stack 4）**

```
dump_stack_lvl
erofs_iomap_end
erofs_iomap_next
iomap_iter
iomap_read_folio
erofs_read_folio
filemap_read_folio
do_read_cache_folio
erofs_bread
erofs_readdir
iterate_dir
__x64_sys_getdents64
do_syscall_64
entry_SYSCALL_64_after_hwframe
```

**iomap 侧 next（stack 1，`iomap_iter` 内）**

```
dump_stack_lvl
iomap_iter
iomap_read_folio
erofs_read_folio
filemap_read_folio
do_read_cache_folio
erofs_bread
erofs_readdir
iterate_dir
__x64_sys_getdents64
do_syscall_64
entry_SYSCALL_64_after_hwframe
```

**iomap 侧 end/continue（stack 5，`iomap_iter_continue` 内）**

```
dump_stack_lvl
iomap_iter_continue
erofs_iomap_next
iomap_iter
iomap_read_folio
erofs_read_folio
filemap_read_folio
do_read_cache_folio
erofs_bread
erofs_readdir
iterate_dir
__x64_sys_getdents64
do_syscall_64
entry_SYSCALL_64_after_hwframe
```

要点：`erofs_iomap_next` 是 `DEFINE_IOMAP_ITER_NEXT_END(erofs_iomap_next,
erofs_iomap_begin, erofs_iomap_end)` 生成的统一入口；`iomap_iter()` 通过函数指针调用它；
它内联调用 `iomap_iter_next()`，由后者依次完成「end 结算上一段 → continue 判定 →
begin 取下一段」。因此 begin / end 都发生在 `iomap_iter_next()` 内部。

---

## 2. 案例一：`sparse16k`（ino=45，chunk-based，3 次迭代）

`dd if=/mnt/c/sparse16k of=/dev/null bs=16384 count=1`，一次 `read_iter` 触发
`readahead` 窗口 16384 字节、4 个 folio（4 KiB）。

### 2.1 `struct iomap_iter` 初始值

由 `iomap_readahead()` 指定初始化（`fs/iomap/buffered-io.c`）：

```
inode          = ino 45（sparse16k）
pos            = 0            （readahead_pos(rac)）
len            = 16384        （readahead_length(rac)）
iter_start_pos = 0            （零初始化）
status         = 0            （零初始化）
flags          = 0            （零初始化，纯读）
iomap          = 全 0          （offset=0,length=0,type=0,addr=0,flags=0）
srcmap         = 全 0          （EROFS 不填 srcmap）
fbatch         = NULL
private        = &iter_ctx    （struct erofs_iomap_iter_ctx）
```

### 2.2 逐次迭代

#### 第 1 次迭代：文件 [0,4096) → 磁盘 [0x103000,0x104000)

| 阶段        | 代码位置                       | 字段变化                                                                                                        |
| ----------- | ------------------------------ | --------------------------------------------------------------------------------------------------------------- |
| enter       | `iter.c:150`                   | `pos=0 len=16384 start=0 status=0 flags=0`                                                                      |
| next 进入   | `iomap.h:368`                  | 当前 `iomap{off=0,len=0}`                                                                                       |
| EROFS begin | `data.c:313`                   | 入参 `offset=0 length=16384`                                                                                    |
| map         | `data.c:318`                   | `m_la=0 m_llen=4096 m_flags=0x1 m_pa=0x103000`                                                                  |
| begin 产出  | `data.c:371`                   | `iomap{offset=0,length=4096,type=2(MAPPED),addr=0x103000}`                                                      |
| next 返回   | `iomap.h:397` / `iter.c:161`   | `ret=1`                                                                                                         |
| done        | `iter.c:49`                    | `iter_start_pos = pos = 0`                                                                                      |
| folio 处理  | `buffered-io.c:585`            | `iter{pos=0,len=16384}`，`folio{pos=0,size=4096}`，`length=4096`                                                |
| adjust      | `buffered-io.c:592`            | `poff=0 plen=4096`                                                                                              |
| 分支        | `buffered-io.c:632`            | READ：`pos=0 plen=4096 iomap.addr=0x103000`                                                                     |
| 分配 bio    | `iomap_bio_read_folio_range()` | 新建 bio#1：`bio_alloc_bioset()` + `bio_add_folio_nofail()`，起始扇区 `(0x103000 + 0 - 0) >> 9 = 0x818`（2072） |
| 提交 bio    | `iomap_bio_submit_read()`      | `submit_bio(bio#1)`：`iomap_read_folio_iter` 返回后，`iomap_readahead` 循环内经 `ctx->ops->submit_read` 提交    |
| advance     | `iter.c:33`                    | `count=4096`：`pos 0→4096`，`len 16384→12288`                                                                   |

本段映射：文件偏移 `[0,4096)` ↔ 磁盘字节 `[0x103000,0x104000)` =
`[1060864,1064960)`，扇区 `[0x818,0x820)`，长度 4096 字节。

#### 第 2 次迭代：文件 [4096,8192) → HOLE（不读盘）

| 阶段        | 代码位置            | 字段变化                                                                               |
| ----------- | ------------------- | -------------------------------------------------------------------------------------- |
| enter       | `iter.c:150`        | `pos=4096 len=12288 start=0`，`iomap` 仍为第 1 次映射                                  |
| EROFS end   | `data.c:392`        | `pos=0 length=4096 written=4096`，释放第 1 段                                          |
| continue    | `iter.c:109`        | `stale=0 advanced=4096 status=0 iter.len=12288 → ret=1`；随后 `memset(iomap/srcmap,0)` |
| EROFS begin | `data.c:313`        | 入参 `offset=4096 length=12288`                                                        |
| map         | `data.c:318`        | `m_la=4096 m_llen=4096 m_flags=0x0`（HOLE）                                            |
| begin 产出  | `iomap.h:397`       | `iomap{offset=4096,length=4096,type=0(HOLE),addr=0xffffffffffffffff}`                  |
| done        | `iter.c:49`         | `iter_start_pos = 4096`                                                                |
| folio 处理  | `buffered-io.c:585` | `folio{pos=4096,size=4096}`，`length=4096`                                             |
| adjust      | `buffered-io.c:592` | `poff=0 plen=4096`                                                                     |
| 分支        | `buffered-io.c:622` | ZERO：`folio_zero_range()` 填零，`set_range_uptodate()`；不提交 bio                    |
| advance     | `iter.c:33`         | `count=4096`：`pos 4096→8192`，`len 12288→8192`                                        |

本段映射：文件偏移 `[4096,8192)` ↔ HOLE（`addr=IOMAP_NULL_ADDR=-1`），
长度 4096 字节，仅内存填零，磁盘无 I/O。

#### 第 3 次迭代：文件 [8192,16384) → 磁盘 [0x104000,0x106000)

| 阶段        | 代码位置                       | 字段变化                                                                                                             |
| ----------- | ------------------------------ | -------------------------------------------------------------------------------------------------------------------- |
| enter       | `iter.c:150`                   | `pos=8192 len=8192 start=4096`                                                                                       |
| EROFS end   | `data.c:392`                   | `pos=4096 length=4096 written=4096`                                                                                  |
| continue    | `iter.c:109`                   | `advanced=4096 → ret=1`                                                                                              |
| EROFS begin | `data.c:313`                   | 入参 `offset=8192 length=8192`                                                                                       |
| map         | `data.c:318`                   | `m_la=8192 m_llen=8192 m_flags=0x1 m_pa=0x104000`（两个 chunk 合并）                                                 |
| begin 产出  | `data.c:371`                   | `iomap{offset=8192,length=8192,type=2,addr=0x104000}`                                                                |
| done        | `iter.c:49`                    | `iter_start_pos = 8192`                                                                                              |
| folio 8192  | `buffered-io.c:585`            | `iter{pos=8192,len=8192}`，`folio{8192,4096}`，`length=4096`                                                         |
| 分支        | `buffered-io.c:632`            | READ：`addr=0x104000`，扇区 `(0x104000+8192-8192)>>9 = 0x820`                                                        |
| 分配 bio    | `iomap_bio_read_folio_range()` | 新建 bio#2：`bio_alloc_bioset()` + `bio_add_folio_nofail()`，起始扇区 0x820；此时不提交                              |
| advance     | `iter.c:33`                    | `pos 8192→12288`，`len 8192→4096`                                                                                    |
| folio 12288 | `buffered-io.c:585`            | `iter{pos=12288,len=4096}`，`folio{12288,4096}`，`length=4096`                                                       |
| 分支        | `buffered-io.c:632`            | READ：`addr=0x104000`，扇区 `(0x104000+12288-8192)>>9 = 0x828`                                                       |
| 追加 bio    | `iomap_bio_read_folio_range()` | 复用 bio#2：`bio_add_folio()` 成功（`bio_end_sector` 0x828 与当前扇区相接、`iomap_bio_has_room()` 通过），不新建 bio |
| 提交 bio    | `iomap_bio_submit_read()`      | `submit_bio(bio#2)`：一次提交 folio2+folio3 共 8 KiB（扇区 0x820~0x83F）                                             |
| advance     | `iter.c:33`                    | `pos 12288→16384`，`len 4096→0`                                                                                      |

同一段 `iomap{off=8192,len=8192}` 被两个 folio 复用，中间不再调用
`erofs_iomap_begin()`；`iomap_sector()` 用各自的 `pos` 现算扇区号。两个 folio 的数据合并进同一个 bio#2 提交：folio2 先 `bio_alloc_bioset()` 新建 bio 并挂起，folio3 满足 `bio_end_sector` 相接、`iomap_bio_has_room()`、`bio_add_folio()` 三个条件后追加进同一 bio，随后一次 `iomap_bio_submit_read()` 提交（8 KiB）。

本段映射：文件偏移 `[8192,16384)` ↔ 磁盘字节 `[0x104000,0x106000)` =
`[1064960,1073152)`，扇区 `[0x820,0x840)`，长度 8192 字节。

#### 第 4 次进入 `iomap_iter()`：退出（ret=0）

| 阶段       | 代码位置     | 字段变化                                                                                              |
| ---------- | ------------ | ----------------------------------------------------------------------------------------------------- |
| enter      | `iter.c:150` | `pos=16384 len=0 start=8192`                                                                          |
| EROFS end  | `data.c:392` | `pos=8192 length=8192 written=8192`（第 3 段结算）                                                    |
| continue   | `iter.c:109` | `advanced=8192 iter.len=0 → ret=0`                                                                    |
| after next | `iter.c:161` | `ret=0`                                                                                               |
| exit       | `iter.c:172` | `pos=16384 len=0 start=8192`；`iomap` **保留第 3 段映射**（`off=8192 len=8192 type=2 addr=0x104000`） |

### 2.3 迭代字段变化总表

| 字段             | 初始值      | 第 1 次后 | 第 2 次后          | 第 3 次后 | 退出值   | 更新位置                                            |
| ---------------- | ----------- | --------- | ------------------ | --------- | -------- | --------------------------------------------------- |
| `pos`            | 0           | 4096      | 8192               | 16384     | 16384    | `iomap_iter_advance()`（`iter.c:33` 打印）          |
| `len`            | 16384       | 12288     | 8192               | 0         | 0        | 同上                                                |
| `iter_start_pos` | 0           | 0         | 4096               | 8192      | 8192     | `iomap_iter_done()`（`iter.c:49` 打印）             |
| `status`         | 0           | 0         | 0                  | 0         | 0        | `iomap_iter()` 每次 `next()` 后清零（`iter.c:161`） |
| `flags`          | 0           | 0         | 0                  | 0         | 0        | 全程不变（EROFS 只读）                              |
| `iomap.offset`   | 0           | 0         | 4096               | 8192      | 8192     | `erofs_iomap_begin()`（`data.c:371`）               |
| `iomap.length`   | 0           | 4096      | 4096               | 8192      | 8192     | 同上                                                |
| `iomap.type`     | 0           | 2         | 0                  | 2         | 2        | 同上                                                |
| `iomap.addr`     | 0           | 0x103000  | 0xffffffffffffffff | 0x104000  | 0x104000 | 同上                                                |
| `srcmap`         | 全 0        | 全 0      | 全 0               | 全 0      | 全 0     | 从未写入                                            |
| `fbatch`         | NULL        | NULL      | NULL               | NULL      | NULL     | 读路径不使用                                        |
| `private`        | `&iter_ctx` | 不变      | 不变               | 不变      | 不变     | 构造时指定                                          |

### 2.4 地址映射汇总

| 迭代 | 文件逻辑区间   | 类型   | 磁盘物理区间                                | 扇区区间        | 长度 | 处理方式                                      |
| ---- | -------------- | ------ | ------------------------------------------- | --------------- | ---- | --------------------------------------------- |
| 1    | `[0,4096)`     | MAPPED | `[0x103000,0x104000)` = `[1060864,1064960)` | `[0x818,0x820)` | 4096 | bio 读                                        |
| 2    | `[4096,8192)`  | HOLE   | 无（`addr=-1`）                             | 无              | 4096 | 内存填零                                      |
| 3    | `[8192,16384)` | MAPPED | `[0x104000,0x106000)` = `[1064960,1073152)` | `[0x820,0x840)` | 8192 | 2 个 folio 合并为 1 个 bio 读（bio#2，8 KiB） |

整次 readahead 共提交 4096+8192 = 12288 字节 I/O（2 个 bio：bio#1 4 KiB + bio#2 8 KiB），填零 4096 字节。

---

## 3. 案例二：`tiny23`（ino=73，flat inline，2 次迭代）

`cat /mnt/f/tiny23`：`read_iter` 进入时 `ki_pos=0 count=4096`，
`erofs_readahead` 得到 `rac_pos=0 rac_len=4096 nr=1`。

| 迭代 | 文件区间    | begin 产出                                                                                      | 处理                                               | advance                        |
| ---- | ----------- | ----------------------------------------------------------------------------------------------- | -------------------------------------------------- | ------------------------------ |
| 1    | `[0,24)`    | `m_la=0 m_llen=24 m_flags=0x3`（MAPPED\|META），`iomap{off=0,len=24,type=4(INLINE),addr=0x940}` | 分支 INLINE，`iomap_read_inline_data()` 拷 24 字节 | `pos 0→24 len 4096→4072`       |
| 2    | `[24,4096)` | `m_la=24 m_llen=4072 m_flags=0x0`，`iomap{off=24,len=4072,type=0(HOLE),addr=-1}`                | 分支 ZERO：`poff=24 plen=4072` 填零                | `pos 24→4096 len 4072→0`       |
| 退出 | —           | `erofs_iomap_end(pos=24,length=4072,written=4072)`                                              | `iter.len=0 → ret=0`                               | 最终 `pos=4096 len=0 start=24` |

注意：post-EOF 的 HOLE 长度 4072 来自 `erofs_iomap_begin()` 预填的请求长度
（`map.m_llen = length`），EROFS 的 `erofs_map_blocks()` 在 `m_la >= i_size`
时直接返回、不覆盖 `m_llen`。随后 `cat` 再次调用 `read_iter`（`ki_pos=24 count=4096`），
`filemap_read()` 发现 `ki_pos >= i_size` 直接返回 0。

---

## 4. 案例三：`big1m`（ino=41，一次映射服务 64 个 folio）

`dd if=/mnt/f/big1m of=/dev/null bs=65536 count=1`：
`read_iter` 进入时 `ki_pos=0 count=65536`；`erofs_readahead` 窗口被扩到
`rac_pos=0 rac_len=262144 nr=64`。

- 迭代 1：`erofs_iomap_begin(offset=0,length=262144)` → `erofs_map_blocks()`
  返回 `m_la=0 m_llen=1048576 m_flags=0x1 m_pa=0x1000` →
  `iomap{off=0,len=1048576,type=2,addr=0x1000}`。
- `iomap_length()` 裁剪：`min(iter.len=262144, end(1048576)-pos(0)) = 262144`，
  因此本轮只消耗 262144 字节。
- `iomap_read_folio_iter()` 对 64 个 folio 逐一处理：
  `pos` 从 0 递增到 262144，`len` 从 262144 递减到 0；
  每页 `length=4096`、`poff=0`、`plen=4096`、`branch READ addr=0x1000`。
  中间**没有再次调用 `erofs_iomap_begin()` / `erofs_iomap_end()`**。
- 退出迭代：`enter pos=262144 len=0 start=0`；
  `erofs_iomap_end(pos=0,length=262144,written=262144)`；
  `iter.len=0 → ret=0`；`exit ret=0 pos=262144 len=0 start=0`。

物理区间：文件 `[0,262144)` ↔ 磁盘 `[0x1000,0x41000)` = `[4096,266240)`，扇区 `[8,520)`。

---

## 5. 按时间顺序的完整事件（案例一 `sparse16k`，ino=45）

取自 `events.txt` 第 84~142 条（完整 59 条，已去除行折叠）：

```
 84 erofs_file_read_iter: ino=45 ki_pos=0 count=16384 ki_flags=0x0
 85 erofs_readahead: ino=45 rac_pos=0 rac_len=16384 nr=4
 86 iomap_readahead: ino=45 pos=0 len=16384 nr=4 -> iter{pos=0,len=16384}
 87 iomap_iter: enter: ino=45 pos=0 len=16384 start=0 status=0 flags=0x0 | iomap{off=0,len=0,type=0,addr=0x0,flags=0x0} src{type=0}
 88 iomap_iter_next enter: ino=45 pos=0 len=16384 start=0 | cur iomap{off=0,len=0,type=0,addr=0x0} src{type=0}
 89 erofs_iomap_begin: ino=45 offset=0 length=16384 flags=0x0
 90 erofs_map_blocks: ino=45 m_la=0 m_llen=4096 m_flags=0x1 m_pa=0x103000 m_deviceid=0 ret=0
 91 erofs_iomap_begin done: ino=45 -> iomap{offset=0,len=4096,type=2,addr=0x103000}
 92 iomap_iter_next after begin: ret=0 | new iomap{off=0,len=4096,type=2,addr=0x103000,flags=0x0}
 93 iomap_iter: after next: ret=1 pos=0 len=16384 | iomap{off=0,len=4096,type=2,addr=0x103000}
 94 iomap_iter_done: done: pos=0 len=16384 iter_start_pos=0
 95 iomap_iter: exit: ret=1 pos=0 len=16384 start=0
 96 iomap_read_folio_iter: rf_iter: ino=45 iter{pos=0,len=16384} iomap{off=0,len=4096,type=2,addr=0x103000} folio{pos=0,size=4096} length=4096
 97 adjust: ino=45 pos=0 length=4096 -> poff=0 plen=4096
 98 advance: count=0 pos=0->0 len=16384->16384
 99 branch READ: pos=0 poff=0 plen=4096 iomap.addr=0x103000
100 advance: count=4096 pos=0->4096 len=16384->12288
101 iomap_iter: enter: ino=45 pos=4096 len=12288 start=0 | iomap{off=0,len=4096,type=2,addr=0x103000}
102 iomap_iter_next enter: ino=45 pos=4096 len=12288 start=0
103 erofs_iomap_end: ino=45 pos=0 length=4096 written=4096
104 iomap_iter_continue: stale=0 advanced=4096 status=0 iter.len=12288 -> ret=1
105 erofs_iomap_begin: ino=45 offset=4096 length=12288 flags=0x0
106 erofs_map_blocks: ino=45 m_la=4096 m_llen=4096 m_flags=0x0 m_pa=0x1000
107 iomap_iter_next after begin: ret=0 | new iomap{off=4096,len=4096,type=0,addr=0xffffffffffffffff}
108 iomap_iter: after next: ret=1 pos=4096 len=12288
109 iomap_iter_done: done: pos=4096 len=12288 iter_start_pos=4096
110 iomap_iter: exit: ret=1 pos=4096 len=12288 start=4096
111 rf_iter: ino=45 iter{pos=4096,len=12288} iomap{off=4096,len=4096,type=0,addr=0xffffffffffffffff} folio{pos=4096,size=4096} length=4096
112 adjust: ino=45 pos=4096 length=4096 -> poff=0 plen=4096
113 advance: count=0 pos=4096->4096 len=12288->12288
114 branch ZERO: pos=4096 poff=0 plen=4096
115 advance: count=4096 pos=4096->8192 len=12288->8192
116 iomap_iter: enter: ino=45 pos=8192 len=8192 start=4096
117 iomap_iter_next enter: ino=45 pos=8192 len=8192 start=4096
118 erofs_iomap_end: ino=45 pos=4096 length=4096 written=4096
119 iomap_iter_continue: stale=0 advanced=4096 status=0 iter.len=8192 -> ret=1
120 erofs_iomap_begin: ino=45 offset=8192 length=8192 flags=0x0
121 erofs_map_blocks: ino=45 m_la=8192 m_llen=8192 m_flags=0x1 m_pa=0x104000
122 erofs_iomap_begin done: ino=45 -> iomap{offset=8192,len=8192,type=2,addr=0x104000}
123 iomap_iter_next after begin: ret=0 | new iomap{off=8192,len=8192,type=2,addr=0x104000}
124 iomap_iter: after next: ret=1 pos=8192 len=8192
125 iomap_iter_done: done: pos=8192 len=8192 iter_start_pos=8192
126 iomap_iter: exit: ret=1 pos=8192 len=8192 start=8192
127 rf_iter: ino=45 iter{pos=8192,len=8192} iomap{off=8192,len=8192,type=2,addr=0x104000} folio{pos=8192,size=4096} length=4096
128 adjust: ino=45 pos=8192 length=4096 -> poff=0 plen=4096
129 advance: count=0 pos=8192->8192 len=8192->8192
130 branch READ: pos=8192 poff=0 plen=4096 iomap.addr=0x104000
131 advance: count=4096 pos=8192->12288 len=8192->4096
132 rf_iter: ino=45 iter{pos=12288,len=4096} iomap{off=8192,len=8192,type=2,addr=0x104000} folio{pos=12288,size=4096} length=4096
133 adjust: ino=45 pos=12288 length=4096 -> poff=0 plen=4096
134 advance: count=0 pos=12288->12288 len=4096->4096
135 branch READ: pos=12288 poff=0 plen=4096 iomap.addr=0x104000
136 advance: count=4096 pos=12288->16384 len=4096->0
137 iomap_iter: enter: ino=45 pos=16384 len=0 start=8192
138 iomap_iter_next enter: ino=45 pos=16384 len=0 start=8192
139 erofs_iomap_end: ino=45 pos=8192 length=8192 written=8192
140 iomap_iter_continue: stale=0 advanced=8192 status=0 iter.len=0 -> ret=0
141 iomap_iter: after next: ret=0 pos=16384 len=0
142 iomap_iter: exit: ret=0 pos=16384 len=0 start=8192
```

---

## 6. 结论

1. **一次 read_iter 触发的是 readahead 而不是逐页 read_folio**：
   `erofs_file_read_iter → filemap_read → filemap_get_pages → page_cache_sync_ra →
   read_pages → erofs_readahead → iomap_readahead`，随后 `iomap_iter()` 循环。
2. **迭代推进完全由 `iomap_iter_advance()` 完成**：每次只更新 `pos` 和 `len`；
   `iter_start_pos` 由 `iomap_iter_done()` 在每次 begin 成功后更新；
   `status` 在 `iomap_iter()` 每次调用 `next()` 后清零。
3. **begin/end 成对出现且由 `iomap_iter_next()` 驱动**：第 1 次迭代不需要 end；
   之后每次进入新迭代前，先用 `erofs_iomap_end()` 结算上一段
   （`written = advanced`），`iomap_iter_continue()` 决定是否继续，
   然后 `memset` 清空 `iomap/srcmap` 再调用 `erofs_iomap_begin()`。
4. **映射长度可大于请求长度**：`big1m` 的 begin 返回 1048576 字节，但本轮只消耗
   262144 字节；`iomap_length()` 用 `min(iter.len, end - pos)` 裁剪，
   剩余部分留给后续 readahead 窗口，因此 64 个 folio 复用同一段映射。
5. **HOLE 不产生磁盘 I/O**：`sparse16k` 第 2 次迭代与 `tiny23` 第 2 次迭代均为
   HOLE，走 `branch ZERO`，`folio_zero_range()` 填零并置 uptodate，
   不调用 `read_folio_range()`，`bytes_submitted` 不增加。
6. **迭代结束时 `iomap` 不清零**：`iter.c:172` 的 exit 打印显示 `iomap` 仍保留
   最后一次 begin 的映射（`off=8192 len=8192 type=2 addr=0x104000`），
   因为 `iomap_iter_continue()` 在 `ret<=0` 时提前返回，`memset` 在其后。

---

## 7. 复现

```sh
cd /sdd/erofs/iomap-trace-read-path
sh mkimg.sh          # 生成 chunk.erofs / test.erofs
sh vm-run.sh         # 起 QEMU，日志写入 vm.log
python3 parse.py     # 清洗为 events.txt / ino*.txt / stacks.txt
```

回滚源码树：

```sh
cd /sdd/erofs/linux-stable
git checkout -- fs/iomap/iter.c fs/iomap/buffered-io.c \
    include/linux/iomap.h fs/erofs/data.c
make -j$(nproc) bzImage
```

## 8. struct iomap 全字段演变（补测，bzImage #27）

前一版日志只打印了 `iomap{off,len,type,addr,flags}` 与 `src{type}`。
本轮新增宏 `IOMAPDBG_IMAPS(tag, im, sm)`（`include/linux/iomap.h:20`），
一次打印 dst 与 src 两个 `struct iomap` 的全部字段：
`addr / offset / length / type / flags / bdev / dax_dev / inline_data / private / validity_cookie`。

新增调用点（行号为插桩后）：

| 文件:行号                    | 标签               | 时机                                         |
| ---------------------------- | ------------------ | -------------------------------------------- |
| `fs/iomap/iter.c:160`        | `iter.enter`       | 进入 `iomap_iter()`，尚未调 next             |
| `fs/iomap/iter.c:49`         | `done`             | `iomap_iter_done()` 设置 `iter_start_pos` 后 |
| `fs/iomap/iter.c:120`        | `continue.cleared` | `iomap_iter_continue()` 两次 `memset` 之后   |
| `include/linux/iomap.h:412`  | `next.after_begin` | `iomap_iter_next()` 的 `begin()` 返回后      |
| `fs/erofs/data.c:376`        | `erofs.begin`      | `erofs_iomap_begin()` 填完字段后             |
| `fs/erofs/data.c:397`        | `erofs.end`        | `erofs_iomap_end()` 结算时                   |
| `fs/iomap/buffered-io.c:589` | `folio`            | `iomap_read_folio_iter()` 处理每个 folio 时  |
| `fs/iomap/iter.c:179`        | `iter.exit`        | `iomap_iter()` 退出前                        |

### 8.1 `sparse16k`（ino=45）实测字段变化

| 阶段                        | addr                  | offset | length | type     | flags | bdev               | dax | inline | private            | cookie |
| --------------------------- | --------------------- | ------ | ------ | -------- | ----- | ------------------ | --- | ------ | ------------------ | ------ |
| 初始 `iter.enter`（pos=0）  | 0                     | 0      | 0      | 0        | 0     | 0                  | 0   | 0      | 0                  | 0      |
| 迭代① `erofs.begin`         | `0x103000`            | 0      | 4096   | 2 MAPPED | 0     | `ffff8a9e404c5400` | 0   | 0      | `ffff8a9e40d54400` | 0      |
| 迭代① `done` / `exit`       | 同 `erofs.begin`      |        |        |          |       |                    |     |        |                    |        |
| 迭代② 前 `continue.cleared` | 0                     | 0      | 0      | 0        | 0     | 0                  | 0   | 0      | 0                  | 0      |
| 迭代② `next.after_begin`    | `0xffffffffffffffff`  | 4096   | 4096   | 0 HOLE   | 0     | 0                  | 0   | 0      | 0                  | 0      |
| 迭代② `done` / `exit`       | 同 `next.after_begin` |        |        |          |       |                    |     |        |                    |        |
| 迭代③ 前 `continue.cleared` | 0                     | 0      | 0      | 0        | 0     | 0                  | 0   | 0      | 0                  | 0      |
| 迭代③ `next.after_begin`    | `0x104000`            | 8192   | 8192   | 2 MAPPED | 0     | `ffff8a9e404c5400` | 0   | 0      | `ffff8a9e40d54400` | 0      |
| 退出 `iter.exit`            | `0x104000`            | 8192   | 8192   | 2 MAPPED | 0     | `ffff8a9e404c5400` | 0   | 0      | `ffff8a9e40d54400` | 0      |

`srcmap` 在以上所有时刻均为全 0（EROFS 只读，从不填 srcmap）。

### 8.2 从字段看出的四点事实

1. **MAPPED 段带 bdev 与 private**：`erofs_iomap_begin()` 在 MAPPED 分支里调
   `erofs_map_dev()`，把 `iomap->private = mdev.m_dif`、`iomap->bdev = mdev.m_bdev`；
   HOLE 分支在 `iomap->type = IOMAP_HOLE` 后直接 `return 0`，此时 `bdev/private` 保持 0。
2. **HOLE 的 addr 是 `0xffffffffffffffff`**（`IOMAP_NULL_ADDR`），不是 0；
   而 `continue.cleared` 的 addr 才是 0。两者含义不同。
3. **dax_dev / inline_data / validity_cookie 全程为 0**：
   本次测试为非 DAX 挂载、非 inline 文件，且 EROFS 不实现 `.iomap_valid()`，
   所以 `validity_cookie` 恒为 0（无 STALE 重取）。
4. **退出时字段完整保留**：`iter.exit` 打印的仍是第③段的 `addr=0x104000, offset=8192,
   length=8192, bdev/private` 非零，印证 `memset` 只在 `iomap_iter_continue()` 返回 1 时执行。

原始日志见 `events.txt` 第 123~203 条，关键行（已去掉时间戳与换行折叠）：

```
iter.enter:        dst{addr=0x0 offset=0 length=0 type=0 flags=0x0 bdev=0 ...}
erofs.begin:       dst{addr=0x103000 offset=0 length=4096 type=2 flags=0x0 bdev=ffff8a9e404c5400 dax=0 inline=0 priv=ffff8a9e40d54400 cookie=0x0} src{全 0}
next.after_begin:  dst{addr=0x103000 offset=0 length=4096 type=2 ...}
done:              dst{addr=0x103000 offset=0 length=4096 type=2 ...}
iter.exit:         dst{addr=0x103000 offset=0 length=4096 type=2 ...}
folio:             dst{addr=0x103000 offset=0 length=4096 type=2 ...}
iter.enter:        dst{addr=0x103000 offset=0 length=4096 type=2 ...}   ← 第②轮进入时仍带第①段
erofs.end:         dst{addr=0x103000 offset=0 length=4096 type=2 ...}
continue.cleared:  dst{addr=0x0 offset=0 length=0 type=0 flags=0x0 bdev=0 ...}
next.after_begin:  dst{addr=0xffffffffffffffff offset=4096 length=4096 type=0 flags=0x0 bdev=0 ...}
done:              dst{addr=0xffffffffffffffff offset=4096 length=4096 type=0 ...}
iter.exit:         dst{addr=0xffffffffffffffff offset=4096 length=4096 type=0 ...}
folio:             dst{addr=0xffffffffffffffff offset=4096 length=4096 type=0 ...}
iter.enter:        dst{addr=0xffffffffffffffff offset=4096 length=4096 type=0 ...}
erofs.end:         dst{addr=0xffffffffffffffff offset=4096 length=4096 type=0 ...}
continue.cleared:  dst{addr=0x0 offset=0 length=0 type=0 flags=0x0 bdev=0 ...}
next.after_begin:  dst{addr=0x104000 offset=8192 length=8192 type=2 flags=0x0 bdev=ffff8a9e404c5400 ... priv=ffff8a9e40d54400}
done:              dst{addr=0x104000 offset=8192 length=8192 type=2 ...}
iter.exit:         dst{addr=0x104000 offset=8192 length=8192 type=2 ...}
folio:             dst{addr=0x104000 offset=8192 length=8192 type=2 ...}
iter.enter:        dst{addr=0x104000 offset=8192 length=8192 type=2 ...}
erofs.end:         dst{addr=0x104000 offset=8192 length=8192 type=2 ...}
continue.cleared:  不执行（ret=0 提前返回）
iter.exit:         dst{addr=0x104000 offset=8192 length=8192 type=2 flags=0x0 bdev=ffff8a9e404c5400 ... priv=ffff8a9e40d54400}
```
