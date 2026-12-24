> This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed:** [ROCm/rocm-systems#19063](https://github.com/ROCm/rocm-systems/pull/19063)

Independent review of all 32 files, [`8b20ccf59e38` → `2043850b6851`](https://github.com/ROCm/rocm-systems/compare/8b20ccf59e3831de957132f537c2eea0178a09e9...2043850b685173abf09a04ad41191e2449035e22). [Suggestion branch](https://github.com/newling/rocm-systems/tree/review/pr19063-suggestions) · [Four commits relative to the reviewed head](https://github.com/newling/rocm-systems/compare/2043850b685173abf09a04ad41191e2449035e22...28a4293f7881eaaddef77b0fcc884274b95195af). The performance experiments below use a separate combined build.

## Tests

Release native main, CU, array writeback and both launcher handoffs: **12,919 passed** on the submitted head, **12,920 passed** on [`28a4293f788`](https://github.com/newling/rocm-systems/commit/28a4293f7881eaaddef77b0fcc884274b95195af) including the new single-plane case. Each had 1,013 skips and one disabled test. All 25 added or reworked test registrations ran. The two handoffs ran via CTest. Formatting and standalone header checks passed on the suggestion branch.

An independent element-by-element oracle checked 8,192 rank-2 tiles on both revisions and 8,192 higher-rank tiles on the suggestion branch. It compared LDS bytes including sentinel gaps, issue ranges, deferred global addresses and the final cursor. A separate combined-build probe used a decoded tensor load and a second wave’s simulated DS read through the race plugin. All 72 cases agreed across the 2D, general 4D and compact 4D paths: unsynchronized copied and zero-filled bytes raced in both orders; padding and synchronized controls did not.

## Summary

There are two different costs here: **describing a tile** and **moving its bytes**. A regular load can keep a descriptor and a cursor instead of building a list of every element. With a live local grant it can also handle many ordinary reads in a single VM call. In the attention kernel I tried, the descriptor shape prevented both, even though each load touched just one plane. A small change to the eligibility check saved about 10% on that kernel.

Two details worth preserving:

- A batch can stop in the middle of a wide row. The cursor includes the gap after each finished row, but the copy does not touch those gap bytes. The [retry test](https://github.com/ROCm/rocm-systems/blob/2043850b685173abf09a04ad41191e2449035e22/emulation/rocjitsu/tests/instruction_cache_test.cpp#L1409) changes the source while another wave runs, so rereading an already staged word would actually fail the test.
- The [direct LDS writeback](https://github.com/ROCm/rocm-systems/blob/2043850b685173abf09a04ad41191e2449035e22/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/memory_pipeline.cpp#L236) is restricted to unobserved, synchronous loads with complete, private destinations. It still charges and retires the wait counters. Tensor observers separately need to see zero-filled LDS writes, but no global reads for those bytes.

## Actionable items

No correctness defect found. The [PR bot](https://github.com/ROCm/rocm-systems/actions/runs/51144159918/job/157947383780) is failing on the missing tracking reference. Please link the relevant issue or Jira ticket in the PR description.

## Suggestions

1. **Let a higher-rank tile use the 2D path when it has just one plane.** At [tensor_dma.h:876](https://github.com/ROCm/rocm-systems/blob/2043850b685173abf09a04ad41191e2449035e22/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/isa/arch/amdgpu/shared/tensor_dma.h#L876), `rank() == 2` excludes every tensor load in the shortened GPT-OSS attention dispatch I measured. All 20,480 were padded BF16 tiles of shape `64 × 16 × 1 × 1`. Each built 1,024 element records for a 2 KiB payload. That record buffer exceeds the [4 KiB retention limit](https://github.com/ROCm/rocm-systems/blob/2043850b685173abf09a04ad41191e2449035e22/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/mem_state.h#L69), so retirement discards it. That’s **20,971,520 records per dispatch** that need not be built.

   [`9cf228018b5`](https://github.com/newling/rocm-systems/commit/9cf228018b5f10bab8e01614b834b839d99e7142) checks the validated count against the area of one plane, keeping the original descriptor for observers. Higher axes then contribute only coordinate zero. **The count alone isn’t enough:** a zero higher tensor extent masks even that coordinate. The patch keeps those cases and genuine multi-plane tiles on the element walker. The new test checks all three cases; on the submitted head only the positive path-selection assertion failed, not the data. This is an optimization, not a wrong-result bug.

2. **Keep one unit of progress for strided reads.** The last production caller moved off [try_read_rows](https://github.com/ROCm/rocm-systems/blob/2043850b685173abf09a04ad41191e2449035e22/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/gpu_vm.cpp#L979). Its only remaining users are tests, and dividing the cursor by the row width can hide an incorrect byte offset. [`bf9d0712cd0`](https://github.com/newling/rocm-systems/commit/bf9d0712cd051f6fcd28c492cd980f2ae848d203) drops that internal wrapper, documents the short-row and wide-row cases, and checks exact byte offsets in the existing VM and peer tests.

3. **Correct the LDS bound in the comment.** [tensor_dma.h:553](https://github.com/ROCm/rocm-systems/blob/2043850b685173abf09a04ad41191e2449035e22/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/isa/arch/amdgpu/shared/tensor_dma.h#L553) still says the emulator rounds to 256 bytes and may drop bytes hardware owns. [Dispatch](https://github.com/ROCm/rocm-systems/blob/2043850b685173abf09a04ad41191e2449035e22/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/spi.h#L248) uses [the 2,048-byte CDNA5 granule](https://github.com/ROCm/rocm-systems/blob/2043850b685173abf09a04ad41191e2449035e22/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/lds.h#L43) already. [`b3c0f44f444`](https://github.com/newling/rocm-systems/commit/b3c0f44f44436eb30381aba115cbc2223b53a819) updates the explanation only.

4. **Minor source cleanup.** [`28a4293f788`](https://github.com/newling/rocm-systems/commit/28a4293f7881eaaddef77b0fcc884274b95195af) adds direct standard headers where the changed code relies on transitive includes, e.g. `<span>` for [memory_pipeline.cpp](https://github.com/ROCm/rocm-systems/blob/2043850b685173abf09a04ad41191e2449035e22/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/memory_pipeline.cpp#L2133), and follows the [type convention](https://github.com/ROCm/rocm-systems/blob/2043850b685173abf09a04ad41191e2449035e22/emulation/rocjitsu/docs/style.md#L6) for [LocalSlot](https://github.com/ROCm/rocm-systems/blob/2043850b685173abf09a04ad41191e2449035e22/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/kmd/linux/gpu_alias_ingress.h#L292) and [BackingReadLocks](https://github.com/ROCm/rocm-systems/blob/2043850b685173abf09a04ad41191e2449035e22/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/legacy_address_space.h#L3164).

## Commentary

**How much does the extra locking machinery buy?** The [row lease](https://github.com/ROCm/rocm-systems/blob/2043850b685173abf09a04ad41191e2449035e22/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/legacy_address_space.h#L2035) lets a reader publish its region once and check each backing stripe as it goes. A conflicting writer closes that region on its stripe and waits for the relevant readers. Split transactions still use the ordered locks. This saves work even for one reader. In an isolated, hot 8 KiB VM copy (eight 1 KiB rows, 2 KiB stride), median wall time per copy was **2.67 µs with separate reads, 1.00 µs batched with ordinary locks, 0.51 µs with the lease**. I’d keep the distinction between that result and any end-to-end claim.

**Where did the attention time go?** With the single-plane change, all 20,480 loads used one 2 KiB batch apiece instead of zero batches. In ten balanced one-worker rounds, kernel time fell in every round, median **9.8%** (range 3.0–11.8%). Keeping the compact representation but declining wide batches still saved **8.6%** in the median, also 10/10. That points to eliminating the element walk and its storage as the main opportunity here. I couldn’t isolate a reliable kernel-level gain from the lease or direct LDS writeback alone.

**The PR itself versus the preceding two changes:** no clear result on this short kernel. It was faster in 3/8 fresh-process pairs with one worker and 3/6 with four. The median paired time changes were +3.2% and +1.5%, with large swings in both directions. This is not a reproduction of the PR’s pre-rebase, standalone 48-worker model measurement. A single attention kernel cannot establish what drove the reported 17.73% full-request reduction.

<details>
<summary>Attention workload and controls</summary>

[Corpus adapter at 970fb7cb6d94](https://github.com/ROCm/rocjitsu-test-corpus/blob/970fb7cb6d94f818a6dd65f9a928eeee26edce7a/corpus/benchmarks/triton/workloads.py#L453). Emulated gfx1250, BF16 causal attention, batch 1, sequence 512, 64 query heads, eight KV heads, head dimension 64, no sliding window. Release, AMD Clang 23, x86-64-v4, LTO off; Threadripper PRO 9995WX shared with other work, fixed affinity, variable clocks. Ordinary wait checks on, XCNT off, no plugins. I expected the 2D path to help when the descriptor could represent a whole tile, and the lease to matter most when several workers read the same backing.

- **B** = [#19061 at 3b35dde343b8](https://github.com/ROCm/rocm-systems/pull/19061) + [#19057 at c6a1ab8daef1](https://github.com/ROCm/rocm-systems/pull/19057), merged locally on their common parent.
- **P** = B + this PR. **D** = P with `try_complete_dense_lds_load` forced to decline.
- **H** = P with the single-plane condition from suggestion 1.
- **L** = H, but `read_backing_span` always uses `copy_backing_transactions` with ordinary locks. Writer code is unchanged.
- **C** = L, also declining rows wider than 256 bytes or with a destination gap. This is a control, not the parent revision.

P/D/H/L/C shared a binary within each experiment. One used startup switches, the other a switch between synchronized launches. B is a separate build. Separate untimed traces confirmed the selected paths: P hit the direct B128 load at least 131,072 times, D did not. H and L finished 20,480 batches of eight spans each; P and C finished none. The 2,048 tensor stores stayed on the element path. These controls can affect code layout; compare within experiments, not across them.

</details>

<details>
<summary>Individual attention timings and run order (ms)</summary>

Each line gives the round and actual run order; the timing **columns stay fixed**. No trimming. Values are launch plus synchronization, rounded for display; ratios use the original nanoseconds.

One process, one simulator worker. Round 0 warmed each mode once and is excluded. Two shuffled blocks put every mode in each position once per block. One launch per cell; every launch was poisoned beforehand and checked against the CPU reference afterward.

```text
 # order        P        D        H        L        C
 0 PDHLC  967.115  958.343  865.838  883.196  907.886
 1 LCHDP  985.040  982.682  887.668  886.607  906.347
 2 PHDLC 1035.248 1031.517  914.981  940.748  941.635
 3 DPCHL 1038.922 1038.495  916.602  878.766  956.676
 4 CDLPH 1043.563 1002.792  937.563  985.234  921.128
 5 HLPCD 1035.954 1052.695  924.002  929.244  956.159
 6 LCPDH 1114.009 1121.060 1004.682  980.462  978.315
 7 HPDLC 1107.098 1137.872 1074.069  960.124  927.767
 8 PLHCD  993.474 1027.662  947.094  922.574  942.867
 9 DHCPL 1032.523 1039.698  931.706  928.338  947.913
10 CDLHP 1091.011 1085.517  988.964  983.052  931.902
```

Separate processes: one warmup, two timed launches per cell, final output checked. A cell is two **individual times**, not a range. I compared the arithmetic means within each round. Each of B and P ran first equally often in the two-way comparison. In the six-way comparison each mode ran in each position once.

```text
One worker
# order B P
1 BP 1086.00/1110.64 1094.78/1147.13
2 PB 1120.28/1166.22 1769.46/1810.42
3 PB 1106.18/1112.76 1073.56/1086.01
4 BP 1064.12/1092.30 1977.41/1919.40
5 PB 1154.36/1143.20 1110.28/1104.56
6 BP 1081.90/1108.83 1175.05/1318.39
7 BP 1160.43/1159.02 1024.30/979.09
8 PB 1079.11/1065.66 1028.23/1211.13

Four workers
# order B P D H L C
1 BPCDLH 516.85/519.21 379.18/379.06 415.09/390.49 763.58/821.83 703.77/511.36 354.15/359.40
2 HLDCPB 525.74/577.80 528.41/472.71 466.20/521.40 349.83/352.19 344.17/392.04 449.58/451.91
3 DHPLBC 543.42/542.73 577.03/658.58 395.01/465.99 447.25/453.20 407.00/407.73 386.10/383.75
4 CBLPHD 476.37/460.96 496.91/487.39 440.75/408.31 364.29/336.17 398.08/415.49 412.93/403.67
5 LCHBDP 375.64/374.35 361.24/373.00 388.11/398.50 328.37/335.00 338.37/357.50 341.91/331.87
6 PDBHCL 368.65/376.07 409.22/416.87 370.85/368.23 344.25/334.33 315.05/325.75 336.31/333.10
```

</details>

<details>
<summary>VM copy controls, individual timings and run order</summary>

Same combined sources, no counters. Every reader pinned its own VM snapshot and repeatedly fetched the same 8 KiB into a private buffer from page-aligned, driver-sealed local memory with host mapping observation enabled. One or four CPU cores, synchronized start, 128 warmup copies and 12,000 measured copies per reader per cell. Final bytes compared with the source in every worker. No competing writer. This measures a hot VM read, not tensor instruction issue or a model.

Here **C** makes 32 separate 256-byte `try_read_contiguous` calls, **L** submits the tile via `try_read_strided` using the ordinary transaction locks, and **P** uses that same batch with the new lease. For short rows the parent could already batch, so I only compared L and P. These are read-side controls: the timing includes each path’s copying, address lookup and synchronization, not just lock instructions.

| Source layout | Readers | Median paired L vs C | Median paired P vs L | P faster than L |
|---|---:|---:|---:|---:|
| 1 × 8,192 B | 1 | −63.2% | −49.4% | 12/12 |
| 1 × 8,192 B | 4 | −60.0% | −47.9% | 11/12 |
| 8 × 1,024 B, stride 2,048 | 1 | −62.7% | −48.8% | 12/12 |
| 8 × 1,024 B, stride 2,048 | 4 | −62.9% | −43.8% | 12/12 |
| 64 × 128 B, stride 256 | 1 | — | −47.6% | 12/12 |
| 64 × 128 B, stride 256 | 4 | — | −35.2% | 12/12 |

Wall time in **ms per full run** (all readers), not a single copy. Columns follow the table above. Prefix gives actual order, values always C/L/P or L/P. Shapes and reader counts were shuffled within each round; all mode orders represented equally for each column.

```text
 # 8192-1                  8192-4                  1024-1                  1024-4                  128-1             128-4
 1 PCL:28.749/10.848/5.310 LPC:38.122/12.155/5.627 CLP:28.868/10.643/5.645 CLP:30.299/12.374/11.480 PL:14.556/7.453 LP:16.870/11.704
 2 LPC:29.407/10.795/5.524 PLC:38.348/23.013/5.874 CPL:30.214/11.418/5.808 PLC:33.604/13.460/9.947 PL:14.781/7.347 PL:15.579/13.773
 3 CPL:30.260/11.442/5.805 CLP:58.204/22.634/9.078 PCL:30.926/11.490/5.893 CPL:61.717/19.025/10.258 LP:14.378/7.532 LP:38.340/13.505
 4 LCP:32.396/12.068/6.039 LCP:39.664/16.344/6.378 PLC:31.932/11.949/6.113 LPC:33.758/19.550/6.497 PL:15.416/8.250 PL:22.063/12.404
 5 CLP:32.487/11.779/6.042 PCL:37.150/15.625/10.862 LPC:32.231/12.142/6.109 PCL:34.278/17.641/9.991 LP:15.316/8.015 LP:24.859/9.050
 6 PLC:32.649/11.887/6.000 CPL:50.506/17.300/12.639 LCP:31.910/11.902/6.055 LCP:51.166/13.140/6.630 LP:15.306/8.052 PL:22.065/8.445
 7 LCP:32.413/11.875/6.054 PLC:34.754/16.444/9.274 PCL:32.419/12.300/6.181 LPC:42.427/13.963/6.465 PL:15.551/8.110 PL:17.939/12.952
 8 PLC:31.767/11.718/6.002 PCL:39.079/12.743/12.836 CPL:34.275/12.686/6.247 CPL:48.333/16.270/9.432 LP:15.439/8.108 LP:16.610/14.242
 9 CPL:32.605/12.317/5.999 CPL:34.744/20.109/6.596 LCP:33.437/12.401/6.726 CLP:36.837/13.092/6.417 LP:15.642/8.158 LP:17.642/13.118
10 CLP:32.488/11.923/5.893 LPC:68.234/13.483/12.308 CLP:33.481/12.464/6.396 PLC:34.741/19.639/11.947 PL:16.153/8.519 PL:18.384/16.768
11 PCL:32.323/11.839/6.014 LCP:39.105/12.953/9.277 PLC:31.851/12.044/6.238 LCP:60.385/13.078/7.302 LP:15.676/12.240 LP:29.031/17.477
12 LPC:32.184/17.832/7.850 CLP:33.325/24.912/11.929 LPC:32.177/11.921/6.153 PCL:50.766/19.599/12.518 PL:15.434/8.209 PL:28.605/13.671
```

</details>
