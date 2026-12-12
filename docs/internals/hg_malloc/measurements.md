# hg_malloc Measurements

Last checked: `e7dca78ed8` (6.2.0-dev)

[hg_malloc](index.md) is a memory manager for shm and pkg that serves a
request from the thread's own lists and takes its lock once per batch of
cells. This page compares it under SIP load with the other managers:
q_malloc, f_malloc and tlsf. Every manager ran from the same binary and
configuration file, selected with `-x` and `-X`.

## Setup

- Server: bare metal, 2 x Xeon E5-2690 v2, Debian 13, kernel 6.12.
- Kamailio: built as the Debian package is (`-O2`, hardening, MEMDBG
  off), pinned to one NUMA node: 8 UDP workers on 8 cores, the other
  processes and the NIC interrupts on 4 more.
- Memory: 64 GB of shm and 64 MB of pkg, so that memory never limits; 4K
  pages unless stated.
- UDP socket: a 512 MB receive buffer (`maxbuffer=268435456`, which the
  kernel doubles, with `net.core.rmem_max` raised to 536870912).
- Load: sipp on five other hosts (four in load-balancer mode), none over
  49% CPU at a point that holds.

A point is 30 s of load. It holds when every call completes; the highest
holding point ran twice. CPU is that of all Kamailio processes over 15 s
inside the load. Resident memory is the PSS of all of them after the
load, so a shared page counts once.

The ladders ran on a build made shortly before hg_malloc was merged. The
points at 60,000, 135,000 and 150,000 calls/s in transaction mode were
repeated on `e7dca78ed8` with the same result.

With a 64 MB receive buffer hg_malloc holds less (120,000 calls/s, 30,000
load-balanced, 180,000 on huge pages) and so does tlsf on 4K pages
(60,000), while q_malloc and f_malloc hold 60,000 there.

## Transaction mode

INVITE answered with 486 by tm, its ACK absorbed. Each ladder started
high and stepped down by 15,000 calls/s to the first rate that held.

| Manager | Holds, calls/s | Fails at, calls/s (failed calls) |
| --- | --- | --- |
| q_malloc | 45,000 | 60,000 (0.8% in one of two runs) |
| f_malloc | 45,000 | 60,000 (18.0%) |
| tlsf | 75,000 | 90,000 (3.8%) |
| hg_malloc | 135,000 | 150,000 (2.3%) |

At 150,000 calls/s the eight workers of hg_malloc run 8.3 cores and the
socket drops. At 60,000 f_malloc completes 82% of the calls on 1.5 cores:
its workers wait for its lock. tlsf at 60,000 runs 2.84 cores with
170,963 sipp retransmissions, hg_malloc 2.56 to 2.67 cores with none.

At 45,000 calls/s, where every manager completes every call:

| Manager | Cores | sipp retransmissions | p99 response, ms | Resident after the load, MiB |
| --- | --- | --- | --- | --- |
| q_malloc | 3.35 | 230,743 | under 1,000 | 1,892 |
| f_malloc | 2.23 | 0 | under 200 | 1,609 |
| tlsf | 2.16 | 0 | under 500 | 1,513 |
| hg_malloc | 1.98 | 0 | under 2 | 1,677 |

## Load-balancer mode

`record_route()`, dialog with `dlg_manage()`, dispatcher round-robin over
32 sipp UAS, in-dialog ACK and BYE loose-routed, every call held so that
50,000 are up at once. Steps of 5,000 calls/s.

| Manager | Holds, calls/s | Fails at, calls/s (failed calls) | CPU at 10,000 calls/s, cores | Resident at 10,000 calls/s, MiB |
| --- | --- | --- | --- | --- |
| f_malloc | 15,000 | 20,000 (20.7%) | 2.44 | 875 |
| hg_malloc | 40,000 | 45,000 (30.3%) | 2.09 | 919 |

hg_malloc holds 40,000 on 8.5 cores and fails at 45,000 on CPU
(8.8 cores); f_malloc at 20,000 runs 6.6.

## Huge pages

The kernel backs shared memory with transparent huge pages when
`/sys/kernel/mm/transparent_hugepage/shmem_enabled` is `always`;
Kamailio's shm pool then sits on 2 MB pages with no code change. Same
binary, configuration and rule as in transaction mode, that setting the
only change:

| Manager | Holds on 4K pages, calls/s | Holds on huge pages, calls/s | Gain |
| --- | --- | --- | --- |
| q_malloc | 45,000 | 90,000 | 100% |
| f_malloc | 45,000 | 120,000 | 167% |
| tlsf | 75,000 | 150,000 | 100% |
| hg_malloc | 135,000 | 195,000 | 44% |

On huge pages the first failures are at 105,000 (q_malloc), 135,000
(f_malloc), 165,000 (tlsf) and 210,000 calls/s (hg_malloc); hg_malloc
holds 195,000 on 8.3 to 8.4 cores. At 150,000 calls/s, where tlsf and
hg_malloc both complete every call with no retransmission, tlsf runs 7.1
cores with p99 under 500 ms and hg_malloc 5.9 to 6.0 cores with p99 under
10 ms.
