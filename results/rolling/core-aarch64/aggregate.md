# Rolling aggregate

The last **6** run(s) of this suite, on **2** distinct CPU model(s). Primary workload `literal`.

 **Generated. Do not edit.** `scripts/report/aggregate.py` rewrites this file from the runs under `runs/`, and CI regenerates it after every weekly benchmark.

## How to read every table here

**Every measured column is one where lower is better**, marked `↓`: a ratio under `1.000` beat the control, and one over it lost.  The two exceptions are marked where they appear - `rank` (position, so `1` is best) and the run counts in the prose.

| column | means | good direction |
| --- | --- | --- |
| `rel median ↓` | the middle of this cell's per-run ratios to its own control | **lower**; `0.800` is 20% faster than the image's own allocator |
| `rel min ↓` / `rel max ↓` | the best and worst that ratio has ever been in this window | **lower**, and the GAP between them is the finding |
| `between-run spread ↓` | `(max − min) / median` across machines | **lower**; a large value means the result does not transfer |
| `within-run MAD ↓` | the spread of one run's own samples | **lower**;  it is a floor on the uncertainty, never a bound |
| `rank` | position within each run, newest first | **lower**, `1` = fastest.  A `` marks a candidate whose rank MOVED |
| `RSS rel ↓` | peak resident set relative to the control | **lower**; `3.500` means three and a half times the control's peak memory |

## What this aggregate does not establish

 **The ordering does not transfer** in `alpine / aarch64 / static-lto / distro`. 1 allocator(s) changed rank between runs: **snmalloc**. **No ordering is published for this group.**

 **Changed which side of the control they sit on:** **snmalloc**. A recommendation naming one of these is a statement about a machine, not about the allocator.

## What survives every run in the window

- `alpine / aarch64 / static-lto / distro`: **jemalloc, rpmalloc** beat the control in all 6 run(s), by more than that run's own MAD each time.
  -  **below the control every run but never by more than that run's own MAD:** **mimalloc**. Not counted above: a lead smaller than the run's own spread is no result.

## alpine / aarch64 / static-lto / distro

| allocator | mech | rel median ↓ | rel min ↓ | rel max ↓ | between-run spread ↓ | within-run MAD ↓ | rank | RSS rel ↓ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| jemalloc | `rust-global` | **0.750** | 0.686 | 0.772 | 11.5% | 1.0%–3.1% | 1/1/1/1/1/1 | 1.499 |
| rpmalloc | `rust-global` | **0.766** | 0.714 | 0.802 | 11.4% | 2.6%–3.4% | 2/2/2/2/2/2 | 1.156 |
| mimalloc | `rust-global` | **0.920** | 0.889 | 0.965 | 8.3% | 2.2%–5.8% | 3/3/3/3/3/3 | 4.373 |
| system *(control)* | `baseline` | **1.000** | 1.000 | 1.000 | 0.0% | 1.2%–3.9% | 4/5/4/4/5/4 | 1.000 |
| snmalloc | `rust-global` | **1.017** | 0.972 | 1.049 | 7.6% | 2.1%–4.5% | 5/4/5/5/4/5  | 1.626 |
| hardened_malloc | `rust-global` | **1.123** | 1.079 | 1.142 | 5.6% | 0.9%–7.3% | 6/6/6/6/6/6 | 3.148 |

 **`rank` is this cell's position in each run, newest first**, fastest = 1. A candidate marked  moved, and a moved rank is why no ordering is claimed.

 **The control's own position is how many allocators beat it that run: 3, 4, 3, 3, 4, 3.** That number moving is the same finding as the rank changes above, stated as a count.

 **The within-run MAD is a floor on the uncertainty, not a bound.** The widest cell here is **jemalloc**: it moved **11.5%** between runs while its own samples never spread more than **3.1%** within one.

## The runs in this window

| started | CPU | cores | kernel | commit | CI run |
| --- | --- | --- | --- | --- | --- |
| 2026-12-31T10:59:18Z | aarch64 CPU part 0xd49 | 4 | `Linux 7.0.0-1020-azure` | `43bd8f6` | [`52952211216`](https://github.com/Azathothas/alloc-bench/actions/runs/52952211216) |
| 2026-12-28T11:34:34Z | aarch64 CPU part 0xd49 | 4 | `Linux 7.0.0-1020-azure` | `ba9f8d6` | [`52286301096`](https://github.com/Azathothas/alloc-bench/actions/runs/52286301096) |
| 2026-12-24T10:26:30Z | aarch64 CPU part 0xd84 | 4 | `Linux 7.0.0-1020-azure` | `f6ee583` | [`51565207148`](https://github.com/Azathothas/alloc-bench/actions/runs/51565207148) |
| 2026-12-21T10:38:59Z | aarch64 CPU part 0xd49 | 4 | `Linux 7.0.0-1020-azure` | `74f3a44` | [`50782102610`](https://github.com/Azathothas/alloc-bench/actions/runs/50782102610) |
| 2026-12-17T09:54:01Z | aarch64 CPU part 0xd84 | 4 | `Linux 7.0.0-1020-azure` | `96adb36` | [`50025259518`](https://github.com/Azathothas/alloc-bench/actions/runs/50025259518) |
| 2026-12-14T19:20:38Z | aarch64 CPU part 0xd49 | 4 | `Linux 7.0.0-1020-azure` | `f629771` | [`49371123841`](https://github.com/Azathothas/alloc-bench/actions/runs/49371123841) |

 **A measurement carries its conditions.** Never quote a figure above without naming which of these machines it came from - and where the window spans several, the figure is a range, not a number.
