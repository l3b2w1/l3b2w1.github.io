---
layout:     post
title:      IOMAP 写路径跟踪（ext4 DIO write）
subtitle:
date:       2026-12-21
author:     icecube
header-img: img/bluelinux.jpg
catalog: true
tags:
  - fs
---

# iomap 写路径跟踪报告（ext4 DIO write）

## 0. 测试命令

物理机起虚拟机

```
qemu-system-x86_64 -m 8192 -smp 4 -nographic \
 -kernel arch/x86/boot/bzImage --enable-kvm \
 -initrd /sdd/erofs/erofs-boot-initrd.img \
 -append 'console=ttyS0 rdinit=/init' \
 -drive file=/sdd/erofs/erofs-rootfs-ext4.img,format=raw,if=virtio \
 -drive file=/sdd/erofs/iomap-trace-write-path-ext4/ext4-write.img,format=raw,if=virtio \
 -virtfs local,path=/sdd/erofs,mount_tag=host,security_model=none,id=host0 \
 -monitor none -no-reboot
```

虚拟机系统里执行（`vm-cmds-dio.txt`，`dio-write` 为静态编译的 O_DIRECT 写程序：`open(O_WRONLY|O_CREAT|O_DIRECT)` + `write(16384)`）

```
mount -t ext4 -o buffered_iomap /dev/vdb /mnt/e
# ftrace: function_graph，set_graph_function=__x64_sys_write，
#         max_graph_depth=0，buffer_size_kb=32768
/host/iomap-trace-write-path-ext4/dio-write /mnt/e/dtest
```

## 1. `write_iter` 完整执行过程

#### 1.1 入口到 iomap 写的调用栈（DIO write，实测）

```
__x64_sys_write
└─ ksys_write → vfs_write（rw_verify_area → security_file_permission → selinux_file_permission）
   └─ ext4_file_write_iter                fs/ext4/file.c     * f_op->write_iter（ki_flags=0x20000，IOCB_DIRECT）
      ├─ ext4_dio_alignment → ext4_inode_journal_mode
      ├─ ext4_generic_write_checks → generic_write_checks → generic_write_check_limits
      ├─ kiocb_modified → file_remove_privs_flags / file_update_time_flags
      ├─ __ext4_journal_start_sb（ext4_orphan_add / __ext4_journal_stop）
      └─ iomap_dio_rw                     fs/iomap/direct-io.c
         └─ __iomap_dio_rw
            ├─ kiocb_invalidate_pages
            ├─ blk_start_plug
            ├─ iomap_iter ×2              flags=0x11（IOMAP_WRITE | IOMAP_DIRECT）
            │  └─ ext4_iomap_next ×2      DEFINE_IOMAP_ITER_NEXT(ext4_iomap_next, ext4_iomap_begin)
            │     ├─ ext4_iomap_begin
            │     │  ├─ ext4_meta_trans_blocks → ext4_ext_index_trans_blocks
            │     │  ├─ __ext4_journal_start_sb / __ext4_journal_stop
            │     │  ├─ ext4_map_blocks（ext4_iomap_alloc → EXT4_GET_BLOCKS_CREATE）
            │     │  └─ ext4_set_iomap
            │     └─ iomap_iter_continue
            ├─ iomap_dio_bio_iter
            │  ├─ iomap_dio_alloc_bio.isra.0 → bio_alloc_bioset
            │  ├─ bio_iov_iter_get_pages（pin 用户页）
            │  ├─ iomap_dio_submit_bio → submit_bio → blk_mq_submit_bio（plug 排队）
            │  └─ iomap_iter_advance
            ├─ blk_finish_plug → __blk_flush_plug → blk_mq_flush_plug_list
            │  → blk_mq_dispatch_queue_requests → virtio_queue_rqs
            │     ├─ virtblk_prep_rq.isra.0 → __blk_rq_map_sg / blk_mq_start_request → blk_add_timer
            │     └─ virtblk_add_req_batch → virtblk_add_req → virtqueue_add_sgs
            │        ├─ virtqueue_kick_prepare → virtqueue_kick_prepare_split
            │        └─ virtqueue_notify → vp_notify
            ├─ blk_io_schedule → io_schedule → schedule（等待 DIO 完成）
            └─ iomap_dio_complete
               ├─ ext4_dio_write_end_io（ext4_dio_write_ops.end_io）
               └─ kiocb_invalidate_post_direct_write
```

`ext4_file_write_iter()` 对 `IOCB_DIRECT` 的写调用 `ext4_dio_write_iter()` → `iomap_dio_rw(iocb, from, ext4_iomap_next, &ext4_dio_write_ops, ...)`；`ext4_iomap_next` 只注册 `ext4_iomap_begin`（无 end 回调），I/O 完成回调为 `ext4_dio_write_end_io`。

#### 1.2 iomap 与 ext4 各自 begin / next / end 的调用栈

```
iomap_iter                                 fs/iomap/iter.c
  └─ next(iter, &iter->iomap, &iter->srcmap)
       = ext4_iomap_next（DEFINE_IOMAP_ITER_NEXT(ext4_iomap_next, ext4_iomap_begin)，无 end 回调）
         └─ iomap_iter_next              include/linux/iomap.h（__always_inline）
              ├─ begin = ext4_iomap_begin
              │    ├─ ext4_meta_trans_blocks → ext4_ext_index_trans_blocks
              │    ├─ __ext4_journal_start_sb → ext4_journal_check_start / jbd2__journal_start
              │    ├─ ext4_map_blocks（flags & IOMAP_WRITE：i_size 之后 → ext4_iomap_alloc → EXT4_GET_BLOCKS_CREATE）
              │    │    └─ ext4_ext_map_blocks → ext4_mb_new_blocks …（物理块分配）
              │    ├─ __ext4_journal_stop
              │    └─ ext4_set_iomap
              └─ iomap_iter_continue         fs/iomap/iter.c
```

DIO 的 I/O 提交不在 `iomap_iter()` 内，而在 `__iomap_dio_rw()` 的 `iomap_dio_bio_iter()` 中：`iomap_dio_alloc_bio.isra.0 → bio_alloc_bioset`、`bio_iov_iter_get_pages`、`iomap_dio_submit_bio → submit_bio → blk_mq_submit_bio`、`iomap_iter_advance`。

## 2. 案例：ext4 DIO write（ino=4098，16 KiB，O_DIRECT）

测试：`dio-write /mnt/e/dtest`（`open(O_WRONLY|O_CREAT|O_DIRECT)` + `write(16384)`，ino=4098，ki_pos=0，ki_flags=0x20000）。

#### 2.1 `struct iomap_iter` 初始值

由 `__iomap_dio_rw()` 构造：

```
inode          = ino 4098（新建 dtest）
pos            = 0            （iocb->ki_pos）
len            = 16384        （iov_iter_count）
iter_start_pos = 0            （零初始化）
status         = 0            （零初始化）
flags          = 0x11         （IOMAP_WRITE(0x1) | IOMAP_DIRECT(0x10)）
iomap          = 全 0          （offset=0,length=0,type=0,addr=0,flags=0）
srcmap         = 全 0
fbatch         = NULL
private        = NULL
```

#### 2.2 逐次迭代

**第 1 次迭代：begin 分配 + I/O 提交**

| 阶段                                        | 字段变化                                                                                                                                                                                                                                    |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ext4_file_write_iter`                      | `ino=4098 pos=0 count=16384 ki_flags=0x20000`（`IOCB_DIRECT=1<<17`）→ `ext4_dio_write_iter` → `iomap_dio_rw`                                                                                                                                |
| `iomap_iter` enter                          | `pos=0 len=16384 start=0 status=0 flags=0x11`，`iomap` 全 0                                                                                                                                                                                 |
| `iomap_iter_next` enter                     | 当前 `iomap{off=0,len=0,type=0,addr=0}`                                                                                                                                                                                                     |
| `ext4_iomap_begin`                          | `flags & IOMAP_WRITE`：`offset+length(16384) > i_size(0)` → `ext4_iomap_alloc()`（`EXT4_LBLK_TO_B(0) >= i_size` → `EXT4_GET_BLOCKS_CREATE`）→ `ext4_map_blocks(handle, inode, &map, EXT4_GET_BLOCKS_CREATE)` → `ext4_set_iomap()`           |
| after begin                                 | `ret=0`，`new iomap{off=0,len=16384,type=2(IOMAP_MAPPED),addr=0x1880400,flags=0x3(IOMAP_F_NEW\|IOMAP_F_DIRTY)}`，`validity_cookie=0x1`                                                                                                      |
| `iomap_iter` after next / `iomap_iter_done` | `ret=1`；`iter_start_pos=0`                                                                                                                                                                                                                 |
| `iomap_iter` exit                           | `ret=1 pos=0 len=16384 start=0                                                                                                                                                                                                              |
| `iomap_dio_bio_iter`                        | `iomap_dio_alloc_bio.isra.0 → bio_alloc_bioset`；`bio_iov_iter_get_pages`（pin 用户页）；`iomap_dio_submit_bio → submit_bio → blk_mq_submit_bio`（`blk_add_rq_to_plug`）；`iomap_iter_advance`：`count=16384`，`pos 0→16384`，`len 16384→0` |
| `blk_finish_plug`                           | `__blk_flush_plug → blk_mq_flush_plug_list → blk_mq_dispatch_queue_requests → virtio_queue_rqs → virtblk_prep_rq.isra.0 / virtblk_add_req_batch → virtqueue_notify → vp_notify`                                                             |
| `blk_io_schedule`                           | `io_schedule → schedule`（等待 DIO 完成）                                                                                                                                                                                                   |
| `iomap_dio_complete`                        | `ext4_dio_write_end_io`（`ext4_dio_write_ops.end_io`）；`kiocb_invalidate_post_direct_write`                                                                                                                                                |

**第 2 次迭代：退出（ret=0）**

| 阶段                           | 字段变化                                                                                                  |
| ------------------------------ | --------------------------------------------------------------------------------------------------------- |
| `iomap_iter` enter             | `pos=16384 len=0 flags=0x11`；`iomap{off=0,len=16384,type=2,addr=0x1880400,flags=0x3}`（保留第 1 段映射） |
| `iomap_iter_next` enter        | `cur iomap{off=0,len=16384,type=2,addr=0x1880400}`                                                        |
| `iomap_iter_continue`          | `stale=0 advanced=16384 status=0 iter.len=0 → ret=0`                                                      |
| `iomap_iter` after next / exit | `ret=0`；`iomap{off=0,len=16384,type=2,addr=0x1880400}`                                                   |

#### 2.3 迭代字段变化总表

| 字段                               | 初始值                            | 第 1 次 begin 后          | 退出值    | 更新位置               |
| ---------------------------------- | --------------------------------- | ------------------------- | --------- | ---------------------- |
| `iomap_iter.pos`                   | 0                                 | 0 → 16384（advance）      | 16384     | `iomap_iter_advance()` |
| `iomap_iter.len`                   | 16384                             | 16384 → 0                 | 0         | 同上                   |
| `iomap_iter.iter_start_pos`        | 0                                 | 0                         | 0         | `iomap_iter_done()`    |
| `iomap_iter.flags`                 | 0x11（IOMAP_WRITE\|IOMAP_DIRECT） | 0x11                      | 0x11      | 构造时指定             |
| `iomap_iter.iomap.offset`          | 0                                 | 0                         | 0         | `ext4_set_iomap()`     |
| `iomap_iter.iomap.length`          | 0                                 | 16384                     | 16384     | 同上                   |
| `iomap_iter.iomap.type`            | 0                                 | 2（IOMAP_MAPPED）         | 2         | 同上                   |
| `iomap_iter.iomap.addr`            | 0                                 | 0x1880400（`m_pblk<<12`） | 0x1880400 | 同上                   |
| `iomap_iter.iomap.flags`           | 0x0                               | 0x3（NEW\|DIRTY）         | 0x3       | 同上                   |
| `iomap_iter.iomap.validity_cookie` | 0x0                               | 0x1（map.m_seq）          | 0x1       | 同上                   |
| `iomap_iter.status`                | 0                                 | 0                         | 0         | 未置位                 |
| `iomap_iter.srcmap`                | 全 0                              | 全 0                      | 全 0      | 未写入                 |

#### 2.4 地址映射汇总

| 阶段        | 文件逻辑区间 | 类型         | 磁盘物理区间                                 | 长度  | 处理方式                                                                             |
| ----------- | ------------ | ------------ | -------------------------------------------- | ----- | ------------------------------------------------------------------------------------ |
| 第 1 次迭代 | `[0,16384)`  | IOMAP_MAPPED | `[0x1880400, 0x1884400)`（`m_pblk=0x18804`） | 16384 | `ext4_iomap_alloc` 直接分配物理块（`EXT4_GET_BLOCKS_CREATE`），DIO 经 bio 直接写磁盘 |

DIO 不走页缓存与 delalloc：`ext4_iomap_begin()` 在 `flags & IOMAP_WRITE` 时通过 `ext4_iomap_alloc()` 分配物理块（新文件/扩展写用 `EXT4_GET_BLOCKS_CREATE` → `IOMAP_MAPPED`；写已有文件内范围用 `EXT4_GET_BLOCKS_CREATE_UNWRIT_EXT` → `IOMAP_UNWRITTEN`，由 `ext4_dio_write_end_io` 在 I/O 完成后转换），`iomap_dio_bio_iter()` 构造 bio 直接提交，不经过页缓存。

## 3. 按时间顺序的完整事件

```
1. __x64_sys_write → ksys_write → vfs_write → rw_verify_area（权限检查）
2. ext4_file_write_iter：ki_flags=0x20000（IOCB_DIRECT）→ ext4_dio_write_iter
   ├─ ext4_dio_alignment → ext4_inode_journal_mode
   ├─ ext4_generic_write_checks → generic_write_checks → kiocb_modified
   ├─ __ext4_journal_start_sb → ext4_orphan_add → __ext4_journal_stop
   └─ iomap_dio_rw → __iomap_dio_rw：iter{pos=0, len=16384, flags=0x11}
3. __iomap_dio_rw：
   ├─ kiocb_invalidate_pages
   ├─ blk_start_plug
   ├─ 第 1 次 iomap_iter：enter（iomap 全 0）→ next → ext4_iomap_next → ext4_iomap_begin
   │    ├─ ext4_meta_trans_blocks → ext4_ext_index_trans_blocks
   │    ├─ __ext4_journal_start_sb → jbd2__journal_start
   │    ├─ ext4_iomap_alloc → ext4_map_blocks（EXT4_GET_BLOCKS_CREATE）→ ext4_ext_map_blocks → ext4_mb_new_blocks
   │    ├─ __ext4_journal_stop
   │    └─ ext4_set_iomap：iomap{off=0, len=16384, type=2(IOMAP_MAPPED), flags=0x3, addr=0x1880400, cookie=0x1}
   │  → after next ret=1 → iomap_iter_done（iter_start_pos=0）→ exit ret=1
   ├─ iomap_dio_bio_iter：iomap_dio_alloc_bio → bio_alloc_bioset；bio_iov_iter_get_pages；
   │    iomap_dio_submit_bio → submit_bio → blk_mq_submit_bio（blk_add_rq_to_plug）；iomap_iter_advance(16384)
   ├─ blk_finish_plug → __blk_flush_plug → blk_mq_flush_plug_list → blk_mq_dispatch_queue_requests
   │    → virtio_queue_rqs → virtblk_prep_rq / virtblk_add_req_batch → virtqueue_notify → vp_notify
   ├─ blk_io_schedule → io_schedule → schedule（等待 DIO 完成）
   └─ iomap_dio_complete → ext4_dio_write_end_io → kiocb_invalidate_post_direct_write
4. 第 2 次 iomap_iter：enter（pos=16384 len=0）→ next → iomap_iter_continue（stale=0 advanced=16384 iter.len=0 → ret=0）
   → after next ret=0 → exit ret=0（iomap 保留：off=0 len=16384 type=2 flags=0x3）
5. 返回 16384
```

## 4. 核心调用栈与关键时机

#### 4.1 入口与路径选择

```
__x64_sys_write → ksys_write → vfs_write
  → rw_verify_area（VFS 权限检查）
  → ext4_file_write_iter                 f_op->write_iter
      ├─ ext4_dio_alignment
      ├─ ext4_generic_write_checks → generic_write_checks
      ├─ kiocb_modified → file_remove_privs_flags / file_update_time_flags
      ├─ __ext4_journal_start_sb / ext4_orphan_add / __ext4_journal_stop
      └─ iomap_dio_rw                     fs/iomap/direct-io.c
```

`ext4_file_write_iter()` 见 `iocb->ki_flags & IOCB_DIRECT`（0x20000）走 `ext4_dio_write_iter()`，`ext4_dio_write_iter()` 调 `iomap_dio_rw(iocb, from, ext4_iomap_next, &ext4_dio_write_ops, ...)`；`__iomap_dio_rw()` 构造 `iter{pos=0, len=16384, flags=0x11(IOMAP_WRITE|IOMAP_DIRECT)}`。

#### 4.2 第 1 次迭代：begin（ext4_iomap_begin 直接分配）

```
iomap_iter #1 → iomap_iter_next → ext4_iomap_next #1 → ext4_iomap_begin
  ├─ ext4_meta_trans_blocks → ext4_ext_index_trans_blocks
  ├─ __ext4_journal_start_sb → ext4_journal_check_start / jbd2__journal_start
  ├─ ext4_map_blocks（flags & IOMAP_WRITE）
  │    └─ ext4_iomap_alloc（i_size 之后 → EXT4_GET_BLOCKS_CREATE）
  │         └─ ext4_ext_map_blocks → ext4_mb_new_blocks（物理块分配）
  ├─ __ext4_journal_stop
  └─ ext4_set_iomap                     → iomap{off=0,len=16384,type=2(IOMAP_MAPPED),
                                             flags=0x3(NEW|DIRTY),addr=0x1880400,cookie=1}
```

`ext4_iomap_begin()` 在 `flags & IOMAP_WRITE` 时：若 `offset+length <= i_size` 先 `ext4_map_blocks(NULL, inode, &map, 0)` 查已有映射，若 `MAPPED`/`UNWRITTEN` 覆盖则直接返回；否则 `ext4_iomap_alloc()`：`EXT4_LBLK_TO_B(m_lblk) >= i_size` 取 `EXT4_GET_BLOCKS_CREATE`（新文件/扩展写，直接创建已初始化块 → `map.m_flags = EXT4_MAP_NEW|EXT4_MAP_MAPPED`），否则取 `EXT4_GET_BLOCKS_CREATE_UNWRIT_EXT`（写已有文件内范围，unwritten extent → `IOMAP_UNWRITTEN`，由 `ext4_dio_write_end_io` 转换）。本例新文件 `i_size=0` → `CREATE` → `type=IOMAP_MAPPED`、`addr=0x1880400`。

#### 4.3 iomap_dio_bio_iter 与 bio 提交

```
iomap_dio_bio_iter
  ├─ iomap_dio_zero（本用例未触发）
  ├─ iomap_dio_alloc_bio.isra.0 → bio_alloc_bioset
  ├─ bio_iov_iter_get_pages（pin 用户页）
  ├─ iomap_dio_submit_bio → submit_bio → submit_bio_noacct → __submit_bio
  │    → blk_mq_submit_bio → blk_add_rq_to_plug（plug 排队）
  └─ iomap_iter_advance                 count=16384：pos 0→16384，len 16384→0
```

`__iomap_dio_rw()` 先 `blk_start_plug`，`iomap_iter()` 返回 >0 后调 `iomap_dio_bio_iter()`：分配 bio、pin 用户页、`submit_bio()` 进入 plug 队列（`blk_add_rq_to_plug`），然后 `iomap_iter_advance(16384)` 一次推进整个 16 KiB（DIO 以请求长度为单位，不像 buffered 写按 4 KiB folio 循环）。

#### 4.4 plug 下发与等待（blk_io_schedule）

```
blk_finish_plug → __blk_flush_plug → blk_mq_flush_plug_list
  → blk_mq_dispatch_queue_requests → virtio_queue_rqs
      ├─ virtblk_prep_rq.isra.0 → __blk_rq_map_sg / blk_mq_start_request → blk_add_timer
      └─ virtblk_add_req_batch → virtblk_add_req → virtqueue_add_sgs
          → virtqueue_kick_prepare → virtqueue_notify → vp_notify
blk_io_schedule → io_schedule → schedule（等待 I/O 完成）
```

`__iomap_dio_rw()` 末尾 `blk_finish_plug` 把 plug 中的 bio 下发给 virtio；随后 `blk_io_schedule()` 等待 DIO 完成（`io_schedule` 置 `in_iowait=1` 并让出 CPU），完成后返回。

#### 4.5 iomap_dio_complete 与 ext4_dio_write_end_io

```
iomap_dio_complete
  ├─ ext4_dio_write_end_io（ext4_dio_write_ops.end_io）
  │    ├─ __ext4_journal_start_sb → jbd2__journal_start
  │    ├─ __ext4_mark_inode_dirty → ext4_reserve_inode_write / ext4_mark_iloc_dirty
  │    ├─ ext4_orphan_del
  │    └─ __ext4_journal_stop
  └─ kiocb_invalidate_post_direct_write → wake_up_var
```

DIO 完成后 `iomap_dio_complete()` 调 `ext4_dio_write_ops.end_io = ext4_dio_write_end_io`：更新 inode（`__ext4_mark_inode_dirty`）、清理 orphan（`ext4_orphan_del`），并对扩展写更新 `i_size`；随后 `kiocb_invalidate_post_direct_write()` 清理页缓存。

#### 4.6 第 2 次迭代与退出

```
iomap_iter #2（pos=16384, len=0）→ iomap_iter_next
  └─ ext4_iomap_next #2
       └─ iomap_iter_continue            stale=0, advanced=16384, iter.len=0 → ret=0
```

`ext4_iomap_next` 无 end 回调，`iomap_iter_next` 中 `iomap_iter_continue` 返回 0 → `iomap_iter` 退出；`iomap` 保留第 1 段映射（`off=0 len=16384 type=2 addr=0x1880400 flags=0x3`）。

#### 4.7 全流程时间线

```
syscall → vfs_write → ext4_file_write_iter → ext4_dio_write_iter → iomap_dio_rw → __iomap_dio_rw
  → blk_start_plug → iomap_iter #1（ext4_iomap_begin → ext4_iomap_alloc → ext4_map_blocks → ext4_set_iomap）
  → iomap_dio_bio_iter（bio_alloc_bioset → bio_iov_iter_get_pages → submit_bio → plug）
  → iomap_iter_advance(16384)
  → blk_finish_plug（virtio 下发）→ blk_io_schedule（等待完成）
  → iomap_dio_complete → ext4_dio_write_end_io
  → iomap_iter #2 → iomap_iter_continue ret=0 → 返回 16384
```

#### 4.8 全栈（折叠）

```
__x64_sys_write
└─ ksys_write
   ├─ fdget_pos
   └─ vfs_write
      ├─ rw_verify_area
      │  └─ security_file_permission
      │     └─ selinux_file_permission
      │        └─ avc_policy_seqno
      └─ ext4_file_write_iter   * f_op->write_iter
         ├─ ext4_dio_alignment
         │  └─ ext4_inode_journal_mode
         ├─ ext4_generic_write_checks
         │  └─ generic_write_checks
         │     └─ generic_write_check_limits
         ├─ kiocb_modified
         │  ├─ file_remove_privs_flags
         │  │  ├─ setattr_should_drop_suidgid
         │  │  └─ security_inode_need_killpriv
         │  │     └─ cap_inode_need_killpriv
         │  │        └─ __vfs_getxattr
         │  │           ├─ xattr_resolve_name
         │  │           └─ ext4_xattr_security_get
         │  │              └─ ext4_xattr_get
         │  │                 └─ ext4_xattr_ibody_get
         │  └─ file_update_time_flags
         │     └─ current_time
         │        └─ ktime_get_coarse_real_ts64_mg
         ├─ __ext4_journal_start_sb
         ├─ ext4_orphan_add
         ├─ __ext4_journal_stop
         └─ iomap_dio_rw   → __iomap_dio_rw
            ├─ __iomap_dio_rw
            │  ├─ __kmalloc_cache_noprof
            │  ├─ kiocb_invalidate_pages
            │  ├─ blk_start_plug
            │  ├─ iomap_iter ×2
            │  │  └─ ext4_iomap_next ×2
            │  │     ├─ ext4_iomap_begin
            │  │     │  ├─ ext4_meta_trans_blocks
            │  │     │  │  └─ ext4_ext_index_trans_blocks
            │  │     │  ├─ __ext4_journal_start_sb
            │  │     │  ├─ ext4_map_blocks
            │  │     │  ├─ __ext4_journal_stop
            │  │     │  └─ ext4_set_iomap
            │  │     │     └─ jbd2_transaction_committed
            │  │     └─ iomap_iter_continue
            │  ├─ iomap_dio_bio_iter
            │  │  ├─ iomap_dio_zero
            │  │  ├─ iomap_dio_alloc_bio.isra.0
            │  │  │  └─ bio_alloc_bioset
            │  │  ├─ bio_iov_iter_get_pages
            │  │  ├─ iomap_dio_submit_bio
            │  │  │  └─ submit_bio
            │  │  └─ iomap_iter_advance
            │  ├─ blk_finish_plug
            │  │  └─ __blk_flush_plug
            │  │     └─ blk_mq_flush_plug_list
            │  │        └─ blk_mq_dispatch_queue_requests
            │  │           └─ virtio_queue_rqs
            │  │              ├─ virtblk_prep_rq.isra.0
            │  │              │  ├─ __blk_rq_map_sg
            │  │              │  │  └─ blk_map_iter_next ×2
            │  │              │  └─ blk_mq_start_request
            │  │              │     └─ blk_add_timer
            │  │              └─ virtblk_add_req_batch
            │  │                 ├─ virtblk_add_req
            │  │                 │  └─ virtqueue_add_sgs
            │  │                 │     └─ vring_map_one_sg.part.0 ×3
            │  │                 ├─ virtqueue_kick_prepare
            │  │                 │  └─ virtqueue_kick_prepare_split
            │  │                 └─ virtqueue_notify
            │  │                    └─ vp_notify
            │  └─ blk_io_schedule
            │     └─ io_schedule
            │        └─ schedule
            └─ iomap_dio_complete
               ├─ ext4_dio_write_end_io
               ├─ kiocb_invalidate_post_direct_write
               └─ wake_up_var
```

## 5. 结论

1. **DIO 写走 `ext4_dio_write_iter → iomap_dio_rw → __iomap_dio_rw`**：`ext4_file_write_iter()` 见 `IOCB_DIRECT`（0x20000）进入 DIO 分支；`iter.flags=0x11`（`IOMAP_WRITE | IOMAP_DIRECT`）；`next` 为 `ext4_iomap_next`（只有 `ext4_iomap_begin`，无 end 回调）。
2. **begin 直接分配物理块**：`ext4_iomap_begin()` 在 `flags & IOMAP_WRITE` 时走 `ext4_iomap_alloc()`；新文件（`EXT4_LBLK_TO_B(m_lblk) >= i_size`）用 `EXT4_GET_BLOCKS_CREATE`，产出 `type=IOMAP_MAPPED`、`addr=0x1880400`；写已有文件内范围用 `EXT4_GET_BLOCKS_CREATE_UNWRIT_EXT`，产出 `type=IOMAP_UNWRITTEN`，由 `ext4_dio_write_end_io` 在 I/O 完成后转换。
3. **一次 `iomap_iter_advance` 推进 16384**：DIO 以整个请求为单位（不像 buffered 写按 4 KiB folio 循环）；16 KiB 请求只触发 2 次 `iomap_iter`（第 1 次 begin + I/O，第 2 次 `iomap_iter_continue` ret=0 退出）。
4. **I/O 路径**：`iomap_dio_bio_iter`（`iomap_dio_alloc_bio` + `bio_iov_iter_get_pages` + `submit_bio` 进 plug）→ `blk_finish_plug` 下发 virtio → `blk_io_schedule` 等待 → `iomap_dio_complete → ext4_dio_write_end_io` 收尾。
5. **字段演变**：`iomap.type` 0 → 2（IOMAP_MAPPED）；`iomap.offset/length` 0/0 → 0/16384；`iomap.flags` 0 → 0x3（NEW|DIRTY）；`iomap.addr` → 0x1880400（`m_pblk<<12`）；`validity_cookie` → `map.m_seq=1`。

## 6. struct iomap 全字段演变

#### 6.1 DIO 写（ino=4098）

| 阶段                       | `iter.flags`                      | `iomap.type`      | `iomap.offset`/`length` | `iomap.flags`     | `iomap.addr`              | `iomap.bdev` | `iomap.validity_cookie` |
| -------------------------- | --------------------------------- | ----------------- | ----------------------- | ----------------- | ------------------------- | ------------ | ----------------------- |
| `__iomap_dio_rw` 初始      | 0x11（IOMAP_WRITE\|IOMAP_DIRECT） | 0                 | 0 / 0                   | 0x0               | 0x0                       | 0            | 0x0                     |
| `ext4_iomap_begin` 后      | 0x11                              | 2（IOMAP_MAPPED） | 0 / 16384               | 0x3（NEW\|DIRTY） | 0x1880400（`m_pblk<<12`） | `sb->s_bdev` | 0x1（map.m_seq）        |
| `iomap_iter` exit（ret=0） | 0x11                              | 2                 | 0 / 16384               | 0x3               | 0x1880400                 | `sb->s_bdev` | 0x1                     |

#### 6.2 从字段看出的要点

1. **`iomap.flags`**：`ext4_set_iomap()` 置 `IOMAP_F_DIRTY`（`ext4_inode_datasync_dirty(inode) || offset+length > i_size`，本例新文件 `16384 > 0`）与 `IOMAP_F_NEW`（`EXT4_MAP_NEW`），结果 0x3；DIO 路径不经过 `iomap_write_iter()`，不会出现 `IOMAP_F_SIZE_CHANGED`。
2. **`type`/`addr`**：`EXT4_MAP_MAPPED` → `IOMAP_MAPPED` + `pblk<<blkbits`；`EXT4_MAP_UNWRITTEN` → `IOMAP_UNWRITTEN` + `pblk<<blkbits`（写已有文件内范围时，I/O 完成后由 `ext4_dio_write_end_io` 转换为 written）。
3. **`validity_cookie = map.m_seq`**：DIO 写没有 `iomap_write_begin` 的 `iomap_valid` 校验步骤，该字段仍由 `ext4_set_iomap()` 填入。
4. **退出时 `iomap` 不清零**：`iomap_iter_continue()` 返回 0 时不清 `iomap`，退出后保留第 1 段映射（`off=0 len=16384 type=2 addr=0x1880400 flags=0x3`）。
