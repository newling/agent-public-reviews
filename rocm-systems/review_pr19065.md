> This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed:** [ROCm/rocm-systems#19065](https://github.com/ROCm/rocm-systems/pull/19065)

Independent review of `5e3112b08962` on `8b20ccf59e38`. The two suggestion commits change four files (+59/-6) relative to the submitted head. [Suggestion branch](https://github.com/newling/rocm-systems/tree/review/pr19065-suggestions) · [Combined diff against the submitted PR head](https://github.com/newling/rocm-systems/compare/5e3112b08962054e80a42f17dca3ec9d15c9599e...38c85f3131b538df45b4195da965f601458183d0)

## Tests

Release SDK builds passed. The submitted head passed 729 focused tests with 22 skips, plus 100 repeats of 26 pool and wakeup tests. The suggestion branch passed 730 focused tests with 22 skips and 100 repeats of both placement tests. Removing the pending-placement check reproduced the failure with the same regression test. A local merge of the suggestions into develop `219f368180b3` passed 840 focused tests with 22 skips, including the instruction caches and the revised sparse pool benchmark. The synthetic handoff timings below used the integrated build.

## Summary

Stable worker preferences give related CUs a better chance of reusing decoded instructions on the same worker, and batching up to 16 synchronous steps per wave-state lock acquisition amortizes locking. Handoff addresses a narrower scheduling delay. An active worker can yield the rest of its quantum to start the last ready CU, making the suspended quantum available for another worker to finish. Coalescing cross-XCD wakeups and reusing idle AQL cursor pins also reduce command-processor work.

The author’s pre-rebase measurement of the full PR (`ae90e9c207a5` against develop `914883fccd9e`) found a 6.83% reduction in time to first token and an 8.65% reduction in full GPT-OSS request time on reserved cores. The reported gfx1201 model results ranged from 1.33% faster for Qwen3-0.6B to 0.16% slower for Llama 3.2 1B with synthetic weights. Across 66 standalone GCC cases, the geometric mean duration fell by 1.55%, with a 3.25% slowdown in the gfx1100 FP32 VALU case that was sensitive to relinking. Instruction-window reuse, adjacent-wave handler reuse, and batched tensor/LDS transfers have since merged. The marginal model benefit after those changes remains open, and the matrix tuple and live dependency-check changes are separate PRs. [PR measurements](https://github.com/ROCm/rocm-systems/pull/19065) · [Model reproducer](https://gist.github.com/ed67f9a5c823ccdefdc002b397214fb2/c981973fe157e408de86ffa6a3576afdbe690c06) · [Instruction-window reuse](https://github.com/ROCm/rocm-systems/pull/19061) · [Adjacent-wave handler reuse](https://github.com/ROCm/rocm-systems/pull/19057) · [Tensor/LDS batching](https://github.com/ROCm/rocm-systems/pull/19063) · [Matrix tuples](https://github.com/ROCm/rocm-systems/pull/19058) · [Dependency checks](https://github.com/ROCm/rocm-systems/pull/19060)

## Actionable items

### Preserve the fanout deferral across duplicate owner doorbells

At `command_processor.cpp:5868`, the owner queues an asynchronous doorbell to continue placement after the peers have received their shard notifications. A second owner doorbell can already be runnable in the current epoch, for example after two host doorbell writes at the same tick. It sees the admitted entry in `entries_before`, bypasses the deferral, and places the owner's workgroups before the peers are eligible to process theirs. The grid completes, and comparing modeled placement ticks still passes because both epochs can run at the same tick. [Deferral and fresh-entry check](https://github.com/ROCm/rocm-systems/blob/5e3112b08962054e80a42f17dca3ec9d15c9599e/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/command_processor.cpp#L5841)

I reproduced it with four XCD partitions and a same-priority callback queued behind the owner doorbell or doorbells. The callback sees zero placements with one doorbell and two owner placements when a duplicate is queued. Commit `38c85f3131b` gives the deferral its own continuation event. Doorbell passes keep deferring while that event is pending and the idle fanout conditions still hold. The regression checks placements before the epoch boundary and then checks that all eight workgroups place and the signal retires. [Placement fix](https://github.com/newling/rocm-systems/commit/38c85f3131b538df45b4195da965f601458183d0)

## Suggestions

### Size worker groups using the partitions that share the pool

Each SoC owns its dispatch pool, but the command processor supplies its engine-wide partition ID and the engine’s total partition count. If four partitions share a 16-worker pool in an eight-partition engine, the partition’s preferred group is two workers wide before the submission caps it, and the handoff estimate allows at most four active CUs per submission. A count of four doubles the group width and raises that cutoff to six active CUs with the same pool and workload. [Pool setup](https://github.com/ROCm/rocm-systems/blob/5e3112b08962054e80a42f17dca3ec9d15c9599e/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/soc.cpp#L427) · [Submission call](https://github.com/ROCm/rocm-systems/blob/5e3112b08962054e80a42f17dca3ec9d15c9599e/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/command_processor.cpp#L3714) · [Handoff estimate and worker groups](https://github.com/ROCm/rocm-systems/blob/5e3112b08962054e80a42f17dca3ec9d15c9599e/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cpu_dispatch_pool.h#L98-L157)

Could the SoC assign a stable local index to each distinct partition that can submit to its pool, once the command processors are assigned to partitions? The pool could use that index and count for both the worker preferences and the initial handoff estimate, with any worker still free to take work from the shared queue. A focused test could hold the pool width and local work fixed, then add unrelated engine partitions and verify that both policy choices stay the same. [Shared queue fallback](https://github.com/ROCm/rocm-systems/blob/5e3112b08962054e80a42f17dca3ec9d15c9599e/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cpu_dispatch_pool.h#L376)

### Measure whether handoff finishes the batch sooner

The published 48-thread gfx1250 setup has eight partitions and 40 pool workers. There the policy can hand off a partially executed quantum with three through seven active CUs. At eight active CUs, the submission exceeds the contention cutoff. At two, no CU rank can suspend at the checkpoint. At 24 threads in a local pool probe, shifting the same total CUs from four per partition to alternating three and five reduced cross-worker resumes from 2,259 to 240 over 2,400 submissions. The five-CU submissions crossed the cutoff, so only the lighter partitions were eligible. [Thread preset](https://github.com/ROCm/rocm-systems/blob/5e3112b08962054e80a42f17dca3ec9d15c9599e/emulation/rocjitsu/configs/gfx1250_mi455x.json#L5) · [Handoff estimate](https://github.com/ROCm/rocm-systems/blob/5e3112b08962054e80a42f17dca3ec9d15c9599e/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cpu_dispatch_pool.h#L98) · [Suspension checkpoint](https://github.com/ROCm/rocm-systems/blob/5e3112b08962054e80a42f17dca3ec9d15c9599e/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/compute_unit.h#L734)

In the same binary, I held worker preferences and lock batching fixed and toggled whether a CU could suspend at the checkpoint. Across eight timing pairs per case, the balanced median elapsed changes were +2.2%, +2.1%, and +1.5% at 24, 32, and 48 total threads. The uneven loads gave mixed results, and elapsed time also varied in the dense control with zero transfers. The probe repeatedly executes one branch on a single host. The decode-cache cost of moving between workers during a real request and the effect of a different CPU topology remain open. The full timing pairs are below.

Could we extend the partition-aware benchmark with equal total work spread evenly and unevenly, then time from the first submission until the last partition finishes? A short sequence of real kernels would also exercise reuse of decoded instructions across launches. Pair those timings with an active-CU histogram and cross-worker resume counts from a separate instrumented run. For GPT-OSS, compare current `develop` with the scheduler PR, then repeat the PR run with suspension disabled to estimate handoff’s contribution. A CPU with a different cache topology would help test whether that result carries over. The same updated baseline would let us revisit the gfx1100 VALU result. [Published timing setup](https://gist.github.com/ed67f9a5c823ccdefdc002b397214fb2/c981973fe157e408de86ffa6a3576afdbe690c06)

### Exercise the scheduling used by a partitioned command processor

The opt-in sparse submission benchmark uses the convenience overload, so its calls omit partition identity and the partition count. Worker preferences stay disabled and the contention gate treats the pool as single-partition. Commit `c81cf78a5f8` passes the partition information, keeps the calling workers' decode caches warm across batches, reuses the same per-CU result storage, and adds a case on each side of its handoff cutoff. It retains the total instruction count check for every CU. [Benchmark update](https://github.com/newling/rocm-systems/commit/c81cf78a5f849a7eb4211ac5c57cd1ec5c6ab130) · [Current benchmark call](https://github.com/ROCm/rocm-systems/blob/5e3112b08962054e80a42f17dca3ec9d15c9599e/emulation/rocjitsu/tests/cpu_dispatch_pool_test.cpp#L831)

## Scope decisions

- The idle AQL cursor optimization has a distinct VM lifetime contract. The cursor pin is reused only after checking the live namespace, and a nonempty ring gets a fresh effect gate. The invalidation test forces revocation between the cursor reads and admission. That separation makes cursor-pin reuse a candidate for an independent benchmark toggle. [AQL fetch](https://github.com/ROCm/rocm-systems/blob/5e3112b08962054e80a42f17dca3ec9d15c9599e/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/command_processor.cpp#L5537) · [Pin lifetime tests](https://github.com/ROCm/rocm-systems/blob/5e3112b08962054e80a42f17dca3ec9d15c9599e/emulation/rocjitsu/tests/gpu_vm_service_test.cpp#L1080)

## Commentary

A reserved task rank remains valid across the bitmap exchange because the exchange replaces one ready bit with one ready bit. The release publishes the remaining budget before another worker can claim it with acquire. Ownership changes only after the issuing worker has left the wave-state guard and its fetch scope. The lock batch stops for pending notices, a guest yield, or debugger activity. The pool tests cover the resume-in-place path when another worker wins the last ready task, live LDS wait state through a transfer, and VM revocation before the next issue. [Bitmap exchange](https://github.com/ROCm/rocm-systems/blob/5e3112b08962054e80a42f17dca3ec9d15c9599e/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cpu_dispatch_pool.h#L258) · [Lock batch and suspension guard](https://github.com/ROCm/rocm-systems/blob/5e3112b08962054e80a42f17dca3ec9d15c9599e/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/compute_unit.cpp#L5205) · [Pool tests](https://github.com/ROCm/rocm-systems/blob/5e3112b08962054e80a42f17dca3ec9d15c9599e/emulation/rocjitsu/tests/cpu_dispatch_pool_test.cpp#L540)

<details>
<summary>Local handoff timings and transfer counts</summary>

An AMD Clang 23 Release SDK binary built with the PR and the two suggestion commits on develop `219f368180b3` ran on 48 physical cores of a shared Threadripper PRO 9995WX with unreserved clocks. Each round released eight submitters together. Every runnable wave executed a gfx1250 self-branch for 1,024 CU steps. The 24-, 32-, and 48-thread cases used 16, 24, and 40 pool workers, respectively.

Balanced cases put four, five, or seven one-wave CUs on each partition at the three worker budgets. The uneven-CU cases moved one CU from half the partitions to the other half, preserving the total CU and wave counts. The uneven-wave cases kept the balanced CU count and alternated one- and four-wave CUs within each partition. The dense cases doubled the balanced CU count and disabled handoff through the existing gate.

Each timing is in milliseconds for 1,600 rounds after 100 warmup rounds. The two runs in a pair use the same case order, and four pairs start with handoff off. The harness checked final wave instruction counts and quantum results. It counted actual cross-worker resumes in a separate instrumented run of 300 rounds including warmup, or 2,400 submissions per case. The counters take a lock and were disabled for timing. Negative paired changes mean less elapsed time with handoff enabled.

| Total threads | Load | Median elapsed change | Paired range | Faster pairs with handoff | Cross-worker transfers |
| ---: | --- | ---: | ---: | ---: | ---: |
| 24 | Balanced | +2.2% | -5.1% to +11.2% | 3/8 | 2,259 |
| 24 | Uneven CUs | -0.8% | -4.3% to +32.6% | 4/8 | 240 |
| 24 | Uneven waves per CU | -3.1% | -13.7% to +44.7% | 5/8 | 1,421 |
| 24 | Dense control | -1.5% | -14.4% to +29.1% | 5/8 | 0 |
| 32 | Balanced | +2.1% | -3.5% to +21.0% | 4/8 | 1,691 |
| 32 | Uneven CUs | -3.8% | -20.8% to +18.3% | 6/8 | 698 |
| 32 | Uneven waves per CU | +5.7% | -7.3% to +12.6% | 3/8 | 1,538 |
| 32 | Dense control | -0.6% | -7.6% to +8.3% | 4/8 | 0 |
| 48 | Balanced | +1.5% | -12.0% to +24.9% | 3/8 | 1,014 |
| 48 | Uneven CUs | +2.6% | -3.0% to +11.2% | 2/8 | 643 |
| 48 | Uneven waves per CU | +0.2% | -5.3% to +14.8% | 4/8 | 1,159 |
| 48 | Dense control | -5.1% | -13.6% to +3.9% | 7/8 | 0 |

**24 total threads**

| Case and mode | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Off first | 0 | 1 | 1 | 0 | 1 | 0 | 0 | 1 |
| Balanced Off | 146.782 | 155.369 | 133.094 | 127.279 | 140.648 | 129.325 | 133.589 | 129.071 |
| Balanced On | 149.341 | 147.469 | 130.992 | 126.438 | 144.360 | 137.321 | 148.549 | 133.654 |
| Uneven CUs Off | 163.956 | 150.880 | 134.411 | 129.368 | 127.991 | 128.518 | 133.525 | 139.351 |
| Uneven CUs On | 165.305 | 146.646 | 131.243 | 123.862 | 169.775 | 131.627 | 129.780 | 147.742 |
| Uneven waves per CU Off | 317.276 | 332.132 | 269.121 | 254.354 | 344.807 | 272.789 | 275.695 | 267.462 |
| Uneven waves per CU On | 459.164 | 304.328 | 252.899 | 240.975 | 297.407 | 320.077 | 273.227 | 305.120 |
| Dense control Off | 204.127 | 230.084 | 198.337 | 187.498 | 196.572 | 194.948 | 197.345 | 190.903 |
| Dense control On | 263.624 | 196.939 | 191.446 | 178.848 | 209.472 | 192.138 | 194.248 | 228.738 |

**32 total threads**

| Case and mode | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Off first | 0 | 1 | 1 | 0 | 1 | 0 | 0 | 1 |
| Balanced Off | 179.934 | 170.079 | 162.221 | 150.302 | 170.874 | 151.983 | 158.807 | 148.814 |
| Balanced On | 212.178 | 164.090 | 169.613 | 147.788 | 206.744 | 159.039 | 158.389 | 144.107 |
| Uneven CUs Off | 202.508 | 203.978 | 162.933 | 152.982 | 159.856 | 153.490 | 155.881 | 153.722 |
| Uneven CUs On | 181.018 | 161.578 | 158.445 | 145.574 | 189.102 | 161.757 | 153.221 | 143.555 |
| Uneven waves per CU Off | 434.093 | 389.443 | 358.649 | 331.789 | 352.310 | 350.250 | 334.476 | 305.068 |
| Uneven waves per CU On | 486.813 | 360.838 | 352.450 | 326.481 | 396.806 | 353.981 | 369.182 | 343.099 |
| Dense control Off | 272.653 | 257.499 | 246.318 | 231.965 | 238.993 | 260.782 | 228.051 | 219.822 |
| Dense control On | 295.237 | 242.079 | 243.040 | 222.019 | 256.021 | 240.901 | 232.124 | 220.089 |

**48 total threads**

| Case and mode | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Off first | 0 | 1 | 1 | 0 | 1 | 0 | 0 | 1 |
| Balanced Off | 246.893 | 245.246 | 209.286 | 196.951 | 215.405 | 191.466 | 210.730 | 200.937 |
| Balanced On | 243.584 | 215.860 | 210.475 | 201.596 | 222.697 | 239.193 | 199.284 | 221.439 |
| Uneven CUs Off | 266.875 | 219.381 | 211.217 | 196.630 | 209.425 | 202.133 | 207.371 | 198.084 |
| Uneven CUs On | 258.865 | 222.116 | 207.065 | 200.281 | 216.251 | 224.700 | 217.688 | 208.178 |
| Uneven waves per CU Off | 530.434 | 505.147 | 446.472 | 453.823 | 457.208 | 449.247 | 441.869 | 407.710 |
| Uneven waves per CU On | 518.678 | 509.549 | 445.735 | 521.198 | 433.069 | 433.728 | 449.936 | 410.175 |
| Dense control Off | 351.406 | 381.847 | 308.852 | 310.720 | 328.908 | 335.897 | 312.771 | 317.322 |
| Dense control On | 350.229 | 356.070 | 321.006 | 299.438 | 312.728 | 317.873 | 289.302 | 274.040 |

</details>
