# hg_malloc Memory Manager

Last checked: `cb71564b9d` (6.2.0-pre0)

Source: `src/core/mem/hg_malloc.c`, `src/core/mem/memcore.h`. The full
description is `src/core/mem/Readme.hg_malloc.md` in the source tree.

hg_malloc is a memory manager for shared memory (shm) and private memory
(pkg), next to q_malloc, f_malloc and tlsf. It is built by default (cmake
option `HG_MALLOC`) and selected at start-up with `-x hg` for shm and
`-X hg` for pkg. Its aim is that the SIP workers do not wait for each
other on the memory lock. Load figures against the other managers are on
the [Measurements](measurements.md) page.

## How it works

Requests up to 65,464 bytes are cells of 21 size classes, 64 B to
65,472 B, with 8-byte aligned payloads. Cells are carved from blocks of
8 KB to 256 KB, which are placed at aligned indices of a page bitmap, so
freed blocks merge into larger holes by themselves. Larger requests are
page runs of the exact size, placed from the top of the arena down. A
cell header is 8 bytes and names its block in 32 bits, which limits an
arena to 256 GB.

Every thread has a cache of its own: a list of free cells per size class.
It frees onto these lists and allocates from them, so the request path
(`hg_cell_alloc()`, `hg_cell_free()`) takes no lock. Cells move between
the caches only through a shared pool, under the arena lock, a batch at a
time: up to 32 cells when a list is empty, half the list when it is full.
All caches together may hold 25% of the arena. A block whose every cell
is back in the pool returns to the bitmap, where any class or a page run
can take it; a class keeps the few it used in the last second.

## Processes and threads

- shm is one arena that all processes share, so hg_malloc refuses `-z`
  above 1.
- It locks internally: the core does not wrap its shm calls in the shm
  lock (`xlocked`), and the TCP reactor's pkg lock is not installed.
- Before a fork the parent returns its cached shm cells to the pool and
  the child starts with empty shm caches. A thread that exits returns its
  caches as well.

## What it checks

A free of memory it does not hold, a pointer that is not the start of an
allocation, a double free, an overwritten header and a damaged block
header are refused and logged with `LM_CRIT`. With `mem_safety=0` the
process aborts on the first error; otherwise the error is counted
(`errors=` in the status output) and the cell leaks rather than being
reused.

With MEMDBG (the default) the report also names the caller, and for a
double free where the memory was freed first.

## Looking at a running Kamailio

- `core.hg_status` returns the shm figures: the bytes in use and their
  peak, the free bytes, the errors, the failed allocations, and the blocks
  and cells of every size class in use.
- With MEMDBG the memory summary (`mem_summary`) and `mod.mem_stats` list
  the live allocations by the place in the code that made them. They hold
  the arena lock while they walk the arena.

For example:

``` shell
kamcmd core.hg_status
```

## What it does not do

- It gives no memory back to the operating system and does not sweep the
  caches of idle threads.
- It asks for no huge pages itself. With the kernel's
  `transparent_hugepage/shmem_enabled` set to `always`, shm sits on 2 MB
  pages anyway, and every manager then holds 44% to 167% more load: see
  [Measurements](measurements.md#huge-pages).
- Its counters are block-granular: cells in private caches count as used
  in `core.shmmem` and `pkg.stats`.
