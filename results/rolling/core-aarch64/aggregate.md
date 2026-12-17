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

 **The ordering does not transfer** in `alpine / aarch64 / static-lto / distro`. 3 allocator(s) changed rank between runs: **jemalloc**, **rpmalloc**, **snmalloc**. **No ordering is published for this group.**

 **Changed which side of the control they sit on:** **snmalloc**. A recommendation naming one of these is a statement about a machine, not about the allocator.

## What survives every run in the window

- `alpine / aarch64 / static-lto / distro`: **jemalloc, mimalloc, rpmalloc** beat the control in all 6 run(s), by more than that run's own MAD each time.

## alpine / aarch64 / static-lto / distro

| allocator | mech | rel median ↓ | rel min ↓ | rel max ↓ | between-run spread ↓ | within-run MAD ↓ | rank | RSS rel ↓ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| jemalloc | `rust-global` | **0.750** | 0.686 | 0.787 | 13.5% | 0.8%–3.6% | 1/1/1/1/2/1  | 1.499 |
| rpmalloc | `rust-global` | **0.770** | 0.714 | 0.784 | 9.1% | 1.4%–3.3% | 2/2/2/2/1/2  | 1.179 |
| mimalloc | `rust-global` | **0.909** | 0.889 | 0.927 | 4.1% | 1.7%–5.8% | 3/3/3/3/3/3 | 4.378 |
| system *(control)* | `baseline` | **1.000** | 1.000 | 1.000 | 0.0% | 1.5%–3.2% | 5/4/4/4/4/4 | 1.000 |
| snmalloc | `rust-global` | **1.030** | 0.972 | 1.059 | 8.4% | 2.1%–4.9% | 4/5/5/5/5/5  | 1.626 |
| hardened_malloc | `rust-global` | **1.133** | 1.079 | 1.148 | 6.1% | 0.9%–4.9% | 6/6/6/6/6/6 | 3.148 |

 **`rank` is this cell's position in each run, newest first**, fastest = 1. A candidate marked  moved, and a moved rank is why no ordering is claimed.

 **The control's own position is how many allocators beat it that run: 4, 3, 3, 3, 3, 3.** That number moving is the same finding as the rank changes above, stated as a count.

 **The within-run MAD is a floor on the uncertainty, not a bound.** The widest cell here is **jemalloc**: it moved **13.5%** between runs while its own samples never spread more than **3.6%** within one.

## The runs in this window

| started | CPU | cores | kernel | commit | CI run |
| --- | --- | --- | --- | --- | --- |
| 2026-12-17T09:54:01Z | aarch64 CPU part 0xd84 | 4 | `Linux 7.0.0-1020-azure` | `96adb36` | [`50025259518`](https://github.com/Azathothas/alloc-bench/actions/runs/50025259518) |
| 2026-12-14T19:20:38Z | aarch64 CPU part 0xd49 | 4 | `Linux 7.0.0-1020-azure` | `f629771` | [`49371123841`](https://github.com/Azathothas/alloc-bench/actions/runs/49371123841) |
| 2026-12-10T18:15:35Z | aarch64 CPU part 0xd49 | 4 | `Linux 7.0.0-1020-azure` | `76d5494` | [`48613832820`](https://github.com/Azathothas/alloc-bench/actions/runs/48613832820) |
| 2026-12-07T13:31:00Z | aarch64 CPU part 0xd49 | 4 | `Linux 7.0.0-1020-azure` | `4df3e17` | [`47831169062`](https://github.com/Azathothas/alloc-bench/actions/runs/47831169062) |
| 2026-12-04T04:19:40Z | aarch64 CPU part 0xd49 | 4 | `Linux 7.0.0-1020-azure` | `7f556e6` | [`47265652213`](https://github.com/Azathothas/alloc-bench/actions/runs/47265652213) |
| 2026-11-30T13:44:57Z | aarch64 CPU part 0xd49 | 4 | `Linux 7.0.0-1020-azure` | `1435803` | [`46431291950`](https://github.com/Azathothas/alloc-bench/actions/runs/46431291950) |

 **A measurement carries its conditions.** Never quote a figure above without naming which of these machines it came from - and where the window spans several, the figure is a range, not a number.
