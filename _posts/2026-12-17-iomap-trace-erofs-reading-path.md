---
layout:     post
title:      IOMAP 读路径跟踪
subtitle:   
date:       2026-12-17
author:     icecube
header-img: img/bluelinux.jpg
catalog: true
tags:
  - fs
---

# iomap 读路径跟踪报告（结合 EROFS）

> 源码基线：`linux-stable`，HEAD `07aa4b02beee`（`7.4.0-rc6-00040-g07aa4b02beee`）  
> 内核：bzImage #26，QEMU 6.2.0，8 GiB / 4 vCPU，`console=ttyS0 rdinit=/init`   
> 测试镜像：`chunk.erofs`（`--chunksize=4096`，chunk-based）、`test.erofs`（flat）

---

## 0. 测试命令

物理机起虚拟机

```
qemu-system-x86_64 -m 8192 -smp 4 -nographic \
 -kernel arch/x86/boot/bzImage --enable-kvm \
 -initrd /sdd/erofs/erofs-boot-initrd.img \
 -append 'console=ttyS0 rdinit=/init' \
 -drive file=/sdd/erofs/erofs-rootfs-ext4.img,format=raw,if=virtio \
 -drive file=$D/chunk.erofs,format=raw,if=virtio \
 -drive file=$D/test.erofs,format=raw,if=virtio \
 -virtfs local,path=/sdd/erofs,mount_tag=host,security_model=none,id=host0 \
 -monitor none -no-reboot
```

虚拟机系统里执行

```
# iomap 读路径跟踪命令序列（busybox sh 顺序执行）
mkdir -p /host
mount -t 9p -o trans=virtio,version=9p2000.L host /host
mkdir -p /mnt/c /mnt/f

mount -t erofs /dev/vdb /mnt/c
mount -t erofs /dev/vdc /mnt/f

ls -l /mnt/c /mnt/f

dd if=/mnt/c/sparse16k of=/dev/null bs=16384 count=1

cat /mnt/f/tiny23 > /dev/null

dd if=/mnt/f/big1m of=/dev/null bs=65536 count=1
```

## 1. `read_iter` 完整执行过程

#### 1.1 入口到 readahead 的调用栈（`dd` 读 `sparse16k` 时实测，stack 6）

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

#### 1.2 iomap 与 EROFS 各自 begin / next / end 的调用栈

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

`erofs_iomap_next` 是 `DEFINE_IOMAP_ITER_NEXT_END(erofs_iomap_next,
erofs_iomap_begin, erofs_iomap_end)` 生成的统一入口；   

`iomap_iter()` 通过函数指针调用它；它内联调用 `iomap_iter_next()`，  

由后者依次完成「end 结算上一段 → continue 判定 →begin 取下一段」。因此 begin / end 都发生在 `iomap_iter_next()` 内部。

---

## 2. 案例一：`sparse16k`（ino=45，chunk-based，3 次迭代）

`dd if=/mnt/c/sparse16k of=/dev/null bs=16384 count=1`，一次 `read_iter` 触发
`readahead` 窗口 16384 字节、4 个 folio（4 KiB）。

#### 2.1 `struct iomap_iter` 初始值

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

#### 2.2 逐次迭代

###### 第 1 次迭代：文件 [0,4096) → 磁盘 [0x103000,0x104000)

| 阶段        | 字段变化                                                                                                        |
| ----------- | --------------------------------------------------------------------------------------------------------------- |
| enter       | `pos=0 len=16384 start=0 status=0 flags=0`                                                                      |
| next 进入   | 当前 `iomap{off=0,len=0}`                                                                                       |
| EROFS begin | 入参 `offset=0 length=16384`                                                                                    |
| map         | `m_la=0 m_llen=4096 m_flags=0x1 m_pa=0x103000`                                                                  |
| begin 产出  | `iomap{offset=0,length=4096,type=2(MAPPED),addr=0x103000}`                                                      |
| next 返回   | `ret=1`                                                                                                         |
| done        | `iter_start_pos = pos = 0`                                                                                      |
| folio 处理  | `iter{pos=0,len=16384}`，`folio{pos=0,size=4096}`，`length=4096`                                                |
| adjust      | `poff=0 plen=4096`                                                                                              |
| 分支        | READ：`pos=0 plen=4096 iomap.addr=0x103000`                                                                     |
| 分配 bio    | 新建 bio#1：`bio_alloc_bioset()` + `bio_add_folio_nofail()`，起始扇区 `(0x103000 + 0 - 0) >> 9 = 0x818`（2072） |
| 提交 bio    | `submit_bio(bio#1)`：`iomap_read_folio_iter` 返回后，`iomap_readahead` 循环内经 `ctx->ops->submit_read` 提交    |
| advance     | `count=4096`：`pos 0→4096`，`len 16384→12288`                                                                   |

本段映射：文件偏移 `[0,4096)` ↔ 磁盘字节 `[0x103000,0x104000)` =`[1060864,1064960)`，扇区 `[0x818,0x820)`，长度 4096 字节。

###### 第 2 次迭代：文件 [4096,8192) → HOLE（不读盘）

| 阶段        | 字段变化                                                                               |
| ----------- | -------------------------------------------------------------------------------------- |
| enter       | `pos=4096 len=12288 start=0`，`iomap` 仍为第 1 次映射                                  |
| EROFS end   | `pos=0 length=4096 written=4096`，释放第 1 段                                          |
| continue    | `stale=0 advanced=4096 status=0 iter.len=12288 → ret=1`；随后 `memset(iomap/srcmap,0)` |
| EROFS begin | 入参 `offset=4096 length=12288`                                                        |
| map         | `m_la=4096 m_llen=4096 m_flags=0x0`（HOLE）                                            |
| begin 产出  | `iomap{offset=4096,length=4096,type=0(HOLE),addr=0xffffffffffffffff}`                  |
| done        | `iter_start_pos = 4096`                                                                |
| folio 处理  | `folio{pos=4096,size=4096}`，`length=4096`                                             |
| adjust      | `poff=0 plen=4096`                                                                     |
| 分支        | ZERO：`folio_zero_range()` 填零，`set_range_uptodate()`；不提交 bio                    |
| advance     | `count=4096`：`pos 4096→8192`，`len 12288→8192`                                        |

本段映射：文件偏移 `[4096,8192)` ↔ HOLE（`addr=IOMAP_NULL_ADDR=-1`），长度 4096 字节，仅内存填零，磁盘无 I/O。

###### 第 3 次迭代：文件 [8192,16384) → 磁盘 [0x104000,0x106000)

| 阶段        | 字段变化                                                                                                             |
| ----------- | -------------------------------------------------------------------------------------------------------------------- |
| enter       | `pos=8192 len=8192 start=4096`                                                                                       |
| EROFS end   | `pos=4096 length=4096 written=4096`                                                                                  |
| continue    | `advanced=4096 → ret=1`                                                                                              |
| EROFS begin | 入参 `offset=8192 length=8192`                                                                                       |
| map         | `m_la=8192 m_llen=8192 m_flags=0x1 m_pa=0x104000`（两个 chunk 合并）                                                 |
| begin 产出  | `iomap{offset=8192,length=8192,type=2,addr=0x104000}`                                                                |
| done        | `iter_start_pos = 8192`                                                                                              |
| folio 8192  | `iter{pos=8192,len=8192}`，`folio{8192,4096}`，`length=4096`                                                         |
| 分支        | READ：`addr=0x104000`，扇区 `(0x104000+8192-8192)>>9 = 0x820`                                                        |
| 分配 bio    | 新建 bio#2：`bio_alloc_bioset()` + `bio_add_folio_nofail()`，起始扇区 0x820；此时不提交                              |
| advance     | `pos 8192→12288`，`len 8192→4096`                                                                                    |
| folio 12288 | `iter{pos=12288,len=4096}`，`folio{12288,4096}`，`length=4096`                                                       |
| 分支        | READ：`addr=0x104000`，扇区 `(0x104000+12288-8192)>>9 = 0x828`                                                       |
| 追加 bio    | 复用 bio#2：`bio_add_folio()` 成功（`bio_end_sector` 0x828 与当前扇区相接、`iomap_bio_has_room()` 通过），不新建 bio |
| 提交 bio    | `submit_bio(bio#2)`：一次提交 folio2+folio3 共 8 KiB（扇区 0x820~0x83F）                                             |
| advance     | `pos 12288→16384`，`len 4096→0`                                                                                      |

同一段 `iomap{off=8192,len=8192}` 被两个 folio 复用，中间不再调用`erofs_iomap_begin()`；  `iomap_sector()` 用各自的 `pos` 现算扇区号。    

两个 folio 的数据合并进同一个 bio#2 提交：  

folio2 先 `bio_alloc_bioset()` 新建 bio 并挂起，folio3 满足 `bio_end_sector` 相接、`iomap_bio_has_room()`、`bio_add_folio()` 三个条件后追加进同一 bio，  

随后一次 `iomap_bio_submit_read()` 提交（8 KiB）。

本段映射：文件偏移 `[8192,16384)` ↔ 磁盘字节 `[0x104000,0x106000)` =`[1064960,1073152)`，扇区 `[0x820,0x840)`，长度 8192 字节。

###### 第 4 次进入 `iomap_iter()`：退出（ret=0）

| 阶段       | 字段变化                                                                                              |
| ---------- | ----------------------------------------------------------------------------------------------------- |
| enter      | `pos=16384 len=0 start=8192`                                                                          |
| EROFS end  | `pos=8192 length=8192 written=8192`（第 3 段结算）                                                    |
| continue   | `advanced=8192 iter.len=0 → ret=0`                                                                    |
| after next | `ret=0`                                                                                               |
| exit       | `pos=16384 len=0 start=8192`；`iomap` **保留第 3 段映射**（`off=8192 len=8192 type=2 addr=0x104000`） |

#### 2.3 迭代字段变化总表

| 字段                        | 初始值      | 第 1 次后 | 第 2 次后          | 第 3 次后 | 退出值   | 更新位置                            |
| --------------------------- | ----------- | --------- | ------------------ | --------- | -------- | ----------------------------------- |
| `iomap_iter.pos`            | 0           | 4096      | 8192               | 16384     | 16384    | `iomap_iter_advance()`              |
| `iomap_iter.len`            | 16384       | 12288     | 8192               | 0         | 0        | 同上                                |
| `iomap_iter.iter_start_pos` | 0           | 0         | 4096               | 8192      | 8192     | `iomap_iter_done()`                 |
| `iomap_iter.status`         | 0           | 0         | 0                  | 0         | 0        | `iomap_iter()` 每次 `next()` 后清零 |
| `iomap_iter.flags`          | 0           | 0         | 0                  | 0         | 0        | 全程不变（EROFS 只读）              |
| `iomap_iter.iomap.offset`   | 0           | 0         | 4096               | 8192      | 8192     | `erofs_iomap_begin()`               |
| `iomap_iter.iomap.length`   | 0           | 4096      | 4096               | 8192      | 8192     | 同上                                |
| `iomap_iter.iomap.type`     | 0           | 2         | 0                  | 2         | 2        | 同上                                |
| `iomap_iter.iomap.addr`     | 0           | 0x103000  | 0xffffffffffffffff | 0x104000  | 0x104000 | 同上                                |
| `iomap_iter.srcmap`         | 全 0        | 全 0      | 全 0               | 全 0      | 全 0     | 从未写入                            |
| `iomap_iter.fbatch`         | NULL        | NULL      | NULL               | NULL      | NULL     | 读路径不使用                        |
| `iomap_iter.private`        | `&iter_ctx` | 不变      | 不变               | 不变      | 不变     | 构造时指定                          |

#### 2.4 地址映射汇总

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

[full events](https://raw.githubusercontent.com/l3b2w1/l3b2w1.github.io/master/log/2026-12-17-iomap-trace-read-events.txt)

[full events file ino45](https://raw.githubusercontent.com/l3b2w1/l3b2w1.github.io/master/log/2026-12-17-iomap-trace-read-events-ino45.txt)

---

## 6. 核心调用栈与关键时机

[full function graph](https://raw.githubusercontent.com/l3b2w1/l3b2w1.github.io/master/log/2026-12-17-iomap-trace-read-func-graph.txt)  

按时间顺序，把这次 ino=45 读取的核心调用栈提炼如下。

#### 6.1 入口与 page cache 未命中

```
__x64_sys_read → ksys_read → vfs_read
  → rw_verify_area（VFS 权限检查）
  → erofs_file_read_iter                 f_op->read_iter
      → filemap_read
          → filemap_get_pages
              ├─ filemap_get_read_batch   页缓存未命中
              └─ page_cache_sync_ra
                    → page_cache_ra_order → do_page_cache_ra → page_cache_ra_unbounded
```

dd 发起 read 系统调用，经 VFS 进入 EROFS 的 `read_iter`；普通读走 `filemap_read`，页缓存中没有这 16 KiB，转入同步 readahead。

#### 6.2 分配 folio 与 readahead

```
page_cache_ra_unbounded
  ├─ filemap_alloc_folio_noprof ×4        分配 4 个 4 KiB folio
  ├─ filemap_add_folio ×4                 加入页缓存
  └─ read_pages
        ├─ blk_start_plug
        └─ erofs_readahead                a_ops->readahead
              ├─ erofs_real_inode
              └─ iomap_readahead          iter{pos=0, len=16384}
```

4 个 folio 先分配并挂入页缓存，然后 `read_pages` 调 EROFS 的 `readahead`，进入 `iomap_readahead` 开始迭代。

`iomap_readahead()` 的循环骨架：

```c
while (iomap_iter(&iter, next) > 0) {
        iter.status = iomap_readahead_iter(&iter, ctx, &cur_bytes_submitted);
        iomap_read_submit(&iter, ctx);
}
```

- `iomap_iter()`：调 `next` 回调（`erofs_iomap_next`）结束上一段、产出下一段映射；
- `iomap_readahead_iter()`：在本段映射内用 `readahead_folio()` 取 folio，对每个 folio 调 `iomap_read_folio_iter()`（`ctx->ops->read_folio_range` 挂 bio，或 ZERO/INLINE 分支），并 `iomap_iter_advance` 推进 `pos/len`；
- `iomap_read_submit()`：本段 folio 处理完后，调 `ctx->ops->submit_read`（默认 `iomap_bio_submit_read → submit_bio`）提交已组好的 bio。

一句话：**按 iomap 映射段推进 readahead：每轮先由 `iomap_iter()` 取下一段“文件逻辑区间→磁盘物理区间”的映射，再由 `iomap_readahead_iter()` 把这段覆盖的 folio 逐个加入 bio，最后在段末由 `iomap_read_submit()` 提交这个 bio。**

#### 6.3 第 1 次迭代：MAPPED [0,4096)

```
iomap_iter #1 → erofs_iomap_next #1 → erofs_iomap_begin #1
  ├─ erofs_map_blocks → erofs_read_metabuf → erofs_bread
  │     → read_cache_folio → do_read_cache_folio → __filemap_get_folio_mpol
  └─ erofs_map_dev
```

`next` 回调（函数指针）进入 EROFS 的 `begin`；  
`erofs_map_blocks` 读 chunk 索引（命中页缓存），`erofs_map_dev` 取 bdev，产出 MAPPED 段 `[0,4096) addr=0x103000`。

#### 6.4 folio0 读与 bio#1

```
iomap_read_folio_iter folio0
  ├─ ifs_alloc.isra.0                    i_blocks_per_folio=1 → 返回 NULL
  ├─ iomap_adjust_read_range
  ├─ iomap_iter_advance (0)
  ├─ iomap_bio_read_folio_range          新建 bio#1：bio_alloc_bioset + bio_add_folio_nofail
  └─ iomap_iter_advance (4096)
iomap_bio_submit_read #1 → submit_bio → submit_bio_noacct → __submit_bio
  → blk_mq_submit_bio → blk_add_rq_to_plug
```

folio0 走 READ 分支，分配 bio#1（起始扇区 0x818）并提交；bio#1 排在 plug 队列中，尚未下发给 virtio。

#### 6.5 第 2 次迭代：HOLE [4096,8192)

```
iomap_iter #2 → erofs_iomap_next #2
  ├─ iomap_iter_continue #1             ret=1，随后 memset
  └─ erofs_iomap_begin #2 → erofs_map_blocks → … → erofs_bread
iomap_read_folio_iter folio1
  ├─ iomap_adjust_read_range
  ├─ iomap_iter_advance (0)
  ├─ iomap_set_range_uptodate           ZERO：folio_zero_range 填零，不发 bio
  └─ iomap_iter_advance (4096)
```

第 2 段是 HOLE，只做内存填零，不提交 I/O。

#### 6.6 第 3 次迭代：MAPPED [8192,16384)

```
iomap_iter #3 → erofs_iomap_next #3
  ├─ iomap_iter_continue #2
  └─ erofs_iomap_begin #3 → erofs_map_blocks → … → erofs_bread → erofs_map_dev
iomap_read_end → folio_unlock           folio1 切换收尾（仅 1 次）
```

chunk2+3 合并为 8192 字节；folio1 处理完、切换到下一个 folio 时调用 `iomap_read_end` 解锁。

#### 6.7 folio2、folio3 与合并 bio#2

```
iomap_read_folio_iter folio2
  └─ iomap_bio_read_folio_range         新建 bio#2：bio_alloc_bioset + bio_add_folio_nofail（不提交）
iomap_read_folio_iter folio3
  └─ iomap_bio_read_folio_range         bio_add_folio 追加进 bio#2（无 bio_alloc_bioset）
iomap_bio_submit_read #2 → submit_bio → … → blk_mq_submit_bio
```

folio2 分配 bio#2（起始扇区 0x820）后挂起；  
folio3 通过 `bio_add_folio` 追加进同一个 bio；随后 `submit_read #2` 一次提交 8 KiB（扇区 0x820~0x83F）。

#### 6.8 第 4 次迭代退出与 plug 下发

```
iomap_iter #4 → erofs_iomap_next #4 → iomap_iter_continue #3    ret=0
read_pages 末尾：
blk_finish_plug → __blk_flush_plug → blk_mq_flush_plug_list
  → blk_mq_dispatch_queue_requests → virtio_queue_rqs
      ├─ virtblk_prep_rq.isra.0
      └─ virtblk_add_req_batch → virtblk_add_req → virtqueue_add_sgs
          → virtqueue_kick_prepare → virtqueue_notify → vp_notify
```

第 4 次 `next` 返回 0，迭代退出；`read_pages` 末尾的 `blk_finish_plug` 把 plug 中的 bio#1、bio#2 真正下发给 virtio。

#### 6.9 iter 迭代的退出判定

退出判定由 `iomap_iter_continue()`（`fs/iomap/iter.c`）完成，它在 `iomap_iter_next()` 的 end 回调之后、begin 回调之前被调用。`iomap_iter_next()` 的实际顺序是：`if (iomap->length)` → end 回调（上一段）→ `iomap_iter_continue()` → 若 ret>0 → begin 回调（下一段）；而 folio 的“处理”由 `iomap_iter()` 返回 >0 后调用者（`iomap_readahead_iter()` / `iomap_read_folio()` 循环体）里的 `iomap_read_folio_iter()` 完成。

**嵌套调用栈（含退出判定，第 4 次迭代实测）**

```
erofs_file_read_iter
  -> filemap_read
    -> page_cache_sync_ra / page_cache_ra_unbounded
      -> read_pages -> erofs_readahead
        -> iomap_readahead                       while (iomap_iter(&iter, next) > 0)
          ├─ iomap_iter                          fs/iomap/iter.c
          │    └─ next = erofs_iomap_next        fs/erofs/data.c
          │         └─ iomap_iter_next           include/linux/iomap.h（__always_inline）
          │              ├─ if (iomap->length)   （上一段映射存在）
          │              │    ├─ end = erofs_iomap_end(inode, iter_start_pos, len, advanced, flags, iomap)
          │              │    ├─ iomap_iter_continue(iter, iomap, srcmap, ret)
          │              │    │     ├─ stale    = iomap->flags & IOMAP_F_STALE
          │              │    │     ├─ advanced = iter->pos - iter->iter_start_pos
          │              │    │     ├─ if (ret < 0 && !advanced) return ret;   // 错误提前返回
          │              │    │     ├─ if (WARN_ON_ONCE(iter->status > 0)) ret = -EIO;
          │              │    │     ├─ else if (iter->status < 0) ret = iter->status;  // 错误退出
          │              │    │     ├─ else if (iter->len == 0 || (!advanced && !stale)) ret = 0;  // 退出
          │              │    │     └─ else ret = 1;   // 继续：memset(iomap/srcmap, 0)
          │              │    └─ if (ret <= 0) return ret;   // 第 4 次：ret=0 → 不进入 begin
          │              └─ begin = erofs_iomap_begin(...)   // 仅 ret>0 时调用（第 1~3 次）
          │
          └─ 调用者（ret>0 时）：iomap_readahead_iter   fs/iomap/buffered-io.c
                ├─ readahead_folio(ctx->rac) / 切换时 iomap_read_end(ctx->cur_folio, *cur_bytes_submitted)
                └─ iomap_read_folio_iter(iter, ctx, &cur_bytes_submitted)
                     ├─ ZERO / INLINE 分支
                     ├─ READ：ctx->ops->read_folio_range(iter, ctx, plen)
                     │        if (*bytes_submitted == folio_len || !ifs) ctx->cur_folio = NULL;  // folio 级退出
                     └─ iomap_iter_advance(iter, plen)   fs/iomap/iter.c
                              iter->pos += count; iter->len -= count;
```

`iomap_iter_advance()` 是唯一直接写 `iter->pos/len` 的地方（`fs/iomap/iter.c`），`iomap_iter_advance_full()` 只是 `iomap_iter_advance(iter, iomap_length(iter))` 的内联包装（`include/linux/iomap.h`）。

**三层退出关系（错误返回 / 请求级退出 / 段级防死循环 + folio 级）**

| 层级 | 判定位置 | 条件 | 结果 | 本案例（ino=45） |
|---|---|---|---|---|
| 错误返回 | `iomap_iter_continue()` 开头 | `ret < 0 && !advanced` | 直接 return ret | 未触发（end ret=4096/4096/8192） |
| 错误退出 | `iomap_iter_continue()` | `iter->status < 0`（或 `>0` → WARN + -EIO） | ret = status（负 errno） | 未触发（status=0） |
| 请求级退出 | `iomap_iter_continue()` | `iter->len == 0` | ret = 0 → `iomap_iter` 返回 0 → while 退出 | 第 4 次：iter.len=0 → ret=0 |
| 段级防死循环 | `iomap_iter_continue()` | `!advanced && !stale` | ret = 0 退出 | 未触发（advanced 4096/4096/8192） |
| folio 级退出 | `iomap_read_folio_iter()` READ 分支 | `*bytes_submitted == folio_len \|\| !ifs` | `ctx->cur_folio = NULL` → 下次 `iomap_readahead_iter` 取新 folio | 每 folio 触发（4 次） |

**判定逻辑（源码，`fs/iomap/iter.c` 的 `iomap_iter_continue()`）**

`iomap_iter()` 侧（`fs/iomap/iter.c`）：`ret = next(...)` 后先 `iter->status = 0`；`ret > 0` 调 `iomap_iter_done()`（置 `iter_start_pos = iter->pos`）；  
`ret < 0` 调 `iomap_iter_clean_fbatch()`；`ret == 0` 直接返回，调用者 `while (iomap_iter(&iter, next) > 0)` 循环结束。

**实测日志对照（`events-ino45-len.txt`）**

`iomap_iter_advance`（4 次）：

```
advance: count=4096 pos=0->4096 len=16384->12288
advance: count=4096 pos=4096->8192 len=12288->8192
advance: count=4096 pos=8192->12288 len=8192->4096
advance: count=4096 pos=12288->16384 len=4096->0
```

`iomap_iter_continue`（3 次，对应迭代②③④的 end）：

```
continue: stale=0 advanced=4096 status=0 iter.len=12288 -> ret=1
continue: stale=0 advanced=4096 status=0 iter.len=8192 -> ret=1
continue: stale=0 advanced=8192 status=0 iter.len=0 -> ret=0
```

第 4 次迭代实测打印：

```
iomap_iter: enter: ino=45 pos=16384 len=0 start=8192 status=0 flags=0x0 | iomap{off=8192,len=8192,type=2,addr=0x104000,flags=0x0}
iomap_iter_next enter: ino=45 pos=16384 len=0 start=8192 | cur iomap{off=8192,len=8192,type=2,addr=0x104000}
iter_next/end: iter{pos=16384,len=0,start=8192} advanced=8192 -> iomap_length_trim(iter, pos=8192, len=8192)
iomap_length_trim: in{pos=8192,len=8192} ... end=16384 end-pos=8192 -> ret=8192
iter_next/end: trimmed len=8192 -> end(inode=45, pos=8192, len=8192, written=8192, flags=0x0)
erofs_iomap_end: ino=45 pos=8192 length=8192 written=8192 flags=0x0 iomap{type=2,off=8192,len=8192,addr=0x104000}
iter_next/end: end ret=8192
iomap_iter_continue: continue: stale=0 advanced=8192 status=0 iter.len=0 -> ret=0
iomap_iter: after next: ret=0 pos=16384 len=0 | iomap{off=8192,len=8192,type=2,addr=0x104000,flags=0x0}
iomap_iter: exit: ret=0 pos=16384 len=0 start=8192 | iomap{off=8192,len=8192,type=2,addr=0x104000}
```

本次退出由请求级条件 `iter->len == 0` 命中（第 4 次 `pos=16384 len=0`、`advanced=8192`、`status=0`），`iomap_iter_continue()` 返回 0，`iomap_iter()` 返回 0，`iomap_readahead()` 的 while 循环结束；`advanced`/`stale` 负责防无进展死循环，`status` 负责错误传播。

#### 6.10 等待 I/O 完成：io_schedule

```
filemap_get_pages：filemap_get_read_batch（folio 尚未 uptodate）
  → io_schedule → schedule（切到 idle）
  → finish_wait → filemap_get_read_batch（folio 已 uptodate）
```

readahead 提交后 folio 还没读回，   
`filemap_get_pages` 等待 folio 就绪时调用 `io_schedule` 睡眠让出 CPU（实测约 114 us）：  
`io_schedule_prepare` 置 `in_iowait=1` 并 `blk_flush_plug`，`schedule()` 切换，bio 完成中断唤醒后返回。

#### 6.11 拷贝到用户缓冲区：用户页缺页

```
filemap_read 拷贝循环：folio_mark_accessed ×4
copy_folio_to_iter → copy_to_user
  → 用户页缺页（#PF）
      → lock_mm_and_find_vma → find_vma → handle_mm_fault → __handle_mm_fault
          ├─ vma_alloc_folio_noprof     分配匿名 folio
          └─ map_anon_folio_pte_nopf    建立 PTE
  （共 3 次缺页）
touch_atime → 返回
```

页缓存数据拷回 dd 用户缓冲区时，3 个用户页首次写入触发匿名页缺页，`handle_mm_fault` 为其分配匿名 folio 并建立 PTE；之后 `touch_atime`，`filemap_read` 返回。

#### 6.12 全流程时间线

```
syscall → vfs_read → erofs_file_read_iter → filemap_read
  → page_cache_sync_ra（分配 4 个 folio）→ read_pages → erofs_readahead → iomap_readahead
      → 迭代① MAPPED → folio0 READ → bio#1 提交（plug 排队）
      → 迭代② HOLE   → folio1 填零
      → 迭代③ MAPPED → folio2 分配 bio#2 → folio3 追加 → bio#2 提交
      → 迭代④ ret=0
  → blk_finish_plug（bio#1、bio#2 下发给 virtio）
  → io_schedule（等待 folio 就绪）
  → filemap_read 拷贝（3 次用户页缺页）→ touch_atime → 返回
```

#### 6.13 全栈（折叠）

```
__x64_sys_read
   └─ ksys_read
      └─ vfs_read
         ├─ rw_verify_area   (VFS 权限检查)
         └─ erofs_file_read_iter   * f_op->read_iter
            └─ filemap_read
               ├─ filemap_get_pages
               │  ├─ filemap_get_read_batch ×3
               │  ├─ page_cache_sync_ra
               │  │  ├─ inode_to_bdi
               │  │  └─ page_cache_ra_order
               │  │     └─ do_page_cache_ra
               │  │        └─ page_cache_ra_unbounded
               │  │           ├─ filemap_alloc_folio_noprof ×4
               │  │           ├─ filemap_add_folio ×4
               │  │           └─ read_pages
               │  │              ├─ blk_start_plug
               │  │              ├─ erofs_readahead   * a_ops->readahead
               │  │              │  ├─ erofs_real_inode
               │  │              │  └─ iomap_readahead
               │  │              │     ├─ iomap_iter ×4
               │  │              │     │  ├─ erofs_iomap_next ×4   * next 回调
               │  │              │     │  │  └─ (内联 iomap_iter_next ×4)
               │  │              │     │  │     ├─ erofs_iomap_end ×3   (内联 end 回调，迭代②③④)
               │  │              │     │  │     ├─ iomap_iter_continue ×3
               │  │              │     │  │     └─ erofs_iomap_begin ×3   * begin 回调
               │  │              │     │  │        ├─ erofs_map_blocks ×3
               │  │              │     │  │        │  └─ erofs_read_metabuf ×3
               │  │              │     │  │        │     └─ erofs_bread ×3
               │  │              │     │  │        │        └─ read_cache_folio ×3
               │  │              │     │  │        │           └─ do_read_cache_folio ×3
               │  │              │     │  │        │              ├─ __filemap_get_folio_mpol ×3
               │  │              │     │  │        │              │  └─ filemap_get_entry ×3
               │  │              │     │  │        │              └─ folio_mark_accessed ×3
               │  │              │     │  │        └─ erofs_map_dev ×2
               │  │              │     │  └─ (内联 iomap_iter_done ×3，迭代①②③)
               │  │              │     ├─ iomap_read_folio_iter ×4   (iomap_readahead_iter 内联)
               │  │              │     │  ├─ iomap_adjust_read_range ×4
               │  │              │     │  ├─ iomap_iter_advance ×8
               │  │              │     │  ├─ iomap_bio_read_folio_range ×3   * ctx->ops->read_folio_range
               │  │              │     │  │  ├─ bio_alloc_bioset ×2
               │  │              │     │  │  ├─ bio_add_folio_nofail ×2
               │  │              │     │  │  │  └─ __bio_add_page ×2
               │  │              │     │  │  └─ bio_add_folio
               │  │              │     │  │     └─ bio_add_page
               │  │              │     │  │        └─ __bio_add_page
               │  │              │     │  └─ iomap_set_range_uptodate
               │  │              │     ├─ iomap_bio_submit_read ×2   * ctx->ops->submit_read
               │  │              │     │  └─ submit_bio ×2
               │  │              │     │     └─ submit_bio_noacct ×2
               │  │              │     │        └─ submit_bio_noacct_nocheck ×2
               │  │              │     │           ├─ blk_cgroup_bio_start ×2
               │  │              │     │           └─ __submit_bio ×2
               │  │              │     │              └─ blk_mq_submit_bio ×2
               │  │              │     │                 ├─ blk_attempt_plug_merge ×2   (仅第 2 次有子调用)
               │  │              │     │                 │  ├─ blk_rq_merge_ok
               │  │              │     │                 │  └─ blk_attempt_bio_merge.part.0
               │  │              │     │                 │     └─ bio_attempt_back_merge
               │  │              │     │                 │        ├─ ll_back_merge_fn
               │  │              │     │                 │        ├─ bio_seg_gap
               │  │              │     │                 │        └─ blk_account_io_merge_bio.part.0
               │  │              │     │                 ├─ blk_mq_sched_bio_merge
               │  │              │     │                 ├─ __blk_mq_alloc_requests
               │  │              │     │                 │  ├─ blk_mq_get_tag
               │  │              │     │                 │  ├─ blk_mq_rq_ctx_init.isra.0
               │  │              │     │                 │  └─ blk_mq_rq_late_init
               │  │              │     │                 ├─ blk_add_rq_to_plug
               │  │              │     │                 ├─ bio_split_rw
               │  │              │     │                 │  ├─ bio_split_io_at
               │  │              │     │                 │  └─ bio_submit_split
               │  │              │     │                 └─ blk_queue_exit
               │  │              │     ├─ iomap_read_end
               │  │              │     │  └─ folio_unlock
               │  │              │     └─ (while 循环)
               │  │              └─ blk_finish_plug
               │  │                 └─ __blk_flush_plug
               │  │                    └─ blk_mq_flush_plug_list
               │  │                       └─ blk_mq_dispatch_queue_requests
               │  │                          └─ virtio_queue_rqs
               │  │                             ├─ virtblk_prep_rq.isra.0
               │  │                             │  ├─ __blk_rq_map_sg
               │  │                             │  └─ blk_mq_start_request
               │  │                             │     └─ blk_add_timer
               │  │                             └─ virtblk_add_req_batch
               │  │                                ├─ virtblk_add_req
               │  │                                │  └─ virtqueue_add_sgs
               │  │                                ├─ virtqueue_kick_prepare
               │  │                                │  └─ virtqueue_kick_prepare_split
               │  │                                └─ virtqueue_notify
               │  │                                   └─ vp_notify
               │  ├─ io_schedule   (等待 folio uptodate)
               │  │  └─ schedule
               │  └─ finish_wait
               ├─ folio_mark_accessed ×4
               ├─ lock_mm_and_find_vma ×3
               │  └─ find_vma ×3
               ├─ handle_mm_fault ×3
               │  └─ __handle_mm_fault ×3
               └─ touch_atime
```

---

## 7. 结论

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

## 8. struct iomap 全字段演变

#### 8.1 `sparse16k`（ino=45）实测字段变化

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

#### 8.2 从字段看出的四点事实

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

---

## 9. `m_llen` 的推导（sparse16k，ino=45）

#### 0. 目标打印

```
IOMAPDBG fs/erofs/data.c:318 erofs_iomap_begin: erofs_map_blocks: ino=45 m_la=0 m_llen=4096 m_flags=0x1 m_pa=0x103000 m_deviceid=0 ret=0
```

（`events-ino-45.txt` 第 8 条，第 1 次迭代的 `erofs_map_blocks` 结果）

调用路径：`erofs_iomap_begin` → `erofs_map_blocks` → `erofs_map_chunks`（ino=45 的 `datalayout` 为 `EROFS_INODE_CHUNK_BASED`）。

`erofs_iomap_begin()` 在调用 `erofs_map_blocks()` 前先设置 `map.m_la = offset`（0）、`map.m_llen = length`（16384）；进入 `erofs_map_chunks()` 后 `map->m_llen` 会被重置为 0 再重新计算。

#### 1. 输入数据（实测镜像 `chunk.erofs`）

| 项                        | 值                                       | 来源                                                                                                                             |
| ------------------------- | ---------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| inode 号 / 大小           | ino=45，`i_size=16384`                   | `dump.erofs --path=/sparse16k`                                                                                                   |
| 布局                      | `Layout: 4`（`EROFS_INODE_CHUNK_BASED`） | 同上；inode 的 `i_format=0x0008`，`(0x0008>>1)&7=4`，bit0=0（compact）                                                           |
| `chunkbits` / `chunksize` | 12 / 4096                                | `mkfs.erofs --chunksize=4096`（mkimg.sh）                                                                                        |
| `sb->s_blocksize`         | 4096（`s_blocksize_bits=12`）            | `dump.erofs -s`                                                                                                                  |
| `sbi->meta_blkaddr`       | 0                                        | `dump.erofs -s`：inode metadata start block 0                                                                                    |
| `sbi->islotbits`          | 5                                        | `fs/erofs/super.c`：`ilog2(sizeof(struct erofs_inode_compact))` = ilog2(32)                                                      |
| `inode_isize`             | 32                                       | `fs/erofs/inode.c`：compact inode 取 `sizeof(struct erofs_inode_compact)`（`fs/erofs/erofs_fs.h` 中 `BUILD_BUG_ON` 断言等于 32） |
| `xattr_isize`             | 0                                        | `fs/erofs/inode.c`：`i_xattr_icount=0` → 0；dump 显示 `Xattr size: 0`                                                            |
| `chunkformat`             | 0                                        | mkfs 默认 `FORCE_INODE_BLOCK_MAP`（erofs-utils `mkfs/main.c`），未置 `EROFS_CHUNK_FORMAT_INDEXES`（0x20）                        |
| `unit`                    | 4                                        | 上项未置 INDEXES → `EROFS_BLOCK_MAP_ENTRY_SIZE = sizeof(__le32) = 4`（`fs/erofs/erofs_fs.h`）                                    |
| `addrmask`                | 0xFFFFFFFF                               | 未置 `EROFS_CHUNK_FORMAT_48BIT` → `BIT_ULL(32)-1`                                                                                |
| `m_la`                    | 0                                        | 本次迭代 `offset=0`                                                                                                              |

NID 45 的 inode 位于文件偏移 `0x5A0`（45×32），inode 头 32 字节之后紧跟 chunk 索引数组（`0x5C0` 起）。`hexdump -C -s 0x5C0 -n 32 chunk.erofs`：

```
000005c0  03 01 00 00 ff ff ff ff  04 01 00 00 05 01 00 00
000005d0  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00
```

即 4 字节一项的 block map：

| 索引             | 原始值                   | 含义                                                       |
| ---------------- | ------------------------ | ---------------------------------------------------------- |
| `idx[0]`         | `0x00000103`             | 块 0x103 → 字节 0x103000（chunk0，MAPPED）                 |
| `idx[1]`         | `0xFFFFFFFF`             | `(u32)EROFS_NULL_ADDR` → `EROFS_NULL_ADDR`（chunk1，空洞） |
| `idx[2]`         | `0x00000104`             | 块 0x104 → 字节 0x104000（chunk2，MAPPED）                 |
| `idx[3]`         | `0x00000105`             | 块 0x105 → 字节 0x105000（chunk3，MAPPED）                 |
| `idx[4]`（越界） | `0x00000000`（0x5D0 处） | 下一个 inode slot 的 0 值                                  |

#### 2. 关键源码（`fs/erofs/data.c` 的 `erofs_map_chunks()`）

```c
static int erofs_map_chunks(struct inode *inode, struct erofs_map_blocks *map)
{
	struct erofs_buf buf = __EROFS_BUF_INITIALIZER;
	struct super_block *sb = inode->i_sb;
	struct erofs_inode *vi = EROFS_I(inode);
	struct erofs_inode_chunk_index *idx;
	unsigned int unit = vi->chunkformat & EROFS_CHUNK_FORMAT_INDEXES ?
			sizeof(*idx) : EROFS_BLOCK_MAP_ENTRY_SIZE;
	erofs_blk_t addrmask = (vi->chunkformat & EROFS_CHUNK_FORMAT_48BIT) ?
			BIT_ULL(48) - 1 : BIT_ULL(32) - 1;
	u64 nr = map->m_la >> vi->chunkbits, chunksize = 1ULL << vi->chunkbits;
	erofs_off_t pos = ALIGN(erofs_iloc(inode) + vi->inode_isize +
			vi->xattr_isize, unit) + unit * nr;
	erofs_off_t endpos = round_up(pos + 1, sb->s_blocksize);
	u64 last, addr;

	idx = erofs_read_metabuf(&buf, sb, pos, erofs_inode_in_metabox(inode));
	if (IS_ERR(idx))
		return PTR_ERR(idx);

	map->m_la = nr << vi->chunkbits;
	map->m_llen = 0;
	nr = 0;
	do {
		if (unit == EROFS_BLOCK_MAP_ENTRY_SIZE) {
			addr = le32_to_cpu(((__le32 *)idx)[nr]);
			if (addr == (u32)EROFS_NULL_ADDR)
				addr = EROFS_NULL_ADDR;
		} else { ... }
		if (!nr) {
			last = addr;
			continue;
		}
		/* expand and account the prior chunk here */
		map->m_llen += chunksize;
		if (last != EROFS_NULL_ADDR)
			last += erofs_blknr(sb, chunksize);
	} while (addr == last && pos + (++nr) * unit < endpos);

	if (last != EROFS_NULL_ADDR) {
		map->m_pa = erofs_pos(sb, last & addrmask) - map->m_llen;
		map->m_deviceid = last >> 48;
		map->m_flags = EROFS_MAP_MAPPED;
	}
	if (addr == last)
		map->m_llen += chunksize;
	map->m_llen = min_t(erofs_off_t, map->m_llen,
			    round_up(inode->i_size - map->m_la, sb->s_blocksize));
	erofs_put_metabuf(&buf);
	return 0;
}
```

相关宏：`EROFS_NULL_ADDR = -1`（`fs/erofs/erofs_fs.h`，作为 u64 即 `0xffffffffffffffff`）；  
`erofs_blknr(sb, pos) = pos >> s_blocksize_bits`（`fs/erofs/internal.h`）；  
`erofs_pos(sb, blk) = blk << s_blocksize_bits`（`fs/erofs/internal.h`）；  
`round_up(x, y) = (((x)-1 | (y)-1) + 1)`（`include/linux/math.h`）；  
`ALIGN(x, a) = ((x)+(a-1)) & ~(a-1)`（`include/vdso/align.h`、`include/uapi/linux/const.h`）。

#### 3. `pos` 一行中每个变量的值

`pos = ALIGN(erofs_iloc(inode) + inode_isize + xattr_isize, unit) + unit * nr;`

| 变量                | 值                | 计算                                                                                                                                                                                                                                   |
| ------------------- | ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `erofs_iloc(inode)` | **0x5A0**（1440） | `fs/erofs/internal.h` 的 `erofs_iloc()`：`erofs_pos(sb, meta_blkaddr=0) + (nid_lo << islotbits)` = 0 + (45 << 5) = 1440；`nid_lo = nid & EROFS_DIRENT_NID_MASK`（mask = `BIT_ULL(63)-1`，`fs/erofs/erofs_fs.h`）= 45；非 metabox inode |
| `inode_isize`       | **32**（0x20）    | `sizeof(struct erofs_inode_compact)`                                                                                                                                                                                                   |
| `xattr_isize`       | **0**             | `i_xattr_icount = 0`                                                                                                                                                                                                                   |
| `unit`              | **4**             | 未置 INDEXES → `sizeof(__le32)`                                                                                                                                                                                                        |
| `nr`                | **0**             | `m_la >> chunkbits = 0 >> 12`                                                                                                                                                                                                          |

代入：

```
erofs_iloc + inode_isize + xattr_isize = 0x5A0 + 0x20 + 0 = 0x5C0 (1472)
ALIGN(0x5C0, 4) = ((0x5C0 + 3) & ~3) = 0x5C0        （0x5C0 已是 4 的倍数）
unit * nr       = 4 * 0 = 0
pos             = 0x5C0 + 0 = 0x5C0 (1472)
endpos          = round_up(0x5C0 + 1, 0x1000) = 0x1000
```

`pos=0x5C0` 与 `hexdump -s 0x5C0` 看到的 `idx[0]` 起始位置一致。

#### 4. do-while 循环逐轮推演

初始：`map->m_la = 0`、`map->m_llen = 0`、`nr = 0`、`chunksize = 4096`。

###### 第 1 轮（nr = 0）

- `addr = le32_to_cpu(idx[0]) = 0x00000103`（不等于 `(u32)EROFS_NULL_ADDR`），`addr = 0x103`。
- `if (!nr) { last = addr; continue; }` → `last = 0x103`，`continue` 跳到 `while` 条件判断。
- `while (addr == last && pos + (++nr) * unit < endpos)`：
  - `addr == last`：`0x103 == 0x103` 为真 → 继续求值第二项（`++nr` 在 `&&` 短路保护下才执行）；
  - `pos + (++nr) * unit`：`++nr` 使 `nr` 变为 1，`0x5C0 + 1*4 = 0x5C4 < 0x1000` 为真；
  - → 进入第 2 轮。
- 本轮结束时 `m_llen` 仍为 0。

###### 第 2 轮（nr = 1）

- `addr = le32_to_cpu(idx[1]) = 0xFFFFFFFF`；`addr == (u32)EROFS_NULL_ADDR` 为真 → `addr = EROFS_NULL_ADDR = 0xffffffffffffffff`。
- `!nr` 为假（nr=1），进入 `map->m_llen += chunksize` 与 `last` 更新：
  - `map->m_llen += chunksize` → `m_llen = 0 + 4096 = 4096`；
  - `last != EROFS_NULL_ADDR`（`0x103 != NULL`）→ `last += erofs_blknr(sb, chunksize)` = `0x103 + (4096 >> 12)` = `0x103 + 1` = `0x104`。
- `while` 条件：`addr == last` 即 `0xffffffffffffffff == 0x104` 为假 → 短路，`++nr` 不再求值（`nr` 保持 1）→ 退出循环。

###### 循环结束后（`if (last != EROFS_NULL_ADDR) { ... }` 与 `min_t(...)`）

- `if (last != EROFS_NULL_ADDR)`：`last = 0x104`，成立：
  - `map->m_pa = erofs_pos(sb, last & addrmask) - map->m_llen`；
    `last & 0xFFFFFFFF = 0x104`，`erofs_pos(sb, 0x104) = 0x104 << 12 = 0x104000`；
    `m_pa = 0x104000 - 4096 = 0x103000`；
  - `map->m_deviceid = last >> 48 = 0`；
  - `map->m_flags = EROFS_MAP_MAPPED`（0x1）。
- `if (addr == last)`：`0xffffffffffffffff == 0x104` 为假 → 不执行 `m_llen += chunksize`。
- `map->m_llen = min_t(erofs_off_t, 4096, round_up(16384 - 0, 4096))` = `min(4096, 16384)` = **4096**。
- `erofs_put_metabuf(&buf)`；`return 0`。

#### 5. 结果与打印对照

| 字段         | 计算值                    | 打印值          |
| ------------ | ------------------------- | --------------- |
| `m_la`       | 0                         | `m_la=0`        |
| `m_llen`     | **4096**                  | `m_llen=4096`   |
| `m_flags`    | 0x1（`EROFS_MAP_MAPPED`） | `m_flags=0x1`   |
| `m_pa`       | 0x103000                  | `m_pa=0x103000` |
| `m_deviceid` | 0                         | `m_deviceid=0`  |
| `ret`        | 0                         | `ret=0`         |

#### 6. 同文件另外两次迭代对照

| 迭代 | `m_la` | `nr` | `pos` | 循环过程                                                                                                                                                            | `m_llen` | `m_pa`                 | `m_flags` |
| ---- | ------ | ---- | ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- | ---------------------- | --------- |
| ①    | 0      | 0    | 0x5C0 | nr=0 `idx[0]=0x103` → last=0x103；nr=1 `idx[1]=NULL`，m_llen+=4096，last=0x104，`addr!=last` 退出                                                                   | 4096     | 0x104000-4096=0x103000 | 0x1       |
| ②    | 4096   | 1    | 0x5C4 | nr=0 `idx[0]=NULL` → last=NULL；nr=1 `idx[1]=0x104`，m_llen+=4096，last 仍 NULL，`addr!=last` 退出                                                                  | 4096     | 不设置（保持 0）       | 0x0       |
| ③    | 8192   | 2    | 0x5C8 | nr=0 `idx[0]=0x104` → last=0x104；nr=1 `idx[1]=0x105`，m_llen=4096，last=0x105，连续继续；nr=2 读到 0x5D0 处 0x00000000，m_llen=8192，last=0x106，`addr!=last` 退出 | 8192     | 0x106000-8192=0x104000 | 0x1       |

三次打印与上表一致（`events-ino-45.txt` 第 8、32、54 条）：

```
m_la=0    m_llen=4096 m_flags=0x1 m_pa=0x103000
m_la=4096 m_llen=4096 m_flags=0x0 m_pa=0x0
m_la=8192 m_llen=8192 m_flags=0x1 m_pa=0x104000
```

#### 7. 结论

- `m_llen` 的算法是：从 `m_la` 对应的 chunk（`nr` 重新从 0 计数）开始扫描 chunk 索引；  
  每确认一个连续 chunk（本轮 `addr` 等于上一块号加 1）就在下一轮 `m_llen += chunksize`；   
  遇到不连续（地址不等于「前一块号+1」，包括 `EROFS_NULL_ADDR` 空洞）立即退出；  
  最后用 `min(m_llen, round_up(i_size - m_la, blocksize))` 截到 EOF。
- 第 1 次迭代 `m_llen = 4096` 的直接原因：  
  chunk0 为块 0x103，而 chunk1 是 `0xFFFFFFFF`（空洞），循环在 nr=1 只给 chunk0 累加了一个 `chunksize`（4096）就因 `addr(NULL) != last(0x104)` 退出；  
  `addr == last` 补加分支不成立，`min(4096, 16384)` 也不再截断，故最终为 4096。