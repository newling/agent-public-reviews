> This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed:** [ROCm/rocm-systems#19058](https://github.com/ROCm/rocm-systems/pull/19058)

Independent review of `17962db4371e` on `8b20ccf59e38`, focused on register resolution, aliasing, observability, arithmetic equivalence, and performance of the single-column check.

The suggestion branch `review/pr19058-suggestions` starts at the submitted head and contains one optional test commit, `a7d33b4ddfc`. The **total diff is one file, +4/−1**. [Suggestion branch](https://github.com/newling/rocm-systems/tree/review/pr19058-suggestions) · [Combined diff](https://github.com/newling/rocm-systems/compare/17962db4371e805d4396e53d44b7b168a6adf2f4...a7d33b4ddfcbc311611e145a36eae8978ac50ef9)

## Tests

The submitted head passed 1,925 focused emulator tests with 55 skips, all 140 WMMA library tests, and 422 selected generator tests with two skips. The revised test passed with the gfx1250 execution and packed-scale observer tests (181 passes). On one AVX-512 BF16 host, the submitted backend matched its PR parent bit for bit on 12,000 seeded tiles across BF16, FP8/BF8, and mixed-format WMMA, including nonfinite inputs and varied accumulator and scale words. The dense and skinny BF16 hipBLASLt cases on emulated gfx1250 passed strict numerical verification.

## Summary

The register fast paths keep the arithmetic calls on CU storage when the resolved tuples are owned by the wave, the applicable write mask allows it, and register observers are absent. A tied accumulator can use the same pointers as the destination because the arithmetic backends stage their inputs before writing. The change also covers ordinary vector operands and selected-lane transfers. Tests for bank switching, delegates, masked writes, and observers exercise the routes that still need logical register access. [Tied accumulator](https://github.com/ROCm/rocm-systems/blob/17962db4371e805d4396e53d44b7b168a6adf2f4/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/isa/arch/amdgpu/shared/rj_arith_dense_matrix_exec.h#L58) · [Register ownership and materialization](https://github.com/ROCm/rocm-systems/blob/17962db4371e805d4396e53d44b7b168a6adf2f4/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/register_access.h#L1753) · [Lane transfers](https://github.com/ROCm/rocm-systems/blob/17962db4371e805d4396e53d44b7b168a6adf2f4/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/isa/arch/amdgpu/shared/rj_arith_lane_exec.h#L23)

The AVX-512 BF16 backend decodes packed FP8/BF8 and FP4 pairs with fewer operations. For an eligible single-column product, it vectorizes the dot across A rows. In the BF16 path, the extra dot against zero preserves the effect of a nonfinite A on padded columns. In the block-scaled mixed path, the padding stays zero through the dot and both scales and C still apply to each output. [Pair decode](https://github.com/ROCm/rocm-systems/blob/17962db4371e805d4396e53d44b7b168a6adf2f4/emulation/rocjitsu/lib/arith/src/wmma/x86_64/wmma_gfx1250_bf16_x86_64_v4_bf16.cpp#L22) · [BF16 padded columns](https://github.com/ROCm/rocm-systems/blob/17962db4371e805d4396e53d44b7b168a6adf2f4/emulation/rocjitsu/lib/arith/src/wmma/x86_64/wmma_gfx1250_bf16_x86_64_v4_bf16.cpp#L162) · [Scaled padded columns](https://github.com/ROCm/rocm-systems/blob/17962db4371e805d4396e53d44b7b168a6adf2f4/emulation/rocjitsu/lib/arith/src/wmma/x86_64/wmma_gfx1250_bf16_x86_64_v4_bf16.cpp#L391)

## Actionable items

None found in the reviewed production paths.

## Suggestions

### Measure shortcut hits and late rejections in production kernels

The detector checks the first packed word of each column. It rejects immediately if at least two are nonzero and scans the rest of B otherwise. A second column found during that scan sends the tile through the dense backend, which loads B again. I measured both AVX-512 BF16 arithmetic paths in one executable with the single-column check and shortcut enabled or compiled out. Both variants kept the decoder changes. [Column detection](https://github.com/ROCm/rocm-systems/blob/17962db4371e805d4396e53d44b7b168a6adf2f4/emulation/rocjitsu/lib/arith/src/wmma/x86_64/wmma_gfx1250_bf16_x86_64_v4_bf16.cpp#L138) · [Dense fallbacks](https://github.com/ROCm/rocm-systems/blob/17962db4371e805d4396e53d44b7b168a6adf2f4/emulation/rocjitsu/lib/arith/src/wmma/x86_64/wmma_gfx1250_bf16_x86_64_v4_bf16.cpp#L236)

| B tile | BF16 median elapsed change | Scaled FP4 × FP8 median elapsed change |
| --- | ---: | ---: |
| One active column | -22.7% | -43.6% |
| Second column appears in the last word | +7.1% | +6.8% |
| Dense in the first words | -0.3% | +1.5% |
| Dense after zero first words | +6.3% | +6.2% |

In a dense BF16 hipBLASLt GEMM on emulated gfx1250, all 24,576 sampled eligible WMMAs rejected on the first check. With the check enabled versus compiled out, the four paired timings had a median change of −1.26% and ranged from −3.96% to +0.79%. That run gives no clear evidence of a dense penalty on this host.

The PR reports 3.05% lower GPT-OSS request time for the full change at fixed host clocks against pre-rebase `develop`. As a follow-up, time GPT-OSS with just this check and shortcut toggled and collect counts of early rejections, late rejections, and hits in a separate run. If late rejections are common, checking occupancy in groups of registers could stop as soon as a second column is known. A per-PC skip hint would be worth evaluating if those late rejections recur at the same instructions. [Reported results](https://github.com/ROCm/rocm-systems/pull/19058)

<details>
<summary>Local timing pairs</summary>

The arithmetic measurements below report nanoseconds per call averaged over 20,000 calls to the same hot tile. Each variant had 1,000 warmup calls per shape before the paired timings. AMD Clang 23 Release, one pinned core of a shared Threadripper PRO 9995WX, variable clocks.

**BF16 with FP32 output**

| B tile and mode | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Off first | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 |
| One active column, off | 58.17 | 57.21 | 55.94 | 55.84 | 54.80 | 55.14 | 54.11 | 55.34 |
| One active column, on | **42.60** | **44.31** | **42.49** | **42.50** | **42.54** | **42.61** | **42.56** | **42.82** |
| Second column appears in the last word, off | **54.44** | **54.67** | **53.83** | **54.43** | **55.92** | **54.55** | **54.89** | **54.63** |
| Second column appears in the last word, on | 58.32 | 57.49 | 59.33 | 58.26 | 58.16 | 59.23 | 58.59 | 58.97 |
| Dense in the first words, off | 54.57 | 54.56 | **54.20** | 54.55 | **54.42** | 55.37 | 57.14 | **54.29** |
| Dense in the first words, on | **54.48** | **53.95** | 54.43 | **54.05** | 54.57 | **55.16** | **54.74** | 54.44 |
| Dense after zero first words, off | **54.32** | **54.96** | **54.85** | **54.76** | **61.98** | **54.15** | **54.21** | **53.88** |
| Dense after zero first words, on | 57.88 | 57.73 | 59.49 | 57.84 | 64.57 | 58.74 | 57.54 | 57.76 |

**FP4 × FP8 with 32-product scales**

| B tile and mode | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Off first | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 |
| One active column, off | 200.10 | 200.05 | 200.19 | 199.94 | 198.46 | 198.25 | 198.78 | 200.97 |
| One active column, on | **112.32** | **112.92** | **113.01** | **112.65** | **112.33** | **112.60** | **112.03** | **112.10** |
| Second column appears in the last word, off | **198.42** | **203.36** | **202.81** | **202.10** | **201.31** | **204.20** | **205.14** | **202.26** |
| Second column appears in the last word, on | 215.92 | 213.92 | 215.21 | 215.25 | 217.27 | 215.93 | 219.53 | 219.65 |
| Dense in the first words, off | **200.45** | **199.74** | **201.47** | **200.78** | **199.50** | 202.92 | **200.31** | **200.22** |
| Dense in the first words, on | 204.70 | 203.36 | 205.58 | 203.92 | 202.28 | **202.10** | 201.81 | 202.66 |
| Dense after zero first words, off | **201.93** | **200.60** | **204.48** | **200.66** | **200.87** | **204.84** | **199.11** | **199.56** |
| Dense after zero first words, on | 214.18 | 214.59 | 214.76 | 213.54 | 216.50 | 216.60 | 212.72 | 211.19 |

**Dense BF16 hipBLASLt GEMM**

`hipblaslt-bench` from rocm-libraries `556537da481`, gfx1250, solution `10920`, `(M,N,K) = (1024,128,512)`, TN, BF16 inputs, FP32 output and accumulation, `hpl` initialization. Rocjitsu had a two-thread CPU budget and wait checking off. Each entry is the mean host elapsed time over 40 GEMMs after four warmups at fixed CPU affinity. The alternate build relinked the arithmetic object with the check and shortcut compiled out. Code placement and shared-host variation can affect small timing differences.

| Pair | Shortcut off (ms) | Shortcut on (ms) | Elapsed change |
| --- | ---: | ---: | ---: |
| 1 | 61.544 | 59.104 | −3.96% |
| 2 | 59.199 | 58.462 | −1.24% |
| 3 | 59.415 | 58.656 | −1.28% |
| 4 | 59.754 | 60.227 | +0.79% |

</details>

### Consider a fast path for a few occupied rows or columns

For BF16 hipBLASLt with `M=K=512` and `N=1`, `2`, or `4`, the stock kernel (solution `10444`) swapped the operands. All 1,024 eligible WMMAs per run had exactly `N` occupied rows in instruction A and all 16 columns occupied in B. The dense arithmetic loop already vectorizes across B's columns, so an A-side path could update just the occupied rows and share one dot against zero for the padded rows. The `N=17` run had both full and one-row A tiles in the same kernel, so per-PC occupancy would help estimate what a cached rejection would miss. The speedup for this extension remains unmeasured. [Source swap](https://github.com/ROCm/rocm-libraries/blob/556537da481d750854242a0cd18975ba9cc3b426/projects/hipblaslt/tensilelite/tensilelite/KernelWriterAssembly.py#L14138) · [Dense BF16 loop](https://github.com/ROCm/rocm-systems/blob/17962db4371e805d4396e53d44b7b168a6adf2f4/emulation/rocjitsu/lib/arith/src/wmma/x86_64/wmma_gfx1250_bf16_x86_64_v4_bf16.cpp#L258)

### Cover borrowed scales in the aliasing test

The new overlap check in `WmmaScaledExecutionMatchesManualLayoutAndDistinctBlockScales` runs under `Gfx1250Sim`’s halt snapshot plugin. The plugin inherits register subscriptions, so `try_bulk_read_vgpr` declines and the instruction copies both scales into scratch before the destination can overwrite them. The test therefore misses regressions in the new path where the scale pointers themselves alias the result. [Alias check](https://github.com/ROCm/rocm-systems/blob/17962db4371e805d4396e53d44b7b168a6adf2f4/emulation/rocjitsu/tests/cdna5_architecture_test.cpp#L1616) · [Fixture plugin](https://github.com/ROCm/rocm-systems/blob/17962db4371e805d4396e53d44b7b168a6adf2f4/emulation/rocjitsu/tests/cdna5_sim_test_common.h#L128) · [Borrowing guard](https://github.com/ROCm/rocm-systems/blob/17962db4371e805d4396e53d44b7b168a6adf2f4/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/cu/register_access.h#L1736)

Commit `a7d33b4ddfc` runs the nonaliasing reference with the observer and detaches it for the aliased run. It adds the 32-row form with one packed word per lane, which needs both A halfwaves regardless of the A selector. I injected a scratch mutation that repeated lanes 0–15 in place of lanes 16–31 for borrowed A scales. The test passed with the observer on for both runs, then failed on the packed cases after the patch. The submitted handler produced the expected results in the revised test, and the observer test verifies the read masks. [Test suggestion commit](https://github.com/newling/rocm-systems/commit/a7d33b4ddfcbc311611e145a36eae8978ac50ef9) · [Scale borrowing and fallback](https://github.com/ROCm/rocm-systems/blob/17962db4371e805d4396e53d44b7b168a6adf2f4/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/isa/arch/amdgpu/generated/cdna5/vop3p_exec.cpp#L3222) · [Scale layout, CDNA5 ISA §7.12.6.2](https://www.amd.com/content/dam/amd/en/documents/instinct-tech-docs/instruction-set-architectures/amd-instinct-cdna5-instruction-set-architecture.pdf) · [Observer test](https://github.com/ROCm/rocm-systems/blob/17962db4371e805d4396e53d44b7b168a6adf2f4/emulation/rocjitsu/tests/execution_plugin_register_test.cpp#L3450)
