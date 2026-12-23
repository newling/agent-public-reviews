> This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed:** [ROCm/rocm-systems#19057](https://github.com/ROCm/rocm-systems/pull/19057)

**Scope:** Full independent review of all 18 files, including generated ISA metadata, issue, wait checking, observers, debugger interactions, tests and performance.

**Head:** `c6a1ab8daef15aaab17bb701289dd612fc16bb91` on `8b20ccf59e3831de957132f537c2eea0178a09e9`

**Suggestions branch:** [review/pr19057-v2-suggestions](https://github.com/newling/rocm-systems/tree/review/pr19057-v2-suggestions), based on the reviewed head. [Compare all three changes](https://github.com/newling/rocm-systems/compare/c6a1ab8daef15aaab17bb701289dd612fc16bb91...6270ec3b462660e314081e948e02f619ac074809).

## Tests

Release native tests: 12,929 passed, 1,013 skipped and one disabled on each of the submitted and suggested revisions. Submitted head: 6,604 AMD ISA Python tests passed, 38 skipped, all ten ISAs regenerated cleanly. The suggestion branch passed pre-commit.

## Summary

**Four waves can share a decoded multiply and disagree about whether its inputs are ready.** The [issue loop](https://github.com/ROCm/rocm-systems/blob/c6a1ab8daef15aaab17bb701289dd612fc16bb91/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/compute_unit.cpp#L4122) checks that it still owns the decode and that the next wave has a matching live code window. It then executes the handler again with that wave’s registers, mask and dependencies.

I varied the [partial-wait test](https://github.com/ROCm/rocm-systems/blob/c6a1ab8daef15aaab17bb701289dd612fc16bb91/emulation/rocjitsu/tests/instruction_cache_test.cpp#L2605). All four waves loaded into lane 0. For the multiply I enabled lane 0 in one wave and lane 1 in the other three.

```asm
ds_load_b32  v0, v4
ds_load_b32  v2, v4
ds_load_b32  v3, v4
s_wait_dscnt 2        ; v0 is ready, v2 and v3 may still be pending
v_mul_f32    v1, v0, v2
```

The warning named **v2 and the second load** and followed the one overlapping wave as I moved it through all four slots. Changing the threshold to 1 silenced it: only v3 can still be pending, and the multiply doesn’t read it. Both thresholds gave the expected values. Checking the answer alone would have missed a lost warning.

## Actionable items

No code defect found. The [PR bot](https://github.com/ROCm/rocm-systems/actions/runs/51141005838/job/157936410652) failed because the description lacks a tracking reference. Please add the applicable issue or Jira ID. This is a PR metadata change, not a source commit.

## Suggestions

1. **Reuse the four-byte shadow probe.** [The B128 check](https://github.com/ROCm/rocm-systems/blob/c6a1ab8daef15aaab17bb701289dd612fc16bb91/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/memory_wait_scoreboard.cpp#L640) queries four bytes separately. [dc1ccd63ecd](https://github.com/newling/rocm-systems/commit/dc1ccd63ecd86785f625eb96bdba2756b144d3d2) uses `pending_vgpr(first, 4)` and keeps the early exit between halves of an eight-register tuple. The compiled checker shrank by 96 bytes. The eight-register check took 15.6% less time in the median of 31 pairs, not a kernel-level claim.
2. **Include the declaring headers.** [c28d975a023](https://github.com/newling/rocm-systems/commit/c28d975a02301a103bd8b441ef9985d9db4f0b90) adds `<iterator>` for [`std::size`](https://github.com/ROCm/rocm-systems/blob/c6a1ab8daef15aaab17bb701289dd612fc16bb91/emulation/rocjitsu/tests/instruction_cache_test.cpp#L1584) and direct headers for other standard types used by that test file. No build failure observed.
3. **Describe the observable ordering.** [The test](https://github.com/ROCm/rocm-systems/blob/c6a1ab8daef15aaab17bb701289dd612fc16bb91/emulation/rocjitsu/tests/wavefront_slot_test.cpp#L523) mentions a lock batch, but [each step takes its own guard](https://github.com/ROCm/rocm-systems/blob/c6a1ab8daef15aaab17bb701289dd612fc16bb91/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/compute_unit.cpp#L5117). [6270ec3b462](https://github.com/newling/rocm-systems/commit/6270ec3b462660e314081e948e02f619ac074809) says what matters: when one workgroup retires, its callback must see the other still running.

## Scope decisions

**Keep the live plugin check.** [A trap in wave 2 can install an observer for wave 3](https://github.com/ROCm/rocm-systems/blob/c6a1ab8daef15aaab17bb701289dd612fc16bb91/emulation/rocjitsu/tests/instruction_cache_test.cpp#L822) in the same step. Checking only at group entry would miss that change. Even a counting plugin disables [handoff](https://github.com/ROCm/rocm-systems/blob/c6a1ab8daef15aaab17bb701289dd612fc16bb91/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/compute_unit.cpp#L4144) and [fused LDS issue](https://github.com/ROCm/rocm-systems/blob/c6a1ab8daef15aaab17bb701289dd612fc16bb91/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/compute_unit.cpp#L4356), but not per-wave specialization. Profile those shortcuts without an execution plugin.

## Commentary

**Which benchmark would catch a regression?** I’d keep two:

- **Adjacent reuse:** in shortened gfx1250 GPT-OSS attention (sequence 512), enabling handoff reduced elapsed time in all six paired rounds, median **5.5%**, using the same executable. Toggling only LDS fusion gave a much smaller, less consistent change (median −0.9%). The [ordered retirement loop](https://github.com/ROCm/rocm-systems/blob/c6a1ab8daef15aaab17bb701289dd612fc16bb91/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/memory_wait_scoreboard.cpp#L2712) skipped 44% of potential event checks in this kernel. That’s a count, not a time saving.
- **Wait checking:** in the LDS loop below, the median cost of turning ordinary diagnostics on fell from **53.45 to 19.37 ns per instruction**. This is the clearest reason I see to keep the extra scoreboard logic. The code makes the default safety check substantially cheaper.

Here’s [#19061](https://github.com/ROCm/rocm-systems/pull/19061) alone versus the same revision plus this PR. Four waves at one PC, 20 pairs per cell, median paired change in elapsed time. Negative is faster.

| Loop | Ordinary checks | Checks off | Ordinary + XCNT | Ordinary + counting plugin |
|---|---:|---:|---:|---:|
| 16 scalar adds + branch | −19.2% | −18.6% | −19.4% | −3.4% |
| 8 LDS loads + wait + branch | −28.2% | −9.2% | −9.0% | −12.7% |

Both loops still benefit with [checking off](https://github.com/ROCm/rocm-systems/blob/c6a1ab8daef15aaab17bb701289dd612fc16bb91/emulation/rocjitsu/docs/configuration.md#L662). That bypasses diagnostic tracking, not the modeled wait. The last column compares builds with the **same plugin**, not the cost of its callbacks.

<details>
<summary>Correctness, path coverage and CI</summary>

**Correctness checks.** All 36 added native tests executed. The two launch-handoff tests require the CLI, so I ran them via their CTest registrations. I also counted entries into the changed paths in a separate build. The adjacent register/wait, VSKIP, scalar load, LDS load, global load and barrier wake tests all reached adjacent reuse. The partial LDS retirement case reached the combined check six times. Instrumented binaries supplied counts only.

I compared the previous and new scoreboards, then the suggested revision, on 4,096 deterministic histories of 512 operations. Per-history digests agreed for observed events, shadow queries, counter positions and hazard callbacks. The probe mixed ordered and unordered issues, overlapping and independent destinations, source holds, partial waits, X translations, backpressure, accesses, cancellation and clear. This is a differential check against prior behavior, not an independent ISA oracle.

I ran all 32 combinations of threshold, slot and mode on the submitted head, #19061 alone and the two together. The four-wave example used one pinned code grant, private LDS data distinct per wave, two initialized lanes and an untouched-lane sentinel. I changed EXEC just before the multiply, rotated the overlapping slot through 0–3 and ended with a wait for zero. Both thresholds ran under all four settings in the table. Checked modes diagnosed precisely the one overlapping read at threshold 2. Off produced no warning and allocated no diagnostic scoreboard. The plugin saw 24 callbacks for the six instructions across four waves. In a separate counter build, 16 of the 32 multiplies in the eight ordinary-check trials actually arrived via handoff.

The [corpus workflow](https://github.com/ROCm/rocm-systems/actions/runs/51141005058) passed release, ASan/UBSan, GCC UBSan and TSan. The [benchmark workflow](https://github.com/ROCm/rocm-systems/actions/runs/51141067790), [repository ASan summary](https://github.com/ROCm/rocm-systems/actions/runs/51144959853/job/157950457735) and [multi-arch summary](https://github.com/ROCm/rocm-systems/actions/runs/51144959587/job/157958746551) passed.

</details>

<details>
<summary>Checking modes: method, counters and all 20 rounds</summary>

Release, Clang 23, `-O3`, x86-64-v4, LTO off, Threadripper PRO 9995WX, shared host. C = [#19061 head](https://github.com/ROCm/rocm-systems/commit/3b35dde343b8b1b07801f8c9a86dcd32fa523511). B = C plus the reviewed head, merging the two sibling heads on their common base. These are not comparisons against a moving develop branch.

One pinned CPU, synchronous CDNA5 CU `step()`, four waves, one PC, a pinned code grant. A = 16 `s_add_co_u32` + branch. L = eight independent `ds_load_b128` into v4–v35, 32 active lanes, `s_wait_dscnt 0` + branch. Each process warmed up for 100 laps and measured 24,000. I checked final PCs, per-wave issue counts, output registers, no unexpected diagnostics, empty or absent scoreboard after the wait, and callback counts. Mode settings were applied directly to the CU before launch.

| Setting | A: C → B, ns/inst | A: middle 10 paired changes | L: C → B, ns/inst | L: middle 10 paired changes |
|---|---:|---:|---:|---:|
| W: ordinary | 30.95 → 24.91 | −19.6 to −18.8% | 154.26 → 110.89 | −28.5 to −27.6% |
| O: off | 30.66 → 24.93 | −19.1 to −18.0% | 100.66 → 91.86 | −9.7 to −8.4% |
| X: ordinary + XCNT | 30.89 → 24.87 | −19.7 to −18.9% | 261.25 → 237.78 | −9.2 to −8.8% |
| P: ordinary + before-execute counter | 36.49 → 35.20 | −4.0 to −3.0% | 168.39 → 147.11 | −12.9 to −12.1% |

Times are medians. B was faster in all 20 rounds of every B/C comparison. Ranges are the 6th through 15th sorted paired changes, not confidence intervals. For L the within-round difference `(C_on − C_off) − (B_on − B_off)` had median 33.89 ns/inst, middle ten 33.28–35.78. This measures all changes that interact with the setting, not just fusion.

Separately, over 1,000 total L laps per mode, all 40,000 issues reached specialized code. W, O and X each made 29,990 adjacent handoffs. Only W fused any loads (31,996 of 32,000; each wave first needed a scoreboard). P made zero handoffs and fused zero loads. This was a minimal counter, not a benchmark of a production plugin.

Round, first loop, then A and L in fixed column order. Each order token gives the mode and which build ran first, e.g. WB = ordinary, B then C. Adjacent pairs, each build first ten times per mode and loop. Values are always C/B in ns/issued instruction, including waits and branches. Analyses use unrounded measurements.

```text
 # 1  A order       W            O            X            P            L order       W              O             X              P
 1 A  PC WB XB OB   30.65/24.82  31.25/24.81  30.96/24.86  36.49/35.40  XB WB PB OC   155.78/111.37  100.72/90.98  261.31/237.72  168.98/147.76
 2 L  PB XB OB WC   30.49/24.91  30.57/25.08  30.99/24.78  36.73/35.07  XB PC OB WC   154.65/110.53  100.35/92.34  260.60/237.53  168.10/146.77
 3 L  WB XC PB OC   30.69/24.91  30.79/24.97  30.87/24.78  36.82/35.15  OC WC PB XC   153.86/117.52  100.66/91.77  262.21/239.49  169.29/148.09
 4 L  XC OB PB WC   31.67/24.86  30.67/24.91  30.94/25.03  36.77/35.29  XB PC WC OC   159.92/111.20  101.78/91.43  261.01/238.58  168.56/148.38
 5 L  PC OB XB WC   30.80/24.91  30.80/24.91  30.75/24.82  36.18/35.10  WB XC OC PB   154.33/112.27  100.80/90.63  262.19/238.00  169.86/146.88
 6 L  PB WB XC OC   31.08/25.01  31.13/24.93  30.97/24.90  36.40/35.41  XB WC PC OC   154.43/110.85  101.52/91.83  261.83/238.04  168.64/148.24
 7 L  PB XB OB WC   31.11/25.41  30.65/24.84  30.89/24.81  36.83/35.20  WC PC OB XB   154.26/112.63  100.79/91.89  262.55/238.46  168.14/148.67
 8 L  OB WC PB XC   30.84/24.86  30.75/25.57  30.98/25.13  36.47/35.52  WC PC XC OC   153.81/110.40  100.65/92.18  261.00/237.82  168.63/147.21
 9 L  XC OC WB PC   30.94/25.06  30.47/24.90  30.84/24.87  36.80/35.05  PB WC OB XB   154.21/113.05  100.27/92.78  260.65/237.39  168.24/152.97
10 L  WB PC OB XB   30.71/24.92  30.49/24.91  30.57/24.86  36.90/35.11  PC XB OC WB   154.90/110.98  100.71/92.57  260.96/237.59  168.33/146.66
11 L  OB XB PB WC   30.91/25.09  30.67/24.93  30.79/24.81  36.50/35.20  PB OB WB XB   153.76/110.43  100.33/90.28  260.81/238.37  168.66/147.93
12 A  XC WB PB OC   31.00/25.53  30.24/25.03  31.01/25.01  36.13/35.16  OB WB PC XC   153.52/111.22  100.33/94.04  261.35/237.16  168.65/146.96
13 L  PB XC OC WC   31.04/24.69  30.53/24.89  30.67/24.96  36.69/35.64  XC WB OB PB   154.26/110.37  100.43/91.10  261.57/237.25  168.25/147.01
14 A  OB WC XC PC   30.82/24.90  30.39/24.83  30.75/24.82  36.50/35.11  WB XC OB PC   155.75/110.72  100.45/92.93  261.49/237.74  168.45/146.64
15 L  OC XB PC WC   30.97/24.72  30.53/25.04  30.95/24.83  36.19/35.46  XC WB OC PB   153.49/111.01  100.64/90.79  261.56/237.45  168.34/147.90
16 L  PC XB WC OB   30.97/24.98  31.15/24.95  30.88/25.36  36.45/35.20  PC OB WB XB   153.58/110.53  100.32/90.83  258.28/238.09  168.20/146.70
17 L  PB XC OC WB   30.80/24.80  30.33/24.99  30.61/24.89  36.65/35.42  WC PB XB OC   153.55/110.76  100.19/91.29  260.72/237.86  168.13/147.94
18 L  XB WB OC PC   31.18/24.84  30.37/24.93  31.27/25.08  36.44/35.04  XC PB OC WC   154.35/110.68  102.25/92.09  261.44/237.47  168.10/146.68
19 A  WB PC XC OC   31.02/25.36  30.78/24.78  31.07/24.79  36.46/35.37  WC PC OB XC   153.27/110.93  102.00/92.63  261.20/237.22  168.44/146.67
20 A  OC WB XB PC   31.09/24.79  31.53/24.98  30.72/24.99  36.43/35.17  PB WB XC OB   156.31/110.55  102.16/92.83  260.35/238.06  168.25/145.85
```

</details>

<details>
<summary>How much is handoff versus specialized issue? Same executable, 20 rounds</summary>

The separate rebuilds below gave a surprisingly small estimate for handoff on adds. To check for sensitivity to code layout I used **one** additional B executable. Three process-start switches let me reject [the specialization](https://github.com/ROCm/rocm-systems/blob/c6a1ab8daef15aaab17bb701289dd612fc16bb91/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/compute_unit.cpp#L4122), null out `last_slot` on entry to that loop, or force [`independent_lds`](https://github.com/ROCm/rocm-systems/blob/c6a1ab8daef15aaab17bb701289dd612fc16bb91/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/compute_unit.cpp#L4356) false. The scoreboard implementation stayed fixed.

| Path enabled | Add, ns/inst | LDS, ns/inst |
|---|---:|---:|
| G: general issue only | 36.29 | 158.79 |
| R: specialized issue, neither shortcut | 32.51 | 143.69 |
| N: R + fusion | 32.54 | 134.89 |
| U: R + handoff | 28.49 | 138.16 |
| B: R + both | 28.54 | 130.55 |

With both shortcuts off, specialization alone helped relative to G (paired medians −10.5% for adds and −9.7% for LDS). Turning handoff back on with fusion already enabled (B/N) gave −12.5% and −2.8% respectively, 20/20 rounds faster for each. Turning fusion back on with handoff enabled (B/U) gave −5.2% for LDS, 19/20 faster. As a negative control, the add loop showed no consistent response to the fusion switch (11/20 faster).

So I wouldn't assign most of the add speedup to one mechanism. Handoff and specialization both matter. G still includes the PR's other changes, and the switches themselves can affect compiled code. Compare rows within this experiment; don't subtract times across binaries or add percentages.

Same A/L loops and lap counts as above, ordinary checks, no plugin. Four randomized blocks of five rounds, with each variant in each running position once per block. Round, first loop, then A order and A times, L order and L times. Times always G R N U B, ns/inst.

```text
 # 1  A seq      G     R     N     U     B  L seq       G      R      N      U      B
 1 A  NUGRB  36.15 32.25 32.72 28.28 28.56  UBGNR  156.49 142.98 133.40 137.57 129.79
 2 A  RBNUG  35.92 32.68 32.55 28.19 28.31  BGNRU  159.37 141.95 135.23 138.91 129.95
 3 A  BNUGR  38.08 33.60 35.56 30.93 28.59  GNRUB  166.59 145.11 138.24 138.52 128.39
 4 L  UGRBN  36.47 32.46 32.37 28.28 28.64  RUBGN  159.12 141.92 135.87 138.61 130.62
 5 A  GRBNU  37.00 32.59 32.42 28.64 29.15  NRUBG  161.10 143.70 135.47 138.06 132.45
 6 L  NGUBR  36.55 33.68 32.31 28.57 28.84  BNRGU  158.89 142.38 134.56 138.64 133.74
 7 L  UBRNG  36.30 32.56 32.65 28.83 28.65  RGUBN  159.23 145.82 134.01 140.24 131.31
 8 L  RNGUB  36.17 32.76 32.79 28.51 28.70  NRGUB  158.38 142.96 135.86 139.28 134.27
 9 L  BRNGU  36.47 32.58 32.67 28.50 28.32  UBNRG  158.69 144.22 134.41 139.20 132.09
10 A  GUBRN  37.01 32.19 32.53 28.74 28.02  GUBNR  152.98 148.00 142.97 135.96 138.18
11 L  UNRBG  35.73 32.19 32.75 28.38 27.93  BNRUG  154.51 144.42 135.55 138.27 132.41
12 A  NRBGU  36.14 32.64 31.88 28.27 28.52  RUGBN  158.47 144.55 135.51 138.00 132.36
13 L  RBGUN  36.74 32.20 32.77 28.93 28.65  NRUGB  158.96 144.47 136.03 139.65 130.47
14 L  GUNRB  35.30 32.55 32.12 28.09 28.35  UGBNR  160.21 140.92 133.65 139.27 129.31
15 A  BGUNR  36.34 32.29 32.97 29.96 28.78  GBNRU  159.38 143.92 132.13 136.55 129.69
16 L  BRGNU  36.23 32.48 32.66 28.27 29.02  URGNB  160.41 144.98 137.27 137.50 132.47
17 L  RGNUB  36.28 31.47 32.43 28.28 27.93  NBURG  154.24 142.43 133.82 136.43 129.39
18 L  GNUBR  36.40 32.80 32.42 28.54 28.41  BURGN  155.90 143.69 133.71 136.97 128.72
19 A  UBRGN  35.68 31.82 32.33 28.49 28.46  RGNBU  155.39 140.15 131.20 136.83 127.52
20 L  NUBRG  35.06 31.60 31.78 27.61 27.55  GNBUR  157.39 139.24 131.34 135.64 128.55
```

</details>

<details>
<summary>Attention: what did the kernel actually use? Dispatch counters and six matched rounds</summary>

[Corpus workload](https://github.com/ROCm/rocjitsu-test-corpus/blob/970fb7cb6d94f818a6dd65f9a928eeee26edce7a/corpus/benchmarks/triton/workloads.py#L453), causal GPT-OSS attention shortened to 512, gfx1250, BF16, batch 1, 64 query and 8 KV heads, head dimension 64, no sliding window. One simulator worker, process affinity limited to four CPUs. This is a standalone kernel, not a token or model request.

**Counts, not timings.** I separated the two attention dispatches from layout preparation and output poisoning. Both visited the decoded wait-check point 9,169,920 times. Handoffs accounted for 8,407,797 and 8,412,071 visits (about 92%), fused LDS issue for 165,888 per dispatch (1.8%). That suggested a larger effect from disabling handoff than from disabling fusion.

The [ordered suffix](https://github.com/ROCm/rocm-systems/blob/c6a1ab8daef15aaab17bb701289dd612fc16bb91/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/memory_wait_scoreboard.cpp#L2712) also did real work here. In each dispatch, retirement saw 917,504 candidate records over 188,416 calls. In 113,664 calls it reached a still-pending record in the ordered tail. Because the tail holds disjoint registers with nondecreasing counter and FIFO positions, it could skip **404,480 further record checks** in total (44% of the candidates). This counts only entries *after* the first pending one. It is not a time saving of 44%, and is separate from fusing the load check.

One reason not to equate reuse with scalar arithmetic: of 1,766,400 specialized SALU issues per dispatch after excluding branches, waits and barriers, 98.2% and 99.3% were in runs of 16 waves. But 701,440 per dispatch were [`s_set_vgpr_msb`](https://github.com/ROCm/rocm-systems/blob/c6a1ab8daef15aaab17bb701289dd612fc16bb91/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/isa/arch/amdgpu/generated/cdna5/sopp_exec.cpp#L41), a wave-state update. The run lengths measure an opportunity to share work, not proof that the work can be vectorized.

**Timings.** Same runtime switches as the CU control, applied to the shared runtime. B = both, N = no handoff, U = no fusion. Separate counter runs verified that each switch zeroed its intended counter while leaving the other active. Six rounds covering every order, fresh process per variant, one warmup, two timed launch-and-synchronize samples in ms, final sample checked against the CPU reference. No counters in the timing binaries.

| Round | Order | B | N | U |
|---|---|---:|---:|---:|
| 1 | UNB | 843.882 / 843.812 | 888.673 / 895.068 | 850.407 / 854.807 |
| 2 | NBU | 843.304 / 846.220 | 893.382 / 898.462 | 848.644 / 855.766 |
| 3 | BNU | 840.906 / 843.824 | 892.765 / 896.734 | 844.142 / 846.943 |
| 4 | NUB | 836.043 / 842.566 | 890.735 / 893.781 | 848.382 / 849.256 |
| 5 | BUN | 896.763 / 894.860 | 926.232 / 923.687 | 899.349 / 878.751 |
| 6 | UBN | 858.517 / 863.649 | 892.826 / 900.902 | 866.755 / 870.078 |

Using one mean per process, paired B/N changes ranged from −5.93% to −3.15% and B/U from −1.12% to +0.76%. The latter is small relative to the variation. These are six comparisons, not twelve independent pairs.

</details>

<details>
<summary>Earlier separate builds: one wave, different PCs, scoreboard rollback and longer attention cases</summary>

**CU experiment.** Release, Clang 23, `-O3`, x86-64-v4, LTO off, Threadripper PRO 9995WX, one pinned host CPU, shared machine. C is [the #19061 head](https://github.com/ROCm/rocm-systems/commit/3b35dde343b8b1b07801f8c9a86dcd32fa523511). B is C merged with the reviewed head. The other builds are controls, not proposals:

- I keeps the new issue paths but uses the old wait tracking, scoreboard and VDS tables.
- N keeps the new paths but passes no next slot to the reuse loop.
- U disables only the fused disjoint LDS check, retaining the rest of the new scoreboard.

The driver runs synchronous `step()` with a pinned code grant. One loop has 16 scalar adds and a branch. The other has eight independent `ds_load_b128` instructions into v4–v35 with 32 active lanes, `s_wait_dscnt 0` and a branch. The four-PC control places identical programs 256 bytes apart. After 100 warmup laps, each process times 42,000 single-wave laps or 14,000 four-wave laps per shape. It checks PCs, instruction counts, register contents and zero wait diagnostics. Results are elapsed ns divided by issued instructions. Fixed-seed shuffled order in each of 17 rounds.

| Loop | Cache only | Issue changes, old scoreboard | Full except adjacent reuse | Full except LDS fusion | Full |
|---|---:|---:|---:|---:|---:|
| Add, 1 wave | 43.55 | 42.08 | 41.63 | 42.83 | 42.72 |
| Add, 4 PCs | 38.42 | 35.89 | 35.43 | 36.16 | 37.02 |
| Add, 4 waves at 1 PC | 32.35 | 25.38 | 27.14 | 25.18 | 25.31 |
| LDS, 1 wave | 183.02 | 172.04 | 139.65 | 175.46 | 157.69 |
| LDS, 4 PCs | 175.04 | 164.87 | 140.54 | 164.25 | 143.64 |
| LDS, 4 waves at 1 PC | 161.39 | 140.63 | 124.92 | 140.17 | 120.71 |

For four waves at one PC, the median paired changes B/C were −20.0% for adds and −24.6% for LDS. The fifth through thirteenth ordered changes were [−23.4%, −19.4%] and [−25.1%, −24.0%] respectively. The analogous B/U range for LDS was [−13.9%, −13.1%]. These are within-experiment spreads. Different code layouts and shared-host load can affect absolute times, including the one-wave control.

Each row gives the round and execution order, followed by C, I, N, U, B in fixed column order. Within each column the six times follow the table’s row order.

```text
 1 BUNCI  44.03/38.92/33.00/191.26/178.00/170.33  49.00/37.80/26.61/180.76/192.75/151.47  43.24/36.88/28.07/146.62/153.04/130.05  43.40/37.57/27.10/180.36/165.24/141.01  44.15/37.67/25.94/158.75/143.16/123.03
 2 CUINB  47.59/41.01/32.70/188.85/184.75/163.15  42.88/36.64/26.15/181.02/168.84/143.91  41.79/37.64/35.41/172.32/157.80/129.75  42.30/36.16/26.06/176.44/165.12/140.44  42.98/38.37/26.51/159.57/147.57/142.56
 3 NCUBI  47.82/42.44/35.52/241.19/190.21/171.52  53.03/39.32/27.80/186.35/181.87/155.13  47.47/39.98/29.63/156.94/155.09/136.35  44.86/37.73/26.80/193.53/184.22/154.43  46.34/40.21/27.79/171.58/158.38/133.00
 4 UNBCI  43.37/38.21/38.09/182.54/175.55/159.56  44.98/37.09/27.31/171.24/165.08/141.42  44.08/38.02/29.37/154.00/153.34/134.84  47.48/39.13/26.54/183.48/170.69/153.55  46.54/40.10/27.90/166.38/148.47/121.25
 5 BUNCI  44.07/39.07/36.65/182.53/175.04/163.24  42.99/35.99/25.70/173.13/164.76/141.98  41.63/37.66/26.75/138.64/138.94/124.91  43.01/36.26/25.18/177.26/165.11/141.79  52.21/37.12/25.31/157.96/146.01/122.25
 6 BINUC  43.20/38.42/31.58/182.01/174.02/161.12  42.73/35.74/25.21/172.04/165.33/139.78  40.74/35.12/26.67/138.40/140.54/124.12  41.89/35.66/25.06/175.33/162.37/138.42  42.79/37.02/25.21/157.69/141.22/120.71
 7 UBCNI  42.89/37.90/31.78/183.02/175.17/162.46  41.74/35.57/25.16/172.62/163.88/138.63  40.94/35.04/28.19/138.69/141.33/124.35  43.13/35.57/26.30/174.48/164.46/140.17  42.72/38.40/25.56/156.79/141.36/120.08
 8 IBUCN  42.92/38.17/31.35/188.05/173.20/158.37  42.08/35.89/25.27/176.80/165.01/147.85  41.06/35.02/27.55/144.22/141.64/125.74  42.16/35.62/24.96/174.76/159.95/139.44  42.32/36.51/25.58/156.59/144.61/120.23
 9 CBUIN  43.55/38.07/32.84/183.06/179.38/161.87  46.85/36.97/27.98/172.13/163.42/140.63  42.57/35.80/27.24/139.60/137.42/124.04  44.40/36.57/26.37/183.31/168.18/141.91  42.48/36.44/25.13/162.44/164.85/125.97
10 INUCB  44.43/39.49/32.21/188.66/177.79/163.52  42.06/35.82/25.35/170.13/168.19/140.92  41.15/35.43/26.74/141.05/139.98/125.96  42.56/36.30/26.23/178.35/166.99/143.01  43.74/37.54/25.88/160.22/147.28/122.60
11 BNIUC  46.84/41.57/32.35/189.36/176.33/163.37  42.34/36.13/25.49/175.15/166.76/141.00  43.39/36.75/28.01/148.32/144.95/129.79  43.31/36.55/25.98/183.47/164.25/145.34  43.57/37.57/26.36/162.58/151.17/125.19
12 CNUBI  47.56/40.94/32.90/184.56/173.65/159.20  41.76/35.88/25.19/169.96/163.86/138.59  43.30/35.11/27.07/143.49/142.01/124.92  42.37/35.32/25.12/175.17/161.20/138.29  42.29/36.37/25.18/155.90/141.30/120.20
13 CUIBN  43.23/38.23/31.41/181.99/174.06/161.39  41.91/35.96/25.53/169.99/164.87/139.01  40.42/34.88/26.72/139.45/137.74/124.10  42.03/36.78/25.04/175.46/161.77/138.59  42.30/36.57/25.13/155.70/141.87/120.15
14 BCNIU  42.80/37.83/31.05/180.69/172.77/159.22  42.01/35.70/25.38/170.94/163.52/138.57  40.80/34.83/26.77/139.65/137.28/125.16  42.22/35.87/25.04/174.21/161.56/139.12  42.56/36.42/25.06/155.16/140.67/120.18
15 BCIUN  43.18/37.99/31.31/180.61/171.33/158.17  41.73/35.66/25.25/169.36/164.00/138.51  41.67/34.77/26.44/138.58/137.32/123.95  42.90/35.34/24.98/173.03/159.36/137.74  42.22/36.33/25.23/155.28/140.66/119.33
16 NBICU  43.02/38.41/31.38/180.98/173.42/158.73  41.81/35.60/25.29/170.83/162.85/138.36  40.65/35.37/26.69/137.79/138.02/124.77  42.83/35.45/24.98/173.14/159.71/137.93  42.64/36.54/25.14/155.59/143.64/119.73
17 ICUNB  43.89/38.92/33.46/182.15/173.55/158.88  41.77/35.70/25.25/169.89/163.69/139.12  41.55/36.00/27.14/138.67/139.39/123.51  41.51/35.20/24.93/173.24/161.31/138.32  42.70/36.72/25.11/155.71/141.36/119.39
```

**Attention.** [Corpus revision](https://github.com/ROCm/rocjitsu-test-corpus/tree/970fb7cb6d94f818a6dd65f9a928eeee26edce7a), `gpt_oss.causal_seq2560`, gfx1250, one simulator worker, process affinity limited to the same four CPUs, BF16, batch 1, 64 query and 8 KV heads, head dimension 64. The workload compiles before measurement, poisons outputs and checks against a chunked CPU reference. No model server or full generation run. Seconds per kernel, one timed launch per process, no separate warmup:

| | Pair 1 | Pair 2 |
|---|---:|---:|
| Cache only first | 1 | 0 |
| Cache only | 18.99043 | 19.01632 |
| With this PR | **17.34155** | **17.04188** |

The two paired reductions were 8.7% and 10.4%. A later unpaired sequence was I 18.62808, B 25.32720, N 38.74379 seconds. With that variation I would not rank the components by attention timing. A separate instrumented sequence-512 process counted 37,082,024 adjacent handoffs and 165,888 fused LDS issues in 38,982,298 trips through the decoded wait-check point, including setup kernels. Those process-wide counts include setup. The per-dispatch experiment above isolates attention.

The shorter sequence-768 control used one warmup and three timed launches per process in this order, with the same remaining parameters. These are seconds per timed launch, not averages.

```text
noadj 2.02921 3.32373 1.92084
issue 1.90501 1.89465 1.89185
both 1.90737 1.99127 1.98390
cache 2.50483 2.06476 2.07622
nofuse 1.87340 1.89278 1.88248
nofuse 1.83501 1.82737 1.83143
cache 2.43839 2.43899 2.04110
both 1.84526 2.95801 2.62061
issue 1.85063 1.84745 1.83899
noadj 1.93786 2.53949 2.20400
```

</details>

<details>
<summary>Four-register simplification: code size and individual dependency-check timings</summary>

**Suggestion check.** For the first suggestion I separately timed `check_instruction` with one outstanding, disjoint result. The calls used a CDNA5 move, B128 store, B128 load and eight-register WMMA operands, in that order. Same Release configuration, one pinned CPU, 50,000 warmup checks followed by 7,000,000 checks per measurement. In 31 paired rounds the median relative changes were +0.9%, −2.4%, −0.4% and −15.6%. These are dependency checks only, not kernel speedups. The compiled `check_instruction` symbol went from 2,235 to 2,139 bytes. The reference and suggestion both retained the range and remapping checks.

Round, run order, then ns/check for H (submitted head) and W (word-probe suggestion), each in the operand order above.

```text
 1 WH  4.32/6.10/5.70/8.74  4.48/5.76/5.82/7.57
 2 HW  4.58/6.00/5.68/9.12  4.39/5.63/5.64/7.54
 3 WH  4.48/5.91/5.68/8.94  4.33/5.56/5.59/7.50
 4 HW  5.11/5.71/5.47/9.14  4.44/5.74/5.76/7.70
 5 HW  4.35/5.65/5.60/8.82  4.37/5.63/5.55/7.71
 6 WH  4.33/5.68/5.64/8.91  4.39/5.53/5.58/7.52
 7 WH  4.36/5.70/5.65/9.02  4.43/5.68/5.67/7.57
 8 WH  4.45/5.71/5.66/8.71  4.35/5.58/5.68/7.56
 9 WH  4.37/5.80/5.87/9.98  4.54/5.64/6.46/7.65
10 WH  4.63/5.82/5.86/9.17  4.50/5.63/5.64/7.88
11 HW  4.36/5.68/5.60/9.22  4.45/5.59/5.73/7.77
12 WH  4.34/5.67/5.85/9.19  4.49/5.64/5.65/7.68
13 WH  4.45/5.74/6.15/9.18  4.41/5.97/5.78/7.66
14 HW  4.37/5.75/5.63/8.93  4.46/7.97/14.09/8.47
15 HW  4.57/5.86/5.78/15.23  10.37/10.96/14.09/17.87
16 HW  9.55/6.45/5.87/9.38  4.48/5.67/6.13/15.79
17 WH  7.57/11.08/5.91/9.49  10.86/5.96/12.06/18.28
18 WH  4.39/5.79/5.77/9.20  4.63/5.82/5.73/7.58
19 HW  4.45/6.08/5.78/9.16  4.49/5.70/5.69/7.83
20 HW  4.40/5.80/5.80/9.09  4.44/5.62/5.72/7.65
21 WH  4.38/5.74/5.63/8.94  4.62/5.60/5.60/7.83
22 WH  4.50/5.96/5.80/9.00  4.38/5.99/5.90/7.69
23 WH  4.37/5.68/5.61/8.90  4.46/5.53/5.93/7.80
24 HW  4.35/5.75/5.70/9.83  4.50/5.64/5.66/7.84
25 HW  4.60/5.83/5.72/9.20  4.53/5.66/5.69/7.64
26 HW  4.55/5.84/5.74/8.86  4.44/5.66/5.82/7.75
27 WH  4.37/5.84/5.91/9.13  4.41/5.62/5.70/7.64
28 WH  4.41/6.21/6.23/9.11  4.47/5.69/5.87/7.71
29 HW  4.47/5.83/5.73/9.59  4.50/5.71/5.95/7.56
30 HW  4.40/5.79/5.73/9.12  4.48/5.66/5.71/7.72
31 WH  4.52/5.78/5.74/9.02  4.42/6.14/6.13/7.50
```

</details>
