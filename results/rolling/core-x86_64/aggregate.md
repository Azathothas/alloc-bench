# Rolling aggregate

The last **6** run(s) of this suite, on **4** distinct CPU model(s). Primary workload `literal`.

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

 **The ordering does not transfer** in `alpine / x86_64 / static-pie-lto / distro`. 3 allocator(s) changed rank between runs: **jemalloc**, **mimalloc**, **rpmalloc**. **No ordering is published for this group.**

 **Changed which side of the control they sit on:** **mimalloc**. A recommendation naming one of these is a statement about a machine, not about the allocator.

## What survives every run in the window

- `alpine / x86_64 / static-pie-lto / distro`: **jemalloc, rpmalloc** beat the control in all 6 run(s), by more than that run's own MAD each time.

## alpine / x86_64 / static-pie-lto / distro

| allocator | mech | rel median ↓ | rel min ↓ | rel max ↓ | between-run spread ↓ | within-run MAD ↓ | rank | RSS rel ↓ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| jemalloc | `rust-global` | **0.848** | 0.774 | 0.883 | 12.8% | 1.0%–2.5% | 2/1/1/1/1/1  | 1.615 |
| rpmalloc | `rust-global` | **0.865** | 0.817 | 0.889 | 8.3% | 0.9%–3.0% | 1/2/2/2/2/2  | 1.101 |
| mimalloc | `rust-global` | **0.990** | 0.953 | 1.016 | 6.3% | 0.5%–1.9% | 4/3/4/3/3/3  | 3.902 |
| system *(control)* | `baseline` | **1.000** | 1.000 | 1.000 | 0.0% | 1.0%–4.0% | 3/4/3/4/4/4 | 1.000 |
| snmalloc | `rust-global` | **1.170** | 1.034 | 1.179 | 12.4% | 1.1%–5.8% | 5/5/5/5/5/5 | 1.523 |
| hardened_malloc | `rust-global` | **1.221** | 1.185 | 1.282 | 7.9% | 1.5%–3.3% | 6/6/6/6/6/6 | 2.868 |

 **`rank` is this cell's position in each run, newest first**, fastest = 1. A candidate marked  moved, and a moved rank is why no ordering is claimed.

 **The control's own position is how many allocators beat it that run: 2, 3, 2, 3, 3, 3.** That number moving is the same finding as the rank changes above, stated as a count.

 **The within-run MAD is a floor on the uncertainty, not a bound.** The widest cell here is **jemalloc**: it moved **12.8%** between runs while its own samples never spread more than **2.5%** within one.

## The runs in this window

| started | CPU | cores | kernel | commit | CI run |
| --- | --- | --- | --- | --- | --- |
| 2026-12-31T11:01:09Z | Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz | 4 | `Linux 7.0.0-1020-azure` | `43bd8f6` | [`52952211216`](https://github.com/Azathothas/alloc-bench/actions/runs/52952211216) |
| 2026-12-28T11:35:20Z | AMD EPYC 7763 64-Core Processor | 4 | `Linux 7.0.0-1020-azure` | `ba9f8d6` | [`52286301096`](https://github.com/Azathothas/alloc-bench/actions/runs/52286301096) |
| 2026-12-24T10:29:19Z | AMD EPYC 9V74 80-Core Processor | 4 | `Linux 7.0.0-1020-azure` | `f6ee583` | [`51565207148`](https://github.com/Azathothas/alloc-bench/actions/runs/51565207148) |
| 2026-12-21T10:41:00Z | AMD EPYC 9V74 80-Core Processor | 4 | `Linux 7.0.0-1020-azure` | `74f3a44` | [`50782102610`](https://github.com/Azathothas/alloc-bench/actions/runs/50782102610) |
| 2026-12-17T09:55:57Z | Intel(R) Xeon(R) 6975P-C | 4 | `Linux 7.0.0-1018-aws` | `96adb36` | [`50025259518`](https://github.com/Azathothas/alloc-bench/actions/runs/50025259518) |
| 2026-12-14T19:21:11Z | AMD EPYC 7763 64-Core Processor | 4 | `Linux 7.0.0-1020-azure` | `f629771` | [`49371123841`](https://github.com/Azathothas/alloc-bench/actions/runs/49371123841) |

 **A measurement carries its conditions.** Never quote a figure above without naming which of these machines it came from - and where the window spans several, the figure is a range, not a number.
