---
layout:     post
title:      IOMAP 写路径跟踪（ext4 buffered write）
subtitle:
date:       2026-12-21
author:     icecube
header-img: img/bluelinux.jpg
catalog: true
tags:
  - fs
---

# iomap 写路径跟踪报告（ext4 buffered write）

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

虚拟机系统里执行（`vm-cmds-write.txt`）

```
mkdir -p /mnt/e
mount -t ext4 -o buffered_iomap /dev/vdb /mnt/e
# ftrace: function_graph，set_graph_function=__x64_sys_write，
#         max_graph_depth=0，buffer_size_kb=32768
dd if=/dev/zero of=/mnt/e/testfile bs=16384 count=1
```

## 1. `write_iter` 完整执行过程

#### 1.1 入口与路径选择（buffered vs DIO）

**主选择点**：`ext4_file_write_iter()`（`fs/ext4/file.c`）：

```c
if (iocb->ki_flags & IOCB_DIRECT)
        return ext4_dio_write_iter(iocb, from);      /* → iomap_dio_rw，DIO 写 */
else
        return ext4_buffered_write_iter(iocb, from); /* → iomap buffered 写 / generic_perform_write */
```

**`IOCB_DIRECT` 的来源**：

1. 应用 `open(2)` 带 `O_DIRECT` → 记入 `file->f_flags`；
2. `do_dentry_open()`：`f->f_iocb_flags = iocb_flags(f)`（`fs/open.c:1017`），`iocb_flags()`（`include/linux/fs.h:3447-3459`）把 `O_DIRECT` 映射为 `IOCB_DIRECT`（`1<<17 = 0x20000`）；
3. VFS 写时 `init_sync_kiocb()`（`include/linux/fs.h:2194-2201`）把 `.ki_flags = filp->f_iocb_flags` 带进 `ext4_file_write_iter()`。

**实测**：buffered 写（dd，无 `O_DIRECT`）打印 `ki_flags=0x0` → `ext4_buffered_write_iter`；DIO 写（dio-write，`open(O_DIRECT)`）打印 `ki_flags=0x20000` → `ext4_dio_write_iter`。

**完整决策树（含次级选择）**：

```
ext4_file_write_iter()
├─ [CONFIG_FS_DAX] IS_DAX(inode) → ext4_dax_write_iter()        （第三分支，本次未触发）
├─ ki_flags & IOCB_DIRECT → ext4_dio_write_iter() → iomap_dio_rw()   （DIO iomap 写）
│    ├─ !ext4_should_use_dio()（dio_align==0 或未对齐）→ 回退 ext4_buffered_write_iter()
│    └─ iomap_dio_rw() 返回 -ENOTBLK → 回退 ext4_buffered_write_iter()
└─ 否则 → ext4_buffered_write_iter()
     ├─ ext4_inode_buffered_iomap(inode)（挂载 buffered_iomap → EXT4_STATE_BUFFERED_IOMAP）
     │   → ext4_iomap_buffered_write() → iomap_file_buffered_write()   （buffered iomap 写）
     │        ├─ test_opt(DELALLOC) && !ext4_nonda_switch() → next = ext4_iomap_buffered_da_write_next（delalloc）
     │        └─ 否则 → next = ext4_iomap_buffered_write_next（EXT4_GET_BLOCKS_CREATE_UNWRIT_EXT）
     └─ 否则 → generic_perform_write()                          （传统 buffer_head 写，非 iomap）
```

- buffered 内部是否走 iomap 由 `ext4_buffered_write_iter()` 的 `ext4_inode_buffered_iomap(inode)` 决定（挂载 `-o buffered_iomap` 使 inode 置 `EXT4_STATE_BUFFERED_IOMAP`，由 `ext4_enable_buffered_iomap()` 设置）；
- DIO 内部对齐不满足或 `iomap_dio_rw()` 返回 `-ENOTBLK` 时会回退到 `ext4_buffered_write_iter()`，仍走上面的 buffered 判定；
- DIO 写路径详细文档见 `iomap-trace-writing-path-ext4-dio.md`。

**delalloc 的选择**（buffered iomap 写内部的第二层选择）：

- 挂载时：`ext4_fill_super()`（`fs/ext4/super.c`）默认 `set_opt(sb, DELALLOC)`（非 ext3/ext2 且 `def_mount_opts` 无 `EXT4_DEFM_NODELALLOC`）；`-o nodelalloc` 关闭，`-o delalloc` 显式打开（置 `EXT4_MOUNT2_EXPLICIT_DELALLOC`）。
- 每次写时：`ext4_iomap_buffered_write()`（`fs/ext4/file.c`）：

  ```c
  if (test_opt(inode->i_sb, DELALLOC) && !ext4_nonda_switch(inode->i_sb))
          next = ext4_iomap_buffered_da_write_next;
  else
          next = ext4_iomap_buffered_write_next;
  ```

  - `ext4_nonda_switch(sb)`（`fs/ext4/inode.c`）读 `s_freeclusters_counter` / `s_dirtyclusters_counter`：`2*free < 3*dirty` 或 `free < dirty + EXT4_FREECLUSTERS_WATERMARK` 时返回 1（空间紧张临时切 non-delalloc，并触发 `try_to_writeback_inodes_sb()`）；
  - 条件成立 → `ext4_iomap_buffered_da_write_next`（begin `ext4_iomap_buffered_da_write_begin` → `ext4_iomap_buffered_do_write_begin(delalloc=true)`，`map_flags = EXT4_GET_BLOCKS_DELALLOC_RESERVE` → `ext4_da_map_blocks`，产出 `IOMAP_DELALLOC` + `IOMAP_NULL_ADDR`）；
  - 否则 → `ext4_iomap_buffered_write_next`（begin `ext4_iomap_buffered_write_begin` → `delalloc=false`，`map_flags = EXT4_GET_BLOCKS_CREATE_UNWRIT_EXT` → `ext4_map_blocks`，立即分配 unwritten extents，产出 `IOMAP_UNWRITTEN` + 物理地址）。
- 实测（`events-write.txt`）：`ext4_iomap_buffered_write: delalloc=1 nonda=0 next=da` → `ext4_iomap_buffered_do_write_begin: delalloc=1 → map{lblk=0, len=16, pblk=0, flags=0x120(EXT4_MAP_DELAYED|EXT4_MAP_NEW)}` → `ext4_set_iomap: type=1(IOMAP_DELALLOC) addr=IOMAP_NULL_ADDR`。
- 非 iomap 的 buffered 路径（`generic_perform_write → ext4_da_write_begin`）也有同样判断；DIO 写不涉及 delalloc 选择（`ext4_iomap_alloc()` 直接分配物理块）。


#### 1.2 入口到 iomap 写的调用栈（buffered write，实测）

```
__x64_sys_write
└─ ksys_write
   ├─ fdget_pos
   └─ vfs_write
      ├─ rw_verify_area
      │  └─ security_file_permission
      │     └─ selinux_file_permission
      │        └─ avc_policy_seqno
      └─ ext4_file_write_iter                fs/ext4/file.c     * f_op->write_iter
         └─ ext4_buffered_write_iter
            ├─ inode_dio_wait
            ├─ ext4_generic_write_checks
            │  └─ generic_write_checks
            │     └─ generic_write_check_limits
            ├─ kiocb_modified
            │  ├─ file_remove_privs_flags
            │  │  ├─ setattr_should_drop_suidgid
            │  │  └─ security_inode_need_killpriv → cap_inode_need_killpriv
            │  │     └─ __vfs_getxattr → xattr_resolve_name / ext4_xattr_security_get
            │  │        └─ ext4_xattr_get → ext4_xattr_ibody_get
            │  └─ file_update_time_flags → current_time → ktime_get_coarse_real_ts64_mg
            ├─ ext4_nonda_switch ×2
            └─ iomap_file_buffered_write       fs/iomap/buffered-io.c
```

`ext4_file_write_iter()` 对非 `IOCB_DIRECT` 的写调用 `ext4_buffered_write_iter()`；后者在 `ext4_inode_buffered_iomap(inode)`（`EXT4_STATE_BUFFERED_IOMAP`，挂载选项 `buffered_iomap` 由 `ext4_enable_buffered_iomap()` 设置）为真时调用 `ext4_iomap_buffered_write()`，其中按 `test_opt(DELALLOC) && !ext4_nonda_switch()` 选 `next = ext4_iomap_buffered_da_write_next`，再调用 `iomap_file_buffered_write(iocb, from, next, &ext4_iomap_write_ops, NULL)`。

#### 1.3 iomap 与 ext4 各自 begin / next / end 的调用栈

`iomap_file_buffered_write()` 构造 `iter{pos, len, flags=IOMAP_WRITE}` 后循环 `iomap_iter()`：

```
iomap_iter                                 fs/iomap/iter.c
  └─ next(iter, &iter->iomap, &iter->srcmap)
       = ext4_iomap_buffered_da_write_next
         （DEFINE_IOMAP_ITER_NEXT_END(ext4_iomap_buffered_da_write_next,
             ext4_iomap_buffered_da_write_begin, ext4_iomap_buffered_da_write_end)）
         └─ iomap_iter_next              include/linux/iomap.h（__always_inline）
              ├─ begin = ext4_iomap_buffered_da_write_begin
              │    └─ ext4_iomap_buffered_do_write_begin.constprop.0
              │         ├─ ext4_iomap_map_blocks
              │         │    └─ ext4_da_map_blocks
              │         │         ├─ ext4_es_lookup_extent ×2
              │         │         ├─ ext4_map_query_blocks → ext4_ext_map_blocks
              │         │         ├─ ext4_da_reserve_space
              │         │         └─ ext4_es_insert_delayed_extent
              │         └─ ext4_set_iomap
              ├─ end = ext4_iomap_buffered_da_write_end（第 2 次迭代调用，编译器内联）
              └─ iomap_iter_continue         fs/iomap/iter.c
```

每轮 `iomap_iter()` 返回 >0 后进入 `iomap_write_iter()`（static，内联在 `iomap_file_buffered_write` 中），按 folio 循环：

```
iomap_write_iter
  ├─ balance_dirty_pages_ratelimited_flags ×4
  ├─ fault_in_readable ×4
  ├─ iomap_write_begin ×4
  │  ├─ iomap_get_folio → __filemap_get_folio_mpol
  │  │    ├─ filemap_alloc_folio_noprof（未命中时分配）
  │  │    └─ filemap_add_folio → __filemap_add_folio
  │  ├─ ext4_iomap_valid（write_ops->iomap_valid，校验 validity_cookie）
  │  └─ __iomap_write_begin
  ├─ copy_folio_from_iter_atomic（拷贝用户数据）
  ├─ iomap_write_end ×4
  │  ├─ iomap_set_range_uptodate
  │  └─ filemap_dirty_folio → filemap_dirty_folio.part.0
  │       ├─ __folio_mark_dirty
  │       └─ __mark_inode_dirty → inode_io_list_move_locked / wb_wakeup_delayed
  ├─ __iomap_put_folio ×4
  │  └─ folio_unlock
  └─ iomap_iter_advance ×4
```

## 2. 案例：ext4 iomap buffered write（ino=4097，16 KiB，delalloc）

测试：新建文件 `/mnt/e/testfile`，`dd if=/dev/zero of=/mnt/e/testfile bs=16384 count=1`（一次 `write(16384)`，ino=4097，ki_pos=0，ki_flags=0x0）。

#### 2.1 `struct iomap_iter` 初始值

由 `iomap_file_buffered_write()` 构造：

```
inode          = ino 4097（新建 testfile）
pos            = 0            （iocb->ki_pos）
len            = 16384        （iov_iter_count）
iter_start_pos = 0            （零初始化）
status         = 0            （零初始化）
flags          = 0x1          （IOMAP_WRITE）
iomap          = 全 0          （offset=0,length=0,type=0,addr=0,flags=0）
srcmap         = 全 0
fbatch         = NULL
private        = NULL
```

#### 2.2 逐次迭代

**第 1 次迭代：begin + 写 4 个 folio（delalloc）**

| 阶段                                        | 字段变化                                                                                                                                                                                                                   |
| ------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `iomap_iter` enter                          | `pos=0 len=16384 start=0 status=0 flags=0x1`，`iomap` 全 0                                                                                                                                                                 |
| `iomap_iter_next` enter                     | 当前 `iomap{off=0,len=0,type=0,addr=0}`                                                                                                                                                                                    |
| `ext4_iomap_buffered_do_write_begin`        | 入参 `offset=0 length=16384 flags=0x1 delalloc=1`；`ext4_iomap_map_blocks(..., EXT4_GET_BLOCKS_DELALLOC_RESERVE)` → `map{lblk=0, len=16, pblk=0, flags=0x120}`（`EXT4_MAP_DELAYED(0x100) \| EXT4_MAP_NEW(0x20)`）          |
| `ext4_set_iomap`                            | `iomap{offset=0, length=16384, type=1(IOMAP_DELALLOC), flags=0x3(IOMAP_F_NEW\|IOMAP_F_DIRTY), addr=0xffffffffffffffff(IOMAP_NULL_ADDR), validity_cookie=0x1}`；`bdev=sb->s_bdev`                                           |
| `iomap_iter_next` after begin               | `ret=0`，`new iomap{off=0,len=16384,type=1,addr=0xffffffffffffffff,flags=0x3}`                                                                                                                                             |
| `iomap_iter` after next / `iomap_iter_done` | `ret=1`；`iter_start_pos=0`                                                                                                                                                                                                |
| `iomap_write_iter`（folio0）                | `iter{pos=0,len=16384}`，`iomap{off=0,len=16384,type=1,flags=0x3}`，`bytes=16384`                                                                                                                                          |
| `iomap_write_begin`（folio0）               | `folio{pos=0, size=4096, uptodate=0, dirty=0, locked=1}`，`off=0`（`iomap_get_folio → __filemap_get_folio_mpol` 未命中：`filemap_alloc_folio_noprof` + `filemap_add_folio`；`ext4_iomap_valid` 用 `validity_cookie` 校验） |
| `iomap_write_end`（folio0）                 | `pos=0 len=4096 copied=4096`，`folio{uptodate=1, dirty=1}`（`iomap_set_range_uptodate`、`iomap_set_range_dirty`、`filemap_dirty_folio → __folio_mark_dirty → __mark_inode_dirty`）                                         |
| `__iomap_put_folio`（folio0）               | `folio{uptodate=1, dirty=1}` → `folio_unlock` + `folio_put`                                                                                                                                                                |
| `iomap_iter_advance`                        | `count=4096`：`pos 0→4096`，`len 16384→12288`                                                                                                                                                                              |
| `iomap_write_iter`（folio1）                | `iter{pos=4096,len=12288}`，`iomap{off=0,len=16384,type=1,flags=0x4003}`（`flags` 新增 `0x4000=IOMAP_F_SIZE_CHANGED`，`i_size` 由 0 更新为 4096 后置位），`bytes=12288`                                                    |
| folio1                                      | `write_begin`：`folio{pos=4096,size=4096,uptodate=0,dirty=0,locked=1}` → `write_end`：`uptodate=1,dirty=1` → `put_folio` → `advance`：`pos 4096→8192`，`len 12288→8192`                                                    |
| folio2                                      | 同上：`pos=8192` → `advance`：`pos 8192→12288`，`len 8192→4096`                                                                                                                                                            |
| folio3                                      | 同上：`pos=12288` → `advance`：`pos 12288→16384`，`len 4096→0`                                                                                                                                                             |

**第 2 次迭代：end + continue + 退出（ret=0）**

| 阶段                                                 | 字段变化                                                                                                             |
| ---------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `iomap_iter` enter                                   | `pos=16384 len=0 flags=0x1`；`iomap{off=0,len=16384,type=1,addr=0xffffffffffffffff,flags=0x4003}`（保留第 1 段映射） |
| `iomap_iter_next` enter                              | `cur iomap{off=0,len=16384,type=1,addr=0xffffffffffffffff}`                                                          |
| `ext4_iomap_buffered_da_write_end`（end 回调，内联） | `offset=0 length=16384 written=16384 flags=0x1`；`written == length` → 无需 `iomap_write_delalloc_release` 回滚      |
| `iomap_iter_continue`                                | `stale=0 advanced=16384 status=0 iter.len=0 → ret=0`                                                                 |
| `iomap_iter` after next / exit                       | `ret=0`；`iomap{off=0,len=16384,type=1,flags=0x4003}`                                                                |

#### 2.3 迭代字段变化总表

| 字段                               | 初始值             | 第 1 次 begin 后                      | 第 1 次结束（4 folio 后） | 退出值             | 更新位置                                  |
| ---------------------------------- | ------------------ | ------------------------------------- | ------------------------- | ------------------ | ----------------------------------------- |
| `iomap_iter.pos`                   | 0                  | 0                                     | 16384                     | 16384              | `iomap_iter_advance()`                    |
| `iomap_iter.len`                   | 16384              | 16384                                 | 0                         | 0                  | 同上                                      |
| `iomap_iter.iter_start_pos`        | 0                  | 0                                     | 0                         | 0                  | `iomap_iter_done()`                       |
| `iomap_iter.flags`                 | 0x1（IOMAP_WRITE） | 0x1                                   | 0x1                       | 0x1                | 构造时指定                                |
| `iomap_iter.iomap.offset`          | 0                  | 0                                     | 0                         | 0                  | `ext4_set_iomap()`                        |
| `iomap_iter.iomap.length`          | 0                  | 16384                                 | 16384                     | 16384              | 同上                                      |
| `iomap_iter.iomap.type`            | 0                  | 1（IOMAP_DELALLOC）                   | 1                         | 1                  | 同上                                      |
| `iomap_iter.iomap.addr`            | 0                  | 0xffffffffffffffff（IOMAP_NULL_ADDR） | 0xffffffffffffffff        | 0xffffffffffffffff | 同上                                      |
| `iomap_iter.iomap.flags`           | 0x0                | 0x3（NEW\|DIRTY）                     | 0x4003（+SIZE_CHANGED）   | 0x4003             | `ext4_set_iomap()` / `iomap_write_iter()` |
| `iomap_iter.iomap.validity_cookie` | 0x0                | 0x1（map.m_seq）                      | 0x1                       | 0x1                | `ext4_set_iomap()`                        |
| `iomap_iter.status`                | 0                  | 0                                     | 0                         | 0                  | 未置位                                    |
| `iomap_iter.srcmap`                | 全 0               | 全 0                                  | 全 0                      | 全 0               | 未写入                                    |

#### 2.4 地址映射汇总

| 阶段        | 文件逻辑区间 | 类型           | 磁盘物理区间                                 | 长度  | 处理方式                                                   |
| ----------- | ------------ | -------------- | -------------------------------------------- | ----- | ---------------------------------------------------------- |
| 第 1 次迭代 | `[0,16384)`  | IOMAP_DELALLOC | 无（`addr=IOMAP_NULL_ADDR`，`map.m_pblk=0`） | 16384 | 页缓存写 4 个 folio，置 dirty；物理块由后续 writeback 分配 |

本次为 delalloc 写：begin 只做空间预留（`ext4_da_reserve_space`）与延迟分配 extent 插入（`ext4_es_insert_delayed_extent`），`iomap.addr` 为 `IOMAP_NULL_ADDR`，数据只进页缓存（`folio_mark_dirty`），不发 bio。

## 3. 按时间顺序的完整事件

```
1. __x64_sys_write → ksys_write → vfs_write → rw_verify_area（权限检查）
2. ext4_file_write_iter：ki_flags=0x0（非 DIRECT）→ ext4_buffered_write_iter
   ├─ inode_dio_wait
   ├─ ext4_write_checks：ext4_generic_write_checks → generic_write_checks → kiocb_modified
   ├─ buffered_iomap=1 → ext4_iomap_buffered_write：delalloc=1, nonda=0 → next=da
   └─ iomap_file_buffered_write：iter{pos=0, len=16384, flags=0x1}
3. 第 1 次 iomap_iter：enter（iomap 全 0）→ next → ext4_iomap_buffered_da_write_next
   → ext4_iomap_buffered_da_write_begin → ext4_iomap_buffered_do_write_begin（delalloc=1）
       → ext4_iomap_map_blocks → ext4_da_map_blocks：
           ext4_es_lookup_extent ×2、ext4_map_query_blocks → ext4_ext_map_blocks、
           ext4_da_reserve_space、ext4_es_insert_delayed_extent
       → map{lblk=0, len=16, pblk=0, flags=0x120}
       → ext4_set_iomap：iomap{off=0, len=16384, type=1(IOMAP_DELALLOC), flags=0x3, addr=0xffffffffffffffff, cookie=0x1}
   → after next ret=1 → iomap_iter_done（iter_start_pos=0）
4. iomap_write_iter（内联）4 个 folio：
   folio0：iomap_write_begin（folio{0,4096,uptodate=0,dirty=0,locked=1}）→ copy → iomap_write_end（uptodate=1,dirty=1）→ put_folio → advance(4096) pos 0→4096 len 16384→12288
   folio1：同上（flags 0x3→0x4003）→ advance(4096) pos 4096→8192 len 12288→8192
   folio2：同上 → advance(4096) pos 8192→12288 len 8192→4096
   folio3：同上 → advance(4096) pos 12288→16384 len 4096→0
5. 第 2 次 iomap_iter：enter（pos=16384 len=0）→ next → ext4_iomap_buffered_da_write_next
   → end 回调 ext4_iomap_buffered_da_write_end（offset=0 length=16384 written=16384）
   → iomap_iter_continue：stale=0 advanced=16384 status=0 iter.len=0 → ret=0
   → after next ret=0 → exit ret=0（iomap 保留：off=0 len=16384 type=1 flags=0x4003）
6. ext4_buffered_write_iter：inode_unlock → generic_write_sync（ki_flags=0x0，无 fsync）→ 返回 16384
```

## 4. 核心调用栈与关键时机

#### 4.1 入口与路径选择

```
__x64_sys_write → ksys_write → vfs_write
  → rw_verify_area（VFS 权限检查）
  → ext4_file_write_iter                 f_op->write_iter
      → ext4_buffered_write_iter
          ├─ inode_dio_wait
          ├─ ext4_generic_write_checks → generic_write_checks
          ├─ kiocb_modified → file_remove_privs_flags / file_update_time_flags
          ├─ ext4_nonda_switch ×2
          └─ ext4_iomap_buffered_write   delalloc=1 → next=ext4_iomap_buffered_da_write_next
                → iomap_file_buffered_write
```

dd 发起 `write(16384)`（ki_flags=0x0，非 `IOCB_DIRECT`），经 VFS 进入 ext4 的 `write_iter`；`ext4_inode_buffered_iomap(inode)` 为真（挂载 `buffered_iomap`，`EXT4_STATE_BUFFERED_IOMAP`）走 iomap buffered 写；`delalloc=1, nonda=0` 选 `ext4_iomap_buffered_da_write_next`，调用 `iomap_file_buffered_write()`，构造 `iter{pos=0, len=16384, flags=0x1(IOMAP_WRITE)}`。

#### 4.2 第 1 次迭代：begin（delalloc 映射）

```
iomap_iter #1 → iomap_iter_next → ext4_iomap_buffered_da_write_next #1
  └─ ext4_iomap_buffered_do_write_begin     map_flags=EXT4_GET_BLOCKS_DELALLOC_RESERVE
      ├─ ext4_iomap_map_blocks
      │    └─ ext4_da_map_blocks
      │         ├─ ext4_es_lookup_extent ×2
      │         ├─ ext4_map_query_blocks → ext4_ext_map_blocks
      │         ├─ ext4_da_reserve_space → __dquot_alloc_space / ext4_claim_free_clusters
      │         └─ ext4_es_insert_delayed_extent
      └─ ext4_set_iomap                    → iomap{off=0,len=16384,type=1(IOMAP_DELALLOC),
                                               flags=0x3(NEW|DIRTY),addr=IOMAP_NULL_ADDR,cookie=1}
```

`next` 回调（`iomap_iter_next` 内联）进入 `ext4_iomap_buffered_da_write_begin` → `ext4_iomap_buffered_do_write_begin(delalloc=true)`；`ext4_da_map_blocks` 查 extent status tree、预留空间并插入延迟 extent，得到 `map{lblk=0, len=16, pblk=0, flags=0x120(EXT4_MAP_DELAYED|EXT4_MAP_NEW)}`；`ext4_set_iomap` 产出 DELALLOC 段：`type=1(IOMAP_DELALLOC)`、`addr=IOMAP_NULL_ADDR`、`flags=0x3`、`validity_cookie=map.m_seq=1`。`iomap_iter_done` 记 `iter_start_pos=0`。

#### 4.3 folio 写入循环（4 个 folio）

```
iomap_write_iter（内联在 iomap_file_buffered_write）：
  ├─ balance_dirty_pages_ratelimited_flags ×4
  ├─ fault_in_readable ×4
  ├─ iomap_write_begin ×4
  │    ├─ iomap_get_folio → __filemap_get_folio_mpol
  │    │    ├─ filemap_alloc_folio_noprof ×4   未命中时分配 4 KiB folio
  │    │    └─ filemap_add_folio ×4 → __filemap_add_folio ×4
  │    ├─ ext4_iomap_valid ×4                  校验 validity_cookie
  │    └─ __iomap_write_begin
  ├─ copy_folio_from_iter_atomic ×4
  ├─ iomap_write_end ×4
  │    ├─ iomap_set_range_uptodate ×4
  │    └─ filemap_dirty_folio ×4 → __folio_mark_dirty ×4 → __mark_inode_dirty ×4
  ├─ __iomap_put_folio ×4 → folio_unlock ×4
  └─ iomap_iter_advance ×4                     pos 0→4096→8192→12288→16384，len 16384→0
```

每个 folio：`iomap_write_begin` 时 `folio{uptodate=0, dirty=0, locked=1}`（新分配并加锁）；`copy_folio_from_iter_atomic` 拷贝 4096 字节后 `iomap_write_end` 置 `uptodate=1, dirty=1` 并 `filemap_dirty_folio`；`__iomap_put_folio` 解锁；`iomap_iter_advance(4096)` 推进 `pos/len`。第 1 个 folio 写完 `i_size` 由 0 更新，`iomap.flags` 由 0x3 变为 0x4003（新增 `IOMAP_F_SIZE_CHANGED`）。

#### 4.4 第 2 次迭代：end 回调与退出

```
iomap_iter #2（pos=16384, len=0）→ iomap_iter_next
  └─ ext4_iomap_buffered_da_write_next #2
       ├─ ext4_iomap_buffered_da_write_end（内联）   written=16384 == length，无需回滚
       └─ iomap_iter_continue                        stale=0, advanced=16384, iter.len=0 → ret=0
```

第 2 次进入 `iomap_iter` 时 `iomap->length` 非 0，`iomap_iter_next` 先调 end 回调（`ext4_iomap_buffered_da_write_end`，`written==length` 直接返回），再 `iomap_iter_continue` 返回 0；`iomap_iter` 退出，`iomap` 保留第 1 段映射（`off=0 len=16384 type=1 flags=0x4003`，`ret=0` 时不清零）。

#### 4.5 全流程时间线

```
syscall → vfs_write → ext4_file_write_iter → ext4_buffered_write_iter
  → ext4_iomap_buffered_write（delalloc=1）→ iomap_file_buffered_write
      → 迭代① begin（ext4_iomap_buffered_do_write_begin → ext4_da_map_blocks → ext4_set_iomap）
              → iomap_write_iter 4 个 folio（write_begin → copy → write_end → put_folio → advance）
      → 迭代② end（ext4_iomap_buffered_da_write_end）→ iomap_iter_continue ret=0
  → 返回 16384（页缓存脏 folio，等待 writeback 分配物理块）
```

#### 4.6 全栈（折叠）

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
         └─ ext4_buffered_write_iter
            ├─ inode_dio_wait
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
            ├─ ext4_nonda_switch ×2
            └─ iomap_file_buffered_write   (iomap_write_iter 内联)
               ├─ iomap_iter ×2   (第 1 次 begin + 写 4 个 folio；第 2 次 end + continue)
               │  └─ ext4_iomap_buffered_da_write_next ×2   * next 回调（iomap_iter_next 内联；第 2 次为 end 回调）
               │     ├─ ext4_iomap_buffered_do_write_begin.constprop.0   * begin 回调（ext4_iomap_buffered_da_write_begin）
               │     │  ├─ ext4_iomap_map_blocks
               │     │  │  └─ ext4_da_map_blocks
               │     │  │     ├─ ext4_es_lookup_extent ×2
               │     │  │     ├─ ext4_map_query_blocks
               │     │  │     │  └─ ext4_ext_map_blocks
               │     │  │     │     ├─ ext4_find_extent
               │     │  │     │     │  └─ ext4_cache_extents
               │     │  │     │     ├─ ext4_determine_insert_hole
               │     │  │     │     │  ├─ ext4_es_find_extent_range
               │     │  │     │     │  │  └─ __es_find_extent_range
               │     │  │     │     │  │     └─ __es_tree_search.isra.0
               │     │  │     │     │  └─ ext4_es_cache_extent
               │     │  │     │     │     ├─ __es_tree_search.isra.0
               │     │  │     │     │     └─ __es_insert_extent
               │     │  │     │     └─ ext4_ext_drop_refs
               │     │  │     ├─ ext4_da_reserve_space
               │     │  │     │  ├─ __dquot_alloc_space
               │     │  │     │  │  └─ ext4_get_reserved_space
               │     │  │     │  └─ ext4_claim_free_clusters
               │     │  │     │     └─ ext4_has_free_clusters
               │     │  │     └─ ext4_es_insert_delayed_extent
               │     │  │        ├─ __es_remove_extent
               │     │  │        │  └─ __es_tree_search.isra.0
               │     │  │        └─ __es_insert_extent
               │     │  │           └─ ext4_es_can_be_merged.isra.0
               │     │  └─ ext4_set_iomap
               │     │     └─ jbd2_transaction_committed
               │     └─ iomap_iter_continue
               ├─ balance_dirty_pages_ratelimited_flags ×4
               ├─ fault_in_readable ×4
               ├─ iomap_write_begin ×4
               │  ├─ iomap_get_folio ×4
               │  │  └─ __filemap_get_folio_mpol ×4
               │  │     ├─ filemap_alloc_folio_noprof ×4
               │  │     └─ filemap_add_folio ×4
               │  │        └─ __filemap_add_folio ×4
               │  └─ ext4_iomap_valid ×4
               ├─ iomap_write_end ×4
               │  ├─ iomap_set_range_uptodate ×4
               │  └─ filemap_dirty_folio ×4
               │     └─ filemap_dirty_folio.part.0 ×4
               │        ├─ __folio_mark_dirty ×4
               │        └─ __mark_inode_dirty ×4
               │           ├─ inode_io_list_move_locked
               │           │  └─ wb_io_lists_populated
               │           └─ wb_wakeup_delayed
               ├─ __iomap_put_folio ×4
               │  └─ folio_unlock ×4
               └─ iomap_iter_advance ×4
```

## 5. 结论

1. **buffered 写走 iomap 需要 `buffered_iomap` 挂载选项**：`ext4_inode_buffered_iomap(inode)`（`EXT4_STATE_BUFFERED_IOMAP`）为真时 `ext4_buffered_write_iter()` 走 `ext4_iomap_buffered_write() → iomap_file_buffered_write()`，否则回退 `generic_perform_write()`；`delalloc=1` 时 `next` 为 `ext4_iomap_buffered_da_write_next`（begin 用 `EXT4_GET_BLOCKS_DELALLOC_RESERVE`）。
2. **16 KiB 写只触发 2 次 `iomap_iter`**：第 1 次 begin + `iomap_write_iter` 内联处理 4 个 folio（每 folio：`iomap_write_begin → copy → iomap_write_end → __iomap_put_folio → iomap_iter_advance`），第 2 次 end + `iomap_iter_continue` 返回 0 退出。
3. **字段演变**：`iomap.type` 0 → 1（IOMAP_DELALLOC）；`iomap.offset/length` 0/0 → 0/16384；`iomap.flags` 0 → 0x3（NEW|DIRTY）→ 0x4003（+SIZE_CHANGED）；`iomap.addr` → `IOMAP_NULL_ADDR`；`validity_cookie` → `map.m_seq=1`；`iomap_iter.pos/len` 随 `iomap_iter_advance` 0→16384 / 16384→0。
4. **folio 状态**：4 个 folio 均 `write_begin(uptodate=0,dirty=0,locked=1) → write_end(uptodate=1,dirty=1) → put_folio(unlock+put)`。
5. **delalloc 不产生 bio**：数据只进页缓存并置 dirty（`filemap_dirty_folio → __mark_inode_dirty`），物理块分配推迟到 writeback；`iomap.addr` 为 `IOMAP_NULL_ADDR`。

## 6. struct iomap 全字段演变

#### 6.1 buffered 写（ino=4097）

| 阶段                                 | `iter.flags`       | `iomap.type`        | `iomap.offset`/`length` | `iomap.flags`           | `iomap.addr`                          | `iomap.bdev` | `iomap.validity_cookie` |
| ------------------------------------ | ------------------ | ------------------- | ----------------------- | ----------------------- | ------------------------------------- | ------------ | ----------------------- |
| `iomap_file_buffered_write` 初始     | 0x1（IOMAP_WRITE） | 0                   | 0 / 0                   | 0x0                     | 0x0                                   | 0            | 0x0                     |
| `ext4_set_iomap` 后（第 1 次 begin） | 0x1                | 1（IOMAP_DELALLOC） | 0 / 16384               | 0x3（NEW\|DIRTY）       | 0xffffffffffffffff（IOMAP_NULL_ADDR） | `sb->s_bdev` | 0x1（map.m_seq）        |
| 第 2 轮 `iomap_write_iter`           | 0x1                | 1                   | 0 / 16384               | 0x4003（+SIZE_CHANGED） | 0xffffffffffffffff                    | `sb->s_bdev` | 0x1                     |
| `iomap_iter` exit（ret=0）           | 0x1                | 1                   | 0 / 16384               | 0x4003                  | 0xffffffffffffffff                    | `sb->s_bdev` | 0x1                     |

#### 6.2 从字段看出的要点

1. **`iomap.flags` 由 `ext4_set_iomap()` 决定**：`ext4_inode_datasync_dirty(inode) || offset+length > i_size` → `IOMAP_F_DIRTY`；`EXT4_MAP_NEW` → `IOMAP_F_NEW`；之后 `iomap_write_iter()` 在 `i_size` 增长时追加 `IOMAP_F_SIZE_CHANGED`。
2. **`type`/`addr` 由 `map.m_flags` 决定**：`EXT4_MAP_DELAYED` → `IOMAP_DELALLOC` + `IOMAP_NULL_ADDR`；`EXT4_MAP_UNWRITTEN` → `IOMAP_UNWRITTEN` + `pblk<<blkbits`；`EXT4_MAP_MAPPED` → `IOMAP_MAPPED` + `pblk<<blkbits`；否则 `IOMAP_HOLE` + `IOMAP_NULL_ADDR`。
3. **`validity_cookie = map.m_seq`**：`ext4_iomap_valid()` 在 `iomap_write_begin()` 中比对 `EXT4_I(inode)->i_es_seq`，防止过期映射被用于写。
4. **退出时 `iomap` 不清零**：`iomap_iter_continue()` 返回 0 时不执行 `memset(iomap/srcmap, 0)`，退出后仍保留第 1 段映射（`off=0 len=16384 type=1 flags=0x4003`）。
