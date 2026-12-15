This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed:** [ROCm/rocm-systems#18480](https://github.com/ROCm/rocm-systems/pull/18480)

Follow-up review of race-plugin overhead and coverage at [`b4ca81345f8`](https://github.com/ROCm/rocm-systems/commit/b4ca81345f838d12cbbbe8c44ae82e28f3369af7) (base `develop` at `9c845bbd47e`). The [suggestion branch](https://github.com/newling/rocm-systems/tree/review/pr18480-suggestions) starts at the reviewed head. The [full diff](https://github.com/newling/rocm-systems/compare/b4ca81345f838d12cbbbe8c44ae82e28f3369af7...03d29012443aaacf2bb58cc642ff9b98ce628bba) includes earlier work, but the review below covers only points not raised in the existing discussion.

## Tests

The focused Release tests passed on the PR (803/803) and on the cumulative suggestion branch at [`03d29012443`](https://github.com/newling/rocm-systems/commit/03d29012443aaacf2bb58cc642ff9b98ce628bba) (808/808). Both passed all 175 [gfx1250 HIP race cases](https://github.com/ROCm/rocjitsu-test-corpus/commit/d6e07803bde1a9e78532a517905dce650d082cc8) with the default settings and again with `lds_flush` enabled. The enabled runs agreed on all 160 reports across 66 cases. This compares emulator output, not hardware behavior.

<details>
<summary>Earlier commits included in the tested branch</summary>

[`01a6f9dc156`](https://github.com/newling/rocm-systems/commit/01a6f9dc15692f56cf4af7907209fd08cea863a2) · [`a6e91254490`](https://github.com/newling/rocm-systems/commit/a6e91254490be3e409da585e2bbda4dac105674b) · [`40d966aba4e`](https://github.com/newling/rocm-systems/commit/40d966aba4e2b4846c6af393939091115a54a048) · [`9b7a7b061aa`](https://github.com/newling/rocm-systems/commit/9b7a7b061aaa1721815689880141f5745f999444) · [`5ceaf273453`](https://github.com/newling/rocm-systems/commit/5ceaf2734530a3f2280a3d2546392dcc3da5334e)

</details>

## Summary

With the race detector running, I found no consistent increase in end-to-end time at the PR defaults. Enabling `lds_flush` added **0.112 s per run** on the two-wave async loop, even though it printed no reports. The tensor and hipBLASLt runs showed no clear change in total time.

## Actionable items

None beyond the existing review threads.

## Suggestions

**Reuse the LDS byte ranges already recorded for race checks.** [plugin.cpp:1262](https://github.com/ROCm/rocm-systems/blob/b4ca81345f838d12cbbbe8c44ae82e28f3369af7/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/plugins/race_detector/plugin.cpp#L1262) copies the write intervals before registration. [plugin.cpp:1557](https://github.com/ROCm/rocm-systems/blob/b4ca81345f838d12cbbbe8c44ae82e28f3369af7/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/plugins/race_detector/plugin.cpp#L1557) rebuilds the tensor intervals that [wave_race_state.cpp:252](https://github.com/ROCm/rocm-systems/blob/b4ca81345f838d12cbbbe8c44ae82e28f3369af7/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/plugins/race_detector/core/wave_race_state.cpp#L252) just finalized. Could both paths read `detector->events().ldsIntervals(event)` after successful registration? Deferred mixed FLAT accesses still need `s->mixed_lds->intervals` until the event has its bytes. Commit [`2cc99467ba1`](https://github.com/newling/rocm-systems/commit/2cc99467ba18bffea68a497878ebd59e8130ac07) does this and limits the extra lane count to candidate DS ORs. I did not measure this change in isolation.

**Clarify which cluster destinations are checked.** [race-detector.md:299](https://github.com/ROCm/rocm-systems/blob/b4ca81345f838d12cbbbe8c44ae82e28f3369af7/emulation/rocjitsu/docs/race-detector.md#L299) mentions cluster accesses. For a multicast, [plugin.cpp:1311](https://github.com/ROCm/rocm-systems/blob/b4ca81345f838d12cbbbe8c44ae82e28f3369af7/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/plugins/race_detector/plugin.cpp#L1311) skips peer destinations and returns before the flush check if the current workgroup isn't a target. Could the option's documentation say that it checks only the issuing workgroup's LDS? That would make clear what a clean run means for a peer-only multicast. Commit [`03d29012443`](https://github.com/newling/rocm-systems/commit/03d29012443aaacf2bb58cc642ff9b98ce628bba) includes this clarification.

## Commentary

Mean wall time in seconds per fresh gfx1250 emulator invocation, including startup and exit. Race detection was active in all three columns. The last column compares the two PR settings, with a paired 95% interval.

| Workload | Merge base | PR default | PR with `lds_flush` | Enabled vs. default |
|---|---:|---:|---:|---:|
| Two-wave async loop, 32 workgroups × 512 iterations | 0.856 | 0.861 | 0.973 | +14.0% [+5.8%, +19.7%] |
| Tensor loads, two report sites | 1.302 | 1.281 | 1.278 | −0.2% [−4.6%, +4.0%] |
| hipBLASLt BF16 TN, 1024³, one timed call | 10.493 | 10.647 | 10.710 | +0.6% [−1.9%, +2.6%] |

The hipBLASLt client spent less than 0.1 s on average in the timed call. The roughly 10.6 s process time mostly measures work outside that call.

<details>
<summary>Setup, run order and individual timings in seconds</summary>

On a shared Linux host (Threadripper PRO 9995WX, Release AMD Clang 23, `-O3 -DNDEBUG -march=x86-64-v4`), I changed only the race module and its settings. Each run started a fresh `rocjitsu --daemon` with `wait_checking: "on"` and `require_all_plugins: true`.

* **B** = merge base `27b266f9ae6`. **D** = PR default. Both used `"plugins":{"race":{}}`. **E** = PR with `"plugins":{"race":{"lds_flush":true}}`.
* The HIP probes used two emulator threads on four physical cores. Each process ran one kernel and checked its output. In the async loop, each wave wrote its own LDS range once, then repeated a flush, an async store from LDS and a wait without a workgroup barrier. The tensor probe ran 512 one-wave workgroups, each performing two FLAT stores and 512 one-KiB tensor loads with a wait after each load.
* [hipBLASLt](https://github.com/ROCm/rocm-libraries/actions/runs/48598274702) used solution 7421 and 17 emulator threads on 20 physical cores. Each process ran one warm-up and one timed call (`hipblaslt-bench -m 1024 -n 1024 -k 1024 --transA T --transB N --a_type bf16_r --b_type bf16_r --c_type bf16_r --d_type bf16_r -j 1 -i 1 --print_kernel_info`). Launch rows are the client's host times for that call. The six blocks are exploratory.
* Each column below is a block, run in the listed order. Only the separate warm-up columns were excluded. Bold marks the shortest observation in each block for a given clock. Seconds are arithmetic means in the summary table. Percentage changes use the geometric mean of within-block ratios minus one, with percentile intervals from 20,000 paired bootstrap resamples. For default vs. merge base, the intervals were −5.9% to +7.7% (async), −8.6% to +5.0% (tensor) and −0.3% to +3.6% (hipBLASLt).

**Clean async loop, 32 × 512**

| Block | Warm | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Order | BDE | EBD | BDE | DBE | BED | EDB | DEB | BDE | EBD | DBE | DEB | BED | EDB |
| B Process | 0.97402 | 0.84968 | **0.88670** | **0.90750** | **0.91991** | 1.07737 | 0.91462 | 0.90916 | 0.78554 | 0.76083 | **0.75334** | 0.74643 | 0.76018 |
| D Process | **0.90007** | **0.81357** | 0.89845 | 0.91116 | 1.31135 | **0.94419** | **0.90582** | **0.76413** | **0.76795** | **0.75928** | 0.75838 | **0.73666** | **0.75613** |
| E Process | 1.03451 | 1.02580 | 1.06777 | 1.08135 | 1.03304 | 1.14251 | 1.04544 | 0.86064 | 0.86450 | 0.90489 | 0.86318 | 0.91303 | 0.87357 |

**Tensor load, gfx1250**

| Block | Warm | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Order | BDE | EBD | BDE | DBE | BED | EDB | DEB | BDE | EBD | DBE | DEB | BED | EDB |
| B Process | **1.25142** | **1.22944** | **1.26356** | 1.28283 | 1.26710 | 1.26585 | 1.75497 | 1.39950 | **1.23520** | **1.24444** | **1.22896** | 1.23211 | 1.21797 |
| D Process | 1.29765 | 1.25919 | 1.29064 | **1.27379** | **1.24690** | **1.24413** | **1.23250** | 1.30864 | 1.24807 | 1.41388 | 1.47092 | **1.18782** | 1.18984 |
| E Process | 1.30802 | 1.30727 | 1.29829 | 1.28914 | 1.27274 | 1.34333 | 1.30524 | **1.26033** | 1.35156 | 1.27748 | 1.30448 | 1.29300 | **1.03326** |

**hipBLASLt, 1 timed launch**

| Block | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Order | EBD | BDE | DBE | BED | EDB | DEB |
| B Process | 10.56493 | **10.17005** | **10.02107** | **10.41291** | **10.69761** | 11.09335 |
| D Process | **10.56483** | 10.81065 | 10.11013 | 10.61456 | 10.88437 | 10.89824 |
| E Process | 10.83314 | 10.29799 | 10.41580 | 10.99114 | 10.90713 | **10.81623** |
| B Launch | **0.06064** | **0.06068** | **0.06530** | 0.07710 | 0.07658 | 0.08222 |
| D Launch | 0.08262 | 0.07850 | 0.07266 | **0.06907** | 0.12137 | 0.07946 |
| E Launch | 0.07770 | 0.07537 | 0.06879 | 0.07918 | **0.06760** | **0.06524** |

</details>
