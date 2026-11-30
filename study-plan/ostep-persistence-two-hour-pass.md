# OSTEP persistence — 2-hour complete pass

**Sequence:** complete the four-hour DBMS pass and one-hour Azure AI Search pass
first. Close the currently active OSTEP Chapter 33 and its Chapter 34 synthesis
before treating this as the next in-order book section.

**Scope:** OSTEP Chapters 35–45, the complete persistence section. This is a
mechanism-first interview pass, not evidence of mastery, implementation, or
retention.

**Total focused study:** exactly 120 minutes.

## Block 1 — Persistence and I/O devices

**Time:** 00:00–00:10 (10 minutes)  
**Book units:** OS35, OS36

- Why persistence differs from volatile memory.
- Device interface versus device internals.
- Polling, interrupts, programmed I/O, and DMA.
- Device drivers and the OS device stack.
- Memory-mapped versus explicit I/O instructions.

**Output:** trace one read request from a process through the OS, driver,
controller, device, interrupt, and return path.

**Checkpoint:** explain when interrupts outperform polling and how DMA reduces
CPU involvement without eliminating the CPU or driver.

## Block 2 — Hard-disk mechanics and scheduling

**Time:** 00:10–00:25 (15 minutes)  
**Book unit:** OS37

- Tracks, sectors, cylinders, heads, and zones.
- Seek time, rotational delay, and transfer time.
- Sequential versus random I/O.
- FIFO, SSTF, SCAN, and shortest-positioning-time-first intuition.
- Why disk scheduling belongs below filesystem policy.

**Output:** calculate access time for one seek/rotation/transfer example and
order one request queue using FIFO, SSTF, and SCAN.

**Checkpoint:** identify the dominant latency term for random and sequential
access and explain SSTF starvation.

## Block 3 — RAID

**Time:** 00:25–00:40 (15 minutes)  
**Book unit:** OS38

- Striping, mirroring, and parity.
- RAID 0, 1, 4, 5, and 10 layouts.
- Capacity, reliability, sequential throughput, and random-I/O trade-offs.
- Small-write parity penalty.
- Rebuild risk and why RAID is not a backup.

**Output:** map one logical block to disks for RAID 0, 1, 4, and 5; calculate
usable capacity and I/O cost.

**Checkpoint:** explain why rotating parity improves RAID 4 and why mirrored
storage can still lose data.

## Block 4 — Files, directories, and filesystem implementation

**Time:** 00:40–01:00 (20 minutes)  
**Book units:** OS39, OS40

- File descriptors, open-file tables, offsets, permissions, and reference counts.
- `open`, `read`, `write`, `lseek`, `fsync`, `rename`, links, and mounting.
- Inodes, direct and indirect pointers, directories, and path traversal.
- Data and inode bitmaps, allocation, and free-space tracking.
- Buffer/page cache and delayed writeback.

**Output:** trace `/a/b.txt` from pathname lookup to inode, data block, cached
page, and durable write.

**Checkpoint:** distinguish a pathname, directory entry, inode, file descriptor,
open-file description, hard link, and symbolic link.

## Block 5 — Locality: FFS and log-structured filesystems

**Time:** 01:00–01:15 (15 minutes)  
**Book units:** OS41, OS43

- Why the original Unix filesystem lost locality.
- FFS cylinder groups, placement policy, large blocks, and fragments.
- LFS sequential writes, segments, inode maps, checkpoints, and recovery.
- Segment cleaning, live-block identification, and write amplification.
- Workloads that favor locality-oriented versus log-structured designs.

**Output:** compare where FFS and LFS place one file's inode and data, then
trace an LFS update and cleaning cycle.

**Checkpoint:** explain why LFS can turn small random writes into sequential
writes but cannot avoid garbage collection.

## Block 6 — Crash consistency and data integrity

**Time:** 01:15–01:40 (25 minutes)  
**Book units:** OS42, OS44

- Multi-block update failures and filesystem invariants.
- `fsck` scanning and repair.
- Write ordering and data, metadata, and full-data journaling.
- Journal transaction, commit record, checkpoint, and replay.
- Checksums for detection, not automatic correction.
- Latent sector errors, block corruption, misdirected writes, lost writes,
  scrubbing, and redundancy.

**Output:** enumerate possible crash states for creating a file; trace one
journaled update through crash and recovery; show what a checksum can and cannot
prove.

**Checkpoint:** distinguish WAL-style ordering, journal commit, journal
checkpoint, `fsync`, checksum, replication, RAID, and backup.

## Block 7 — Persistence synthesis

**Time:** 01:40–02:00 (20 minutes)  
**Book unit:** OS45

Explain without notes:

1. A file read from system call to device completion.
2. A file write from cache modification to durable media.
3. Disk latency and scheduler choice.
4. RAID level selection for capacity, speed, and failure tolerance.
5. Inode and directory path traversal.
6. FFS versus LFS placement.
7. Journal recovery after a crash.
8. Detection and recovery for silent corruption.

**Final output:** one end-to-end diagram connecting application, system call,
VFS/filesystem, cache, block layer, driver, controller, storage device, RAID,
journal, and recovery.

Record any explanation that cannot be completed in two to four precise
sentences as a follow-up gap. Do not mark OS35–OS45 introduced until their
individual lesson evidence exists.
