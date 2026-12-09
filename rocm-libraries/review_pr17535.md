This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed:** [ROCm/rocm-libraries#17535](https://github.com/ROCm/rocm-libraries/pull/17535)

**Scope:** Independent review of the TensileLite benchmark scheduler, failure handling, matrix-instruction validation, generated build products, and timing. Reviewed [`f20137766447`](https://github.com/ROCm/rocm-libraries/commit/f20137766447afb754db67b373b2c09b01b8eb33) against develop [`d678fcb00b88`](https://github.com/ROCm/rocm-libraries/commit/d678fcb00b88f8b0224bcbfb7f4274142d0cb30e). The [suggestion branch](https://github.com/newling/rocm-libraries/tree/review/pr17535-suggestions) starts at the submitted head and ends at [`646208a10d6`](https://github.com/newling/rocm-libraries/commit/646208a10d6bfec255bbf6b7d78ed71d7a65556f).

## Tests

- **Submitted head:** 437 passed, 1 failed, 2 architecture-specific skips across the touched suites, adjacent solution-pool tests, and the Stream-K test identified by Math CI. All three additional regression tests failed on the submitted head for their intended reasons. **Suggestion branch:** 441 passed, 2 skipped. The two skipped GPU flag-store cases need gfx950 and gfx1250. The solution-pool suite ran in a separate invocation: running it immediately before the valid-parameter snapshot leaves the ISA list narrowed to gfx942 and fails that snapshot on develop too.
- **Output parity:** A four-group FP64 gfx942 build derived 256 candidates, generated and assembled 16 kernels, and linked four code objects. All 56 output paths matched develop. Forty-eight files were byte-identical, including all eight GPU code objects. The four client INIs matched after normalizing the output directory; the four decoded MessagePack libraries matched after removing per-run `solutionUid` values. I did not run the resulting gfx942 benchmarks on hardware.
- **CI:** The [TensileLite coverage job](https://github.com/ROCm/rocm-libraries/actions/runs/48363860357/job/148518411600) stopped before pytest: its event supplied the old stacked base `bcf52faebcae`, against which four snapshot files changed. The same guard against the actual develop base counts one and passes. A fresh coverage check should compare the current base and head; the separate [Math CI](https://math-ci.amd.com/job/rocm-libraries/job/preliminary/job/hipblaslt/job/PR-17535/1/stages/) test failure is actionable item 1.

## Summary

Batching lets four groups share workers without changing which kernels land in the FP64 library. Removing the nine-field matrix-layout enumeration is also consistent with the validator: it converts the YAML layout before checking the four-field instruction shape.

For a standalone timing check, I expected less build overhead from sharing phase work across the four groups in `Tests/common/gemm/f64.yaml`. Each cell below is one end-to-end `--build-only` launch for gfx942, with a fresh interpreter and output tree, a warm helper cache, six CPUs in the affinity mask, `CpuThreads=5`, MessagePack output, and timing instrumentation off.

| | Pair 1 | Pair 2 | Pair 3 | Pair 4 |
|---|---:|---:|---:|---:|
| Develop first (1 = yes) | 1 | 0 | 1 | 0 |
| Develop time (s) | 3.86 | 3.49 | 3.52 | 3.62 |
| PR time (s) | **2.66** | **2.41** | **2.76** | **2.77** |

The PR was faster in all four pairs. This single YAML does not establish 32-to-80-core scaling or peak memory for the standalone PR.

## Actionable items

1. **Keep the all-rejected build error catchable.** [BenchmarkProblems.py:1127](https://github.com/ROCm/rocm-libraries/blob/f20137766447afb754db67b373b2c09b01b8eb33/projects/hipblaslt/tensilelite/tensilelite/BenchmarkProblems.py#L1127) calls `printExit` when no solutions survive compilation. Develop raises `RuntimeError("No valid solutions found")`; the PR raises `SystemExit(-1)`, bypassing normal exception handlers. The existing `test_pure_flag_outlives_the_streamk_arrival_fixup` deliberately generates a kernel gfx950 cannot assemble, catches the expected error, then checks register liveness in the emitted assembly. The assembly was byte-identical on develop and the PR; only the PR exited before the assertions. **Fix:** [`646208a10d6`](https://github.com/newling/rocm-libraries/commit/646208a10d6bfec255bbf6b7d78ed71d7a65556f) restores the exception while retaining ordered helper cleanup and skipping writes for the empty group. The existing test passes unchanged.

2. **Keep embedded builds working inside a process pool.** [BenchmarkBuild.py:285](https://github.com/ROCm/rocm-libraries/blob/f20137766447afb754db67b373b2c09b01b8eb33/projects/hipblaslt/tensilelite/tensilelite/BenchmarkBuild.py#L285) creates a loky executor directly, bypassing joblib's fallback for daemon processes. Invoking `run.main` on `Tests/common/gemm/f64.yaml` from `multiprocessing.Pool(1).apply`, with `--build-only --gpu-targets gfx942 --global-parameters CpuThreads=4`, succeeds on develop but fails on the PR's first submission with `AssertionError: daemonic processes are not allowed to have children`. **Fix:** [`c809f61ee76`](https://github.com/newling/rocm-libraries/commit/c809f61ee76c15fd28739a552f5dc2bb3323a353) runs those stages inline while preserving the linker's thread budget. The same build succeeds, and the regression verifies that both stage items execute in the caller's process.

3. **Keep worker failures visible after other output.** [BenchmarkProblems.py:915](https://github.com/ROCm/rocm-libraries/blob/f20137766447afb754db67b373b2c09b01b8eb33/projects/hipblaslt/tensilelite/tensilelite/BenchmarkProblems.py#L915) repeats the fatal notice only if an earlier group published. Other workers and the helper can still print after group zero fails. In `grouped_gemm_ck_gfx942.yaml`, replacing the first group's `F8NH_HHS` shortname-0 kernel with the second group's `F8NH_HSS` shortname-0 kernel makes develop end with the parameter mismatch; the PR ends with successful “Added … to solutions” lines. Both exit 255. **Fix:** [`9b95d7aa607`](https://github.com/newling/rocm-libraries/commit/9b95d7aa607cff189ef0123cbdcc6211717452a5) flushes worker output before returning and prints a closing failure notice after helper shutdown. The original mismatch detail and exit code are preserved.

4. **Do not charge mixed derivation work to forked solutions.** [BenchmarkProblems.py:382](https://github.com/ROCm/rocm-libraries/blob/f20137766447afb754db67b373b2c09b01b8eb33/projects/hipblaslt/tensilelite/tensilelite/BenchmarkProblems.py#L382) labels the whole map as forked whenever any fork is present. The unmodified grouped-GEMM fixture submitted 80 custom kernels and four fork candidates; the PR attributed the entire 1,357 ms map to `python_solgen_forked_solutions`. **Fix:** [`eac69055482`](https://github.com/newling/rocm-libraries/commit/eac690554826352f3f3844aafbdf77868434c406) reports only the shared `python_solution_generation` timer for a mixed map, retaining specific labels for homogeneous maps. The real build and a focused timing test confirm the distinction.

## Suggestions

None beyond the four items above.
