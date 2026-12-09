> This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed:** [ROCm/rocm-libraries#13304](https://github.com/ROCm/rocm-libraries/pull/13304)

**Reviewed head:** `78c91711ecff902674635455895e514351f35362` (`<pr-head-ref>`), merged from `develop` at `e95d0606f0b998234cb031a8407d8c77c44e7b52`. The diff reviewed is `e95d060..78c9171` (3 added files, 5,433 insertions).

**Review scope:** Independent review of all 3 added files under `projects/hipblaslt/tensilelite/scripts/`, with emphasis on CI runtime cost, test value, redundancy, and redundant parameter-grid testing. Existing PR review threads and comments were not read. CI logs from the submitted head and local CPU-only executions of `Tensile` and `kernel_count_validator.py` were inspected.

**Suggestion branch:** Based on `78c91711ecf`. [review/pr13304-suggestions](https://github.com/newling/rocm-libraries/tree/review/pr13304-suggestions)

| Commit | Item |
| --- | --- |
| [`adb992c2c76`](https://github.com/newling/rocm-libraries/commit/adb992c2c767094262e4bb969ca1f1e1b14502cb) | Tensile failures, missing solution counts, and empty inputs silently pass |
| [`1daba4f9a7f`](https://github.com/newling/rocm-libraries/commit/1daba4f9a7f7484dde2f7185f017ea8d802aa343) | Parallel execution collides on duplicate YAML stems and oversubscribes CPU and memory pools |
| [`0430ed93fbd`](https://github.com/newling/rocm-libraries/commit/0430ed93fbd677485764ceb7f419ae1bdb9364ed) | `--validate`, `--run-and-update`, `--arch` filtering, and the default `--yaml-dir` are broken |

## Tests

On the submitted head (`78c91711ecf`):

- **CI:** Nothing in `.github/workflows/`, `tox.ini`, `test_categories.yaml`, or Math CI invokes `kernel_count_validator.py`, so the PR currently adds `0 s` to CI. The failing TensileLite CI jobs (`TensileLite coverage / Linux`, `Test tensilelite (gfx94X-dcgpu)`, Math CI `preliminary(hipblaslt)` and `tensilelite-unit-codecov(hipblaslt)`) all fail on two unrelated characterization snapshot tests (`test_solution_class_char.py::test_solution_construction` and `test_mapping_interface`) from the 2026-11-26 merge base. `therock-pr-bot` fails because the description has a bare JIRA URL instead of a `JIRA ID:` prefix.
- **Local end-to-end runs (`kernel_count_validator.py` / `Tensile --gpu-targets gfx950 --cpu-only --build-only`, CPU-pinned with `taskset` and `nice -n 15`):** Tested 9 baselined YAMLs spanning 1 to 22,880 solutions (`49,018` / `115,551` solutions, 42.4% of the suite), with `TimingInstrumentation=True` on 4 large configs (`bf16_tn`, `spmm_f16_sb`, `cgemm`, `dtl`). All 9 succeeded with `rc=0`; `bf16_tn` took 47.56–49.53 s on 8 cores (3 runs: 47.56 s, 48.39 s, 49.53 s), `fp16_tn` took 100.64 s on 8 cores, `spmm_f16_sb` took 149.51 s on 8 cores, `cgemm` took 180.94 s on 16 cores, and `dtl` took 222.53 s on 16 cores.
- **Local in-process `SolutionStructs`-only audit (all 181 selected gfx950 YAMLs):** Completed in **62.43 s** wall time on 8 cores (`374.8` core-seconds; 69.97 s including YAML discovery), 181/181 succeeded with 0 errors (`837` steps, `363,914` attempted / `115,551` actual solutions). Against `kernel_count_baseline_gfx950.json`, 170 YAMLs matched and **11 YAMLs were `[MISSING]`**, so `--run-and-verify` fails (exit 1) on the PR's own head.
- **Unit tests:** The PR includes no tests for `kernel_count_validator.py`. All 10 new regression tests in `tensilelite/Tests/unit/test_kernel_count_validator.py` fail on the submitted head (before each corresponding fix).

On the suggestion branch (`0430ed93fbd`):

- All 10 tests in `tensilelite/Tests/unit/test_kernel_count_validator.py` pass both standalone (`pytest --noconftest`, 0.17 s) and under the repository's `-m unit` conftest with `rocisa` (0.15 s).
- End-to-end smoke check (`scripts/kernel_count_validator.py --run-and-verify --yaml tensilelite/Tests/common/gemm/fp32_nt.yaml --arch gfx950`) passes (`1` solution).
- `git diff --check` and `scripts/check_no_absolute_imports.py` pass.

**Validation limits:** Full-suite `--cpu-only --build-only` wall time across all 181 YAMLs is extrapolated from the 9 measured YAMLs (which cover 42.4% of all solutions) rather than running all 181 end-to-end builds locally. The `SolutionStructs`-only timing (62.43 s) is measured directly across all 181 YAMLs.

## Summary

The PR adds a standalone CLI script (`kernel_count_validator.py`), a 3,503-line baseline JSON (`kernel_count_baseline_gfx950.json` covering 170 YAMLs / 694 problems / 107,588 solutions), and usage documentation (`KERNEL_COUNT_VALIDATOR.md`). It is not wired into any CI workflow in this PR, and it adds no new TensileLite test YAMLs — it wraps existing `tensilelite/Tests/common` YAMLs to catch silent partial drops in accepted solution counts (`# Actual Solutions: X / Y`) that existing `Tests/common` CI misses unless all solutions drop to zero.

Detecting silent partial solution-count drops is a legitimate gap: `BenchmarkProblems.py` only aborts when a step reaches `0` valid solutions, and while `Tests/unit/characterization/` already pins many `SolutionStructs` and `KernelWriter` paths (`73.9%` of `Solution.py`, `87.4%` of `KernelWriter.py`, `92.6%` of `BenchmarkStructs.py`), it does not verify that every `Tests/common` config retains its full set of accepted solutions.

However, the current implementation has two major structural problems alongside several concrete defects:

1. **92–97% of runtime is wasted compiling kernels whose results are discarded.** `--run-and-verify` invokes `Tensile --cpu-only --build-only`, which runs `KernelWriter`, assembly, code-object linking, and single-threaded library serialization across `115,551` kernels (~4.5–8.5 core-hours, or ~35–60 minutes on 8 cores / ~15–25 minutes on a 25-core CI pod), then parses only the `# Actual Solutions: X / Y after SolutionStructs` line and deletes the output. Running `SolutionStructs` alone in-process checks all 181 YAMLs in **62.4 s** on 8 cores (~35–60× faster).
2. **The checked YAML set is heavily redundant and high-churn.** Four giant Cartesian-grid YAMLs (`cgemm`, `zgemm`, `dtl`, `bufferLoadStore0`) account for **60.7%** of all solutions (`70,091 / 115,551`), with 129×–180× pairwise grid redundancy, while 34 YAMLs (`172` steps) have `actual == 1` on every step where any drop already fails `Tests/common` with "0 valid solutions." Maintaining a single repo-wide JSON across all `Tests/common` configs already broke on this PR's own head (11 missing YAMLs from Oct 26 → Nov 26; 13 more added and 25 modified in the next 12 days to Dec 8).

## Actionable items

### Running full `--cpu-only --build-only` spends 92–97% of CI time on discarded kernel compilation

[`kernel_count_validator.py` L754-L775](https://github.com/ROCm/rocm-libraries/blob/78c91711ecff902674635455895e514351f35362/projects/hipblaslt/tensilelite/scripts/kernel_count_validator.py#L754-L775), [`kernel_count_validator.py` L374-L401](https://github.com/ROCm/rocm-libraries/blob/78c91711ecff902674635455895e514351f35362/projects/hipblaslt/tensilelite/scripts/kernel_count_validator.py#L374-L401)

The PR description states only that `-j 8` is "significantly faster than serial" and gives no runtime numbers. In practice, `--run-and-verify` invokes `Tensile --gpu-targets gfx950 --cpu-only --build-only` on every selected YAML. In `BenchmarkProblems.py` (`writeBenchmarkFiles`), `--build-only` still performs full `KernelWriter` emission, `amdclang++` assembly, code-object linking, and msgpack library serialization before skipping only the GPU benchmark client.

Local instrumented runs on `gfx950` (`TimingInstrumentation=True`, `taskset`-pinned, `nice -n 15`):

| YAML | Steps | Attempted | Actual (SS) | Actual (KW) | Cores | Total wall | `SolutionStructs` | Post-SS wasted | Core-ms / sol |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `gemm/fp32_nt.yaml` | 1 | 1 | 1 | 1 | 8 | 1.35 s | — | — | — |
| `benchmark_runs/fp32_tn.yaml` | 1 | 160 | 80 | 80 | 8 | 4.52 s | — | — | 452 |
| `gemm/ag.yaml` | 4 | 48 | 48 | 48 | 8 | 5.85 s | — | — | 975 |
| `gemm/bf16_tn_predict.yaml` | 1 | 832 | 416 | 416 | 8 | 8.39 s | — | — | 161 |
| `gemm/bf16_tn.yaml` | 1 | 4,096 | 2,048 | 2,048 | 8 | 47.56 s | 1.60 s (3.4%) | 44.94 s (96.6%) | 186 |
| `gemm/fp16_tn.yaml` | 3 | 8,272 | 4,176 | 4,116 | 8 | 100.64 s | — | — | 193 |
| `sparse/gfx950/spmm_f16_sb.yaml` | 8 | 20,778 | 4,080 | 3,516 | 8 | 149.51 s | 8.54 s (5.8%) | 139.82 s (94.2%) | 293 |
| `gemm/cgemm.yaml` | 9 | 55,296 | 22,880 | 21,448 | 16 | 180.94 s | 12.46 s (6.9%) | 167.16 s (93.1%) | 127 |
| `gemm/gfx950/dtl.yaml` | 26 | 54,864 | 15,289 | 14,434 | 16 | 222.53 s | 18.89 s (8.5%) | 203.03 s (91.5%) | 233 |

For `cgemm.yaml` (180.94 s on 16 cores), **107.31 s (59.7%)** was single-threaded `python_kernel_bench_postprocess` (library construction and msgpack write), which does not scale with core count; for `dtl.yaml` (222.53 s on 16 cores), `python_kernel_codegen` took 86.14 s and `python_kernel_bench_postprocess` took 75.83 s.

Across all 181 selected gfx950 YAMLs (`115,551` actual solutions), scaling by the measured 127–293 core-ms/solution range (median ~190 core-ms/solution, plus ~181 startups) gives **~4.5–8.5 core-hours** — roughly **35–60 minutes** on an 8-core runner or **15–25 minutes** on a 25-core TheRock pod (`KUBE_CPU_REQUEST=25`), duplicating the build work already performed by Math CI `preliminary` and TheRock `tensilelite-common`. By contrast, running TensileLite's `BenchmarkProcess` + `constructForkPermutations` + `_generateForkedSolutions` + `_generateCustomKernelSolutions` in-process across all 181 YAMLs took **62.43 s** on 8 cores (`374.8` core-seconds, **~35–60× faster**).

**Needed change:** Do not run full `--cpu-only --build-only` compilation just to read `after SolutionStructs`. Either invoke TensileLite's solution-generation path in-process (matching `tensilelite/Tests/unit/characterization/_codegen/config_harness.py`), or—if `KernelWriter` coverage is also required—stop before assembly and msgpack library writing and record both counts explicitly. Not implemented on the suggestion branch because choosing between `SolutionStructs`-only and `KernelWriter` coverage is an architectural decision (see Scope decisions).

### `parse_actual_counts_from_log` ignores `after KernelWriter`, contradicting the PR's stated goal

[`kernel_count_validator.py` L388-L395](https://github.com/ROCm/rocm-libraries/blob/78c91711ecff902674635455895e514351f35362/projects/hipblaslt/tensilelite/scripts/kernel_count_validator.py#L388-L395)

The PR description states that the tool catches regressions in `SolutionStructs.py` or `KernelWriter.py`. However, `parse_actual_counts_from_log` matches `# Actual Solutions: X / Y after SolutionStructs` first and only checks `after KernelWriter` if no `after SolutionStructs` line exists. Because `TensileBackend.run()` always emits `after SolutionStructs`, `after KernelWriter` is **never parsed**.

Local runs confirm that `KernelWriter` rejects solutions on real baselined YAMLs today, and every one of those rejections is invisible to the validator:

- `gemm/fp16_tn.yaml` step 1: `76 / 76 after SolutionStructs` → `16 / 76 after KernelWriter` (60 rejected)
- `sparse/gfx950/spmm_f16_sb.yaml` (7 of 8 steps): `4,080` → `3,516` (564 rejected)
- `gemm/cgemm.yaml` (9 of 9 steps): `22,880` → `21,448` (1,432 rejected)
- `gemm/gfx950/dtl.yaml` (10 of 26 steps): `15,289` → `14,434` (855 rejected)

If a change in `KernelWriter.py` rejected 4,095 of 4,096 solutions in `gemm/fp16_tn.yaml` step 0 (leaving 1 so Tensile still exits 0), `kernel_count_validator.py` would still report `[PASS]`.

**Needed change:** Either track both `after SolutionStructs` and `after KernelWriter` in the baseline schema and comparison logic, or drop the `KernelWriter.py` claim and avoid running `KernelWriter` altogether. Not implemented on the suggestion branch because it changes the baseline schema and ties directly to the runtime design choice above.

### Multi-`ProblemSizeGroup` YAMLs silently drop 124 of 837 steps (~7,963 solutions), and `sort_keys=True` scrambles problem labels

[`kernel_count_validator.py` L57](https://github.com/ROCm/rocm-libraries/blob/78c91711ecff902674635455895e514351f35362/projects/hipblaslt/tensilelite/scripts/kernel_count_validator.py#L57), [L225-L242](https://github.com/ROCm/rocm-libraries/blob/78c91711ecff902674635455895e514351f35362/projects/hipblaslt/tensilelite/scripts/kernel_count_validator.py#L225-L242), [L527-L535](https://github.com/ROCm/rocm-libraries/blob/78c91711ecff902674635455895e514351f35362/projects/hipblaslt/tensilelite/scripts/kernel_count_validator.py#L527-L535), [L795-L804](https://github.com/ROCm/rocm-libraries/blob/78c91711ecff902674635455895e514351f35362/projects/hipblaslt/tensilelite/scripts/kernel_count_validator.py#L795-L804), [`kernel_count_baseline_gfx950.json` L90-L120](https://github.com/ROCm/rocm-libraries/blob/78c91711ecff902674635455895e514351f35362/projects/hipblaslt/tensilelite/scripts/kernel_count_baseline_gfx950.json#L90-L120)

Three indexing bugs compound in baseline generation and verification:

1. **Multi-`ProblemSizeGroup` truncation:** Each `BenchmarkProblems` entry is `[ProblemType, SizeGroup0, SizeGroup1, ...]`, but `calculate_yaml_counts` inspects only `problem_group[1]`. Across the 181 selected YAMLs, 14 YAMLs (13 baselined) contain 32 multi-size-group entries. Because `_run_single_yaml` and `verify_from_log` iterate `for idx, pk in enumerate(problem_keys)` and silently ignore extra entries in `counts`, **124 of 837 Tensile steps (~7,963 actual solutions)** are never validated:
   - `gemm/gfx950/custom_mainloop_scheduling.yaml`: baseline has 9 keys vs 66 Tensile steps
   - `gemm/gfx950/custom_mainloop_scheduling_tf32.yaml`: 3 vs 22 steps
   - `gemm/gfx950/dtl.yaml`: 15 vs 26 steps (2,063 actual solutions unvalidated)
   - `gemm/gfx950/plr_zero.yaml`: 5 vs 17 steps (2,337 actual solutions unvalidated)
   - `gemm/gfx950/xfp32.yaml`: 4 vs 10 steps; `streamk/sk_sgemm_quick.yaml`: 4 vs 9 steps; plus 7 more YAMLs
2. **Lexicographic key scrambling:** `_save_baseline` writes JSON with `sort_keys=True`, ordering `problem_10_*` and `problem_100_*` ahead of `problem_1_*`. Both `update_baseline_from_log` and `_run_single_yaml` zip `list(arch_data.keys())` positionally against Tensile's numeric step output (`counts[idx]`). On all 5 baselined YAMLs with >10 problems (`bufferLoadStore0`, `agntab_coverage_gfx950`, `dtl`, `lds_tr`, `subtile_mxfp4`), step 1's counts were written into `problem_10_*` or `problem_100_*`:
   - In `gemm/bufferLoadStore0.yaml`, `problem_10_D_NT_Batched` stores `(1656, 6144)` (step 1, `C_NT_Batched`), whereas step 10 (`D_NT_Batched`) actually produces `(744, 6144)`.
   - In `gemm/gfx950/subtile_mxfp4.yaml` (130 problems), `problem_100_F4_TT_Batched_MX` stores step 1's `(16, 24)` instead of step 100's `(3, 3)`.
   Regressions are therefore attributed to the wrong problem index, data type, and transpose.
3. **`BenchmarkCommonParameters` forks missed:** `_calculate_fork_combinations` reads only `ForkParameters`, missing multi-value forks in `BenchmarkCommonParameters` (e.g. `WorkQueueStealing: [0, 1]` in `sk_dynamic_work_stealing.yaml`, `sk_hybrid_work_stealing.yaml`, and `sk_dynamic_contiguous.yaml`, predicting 4–5 instead of 8).

**Needed change:** Enumerate all `problem_group[1:]` size groups (or store step lists indexed numerically / zero-padded rather than lexicographically sorted dicts), fail when `len(counts) != len(problem_keys)` instead of silently truncating, and regenerate the baseline JSON. Not implemented on the suggestion branch because changing key order or step counts invalidates the shipped `kernel_count_baseline_gfx950.json`, which requires regeneration after settling the baseline scope.

### The shipped baseline JSON is already stale on the PR's own head

[`kernel_count_baseline_gfx950.json`](https://github.com/ROCm/rocm-libraries/blob/78c91711ecff902674635455895e514351f35362/projects/hipblaslt/tensilelite/scripts/kernel_count_baseline_gfx950.json)

`kernel_count_baseline_gfx950.json` was last updated on 2026-10-26 (170 entries), before the 2026-11-26 merge of `develop`. On the PR's own head (`78c91711ecf`), `run_and_verify` selects 181 YAMLs and fails with exit code 1 because **11 YAMLs are `[MISSING]`** (`comm/gfx950/a2a_gemm_loop.yaml`, `gemm/gfx950/mxfp4_fp8_scalar_scale_ab.yaml`, two `mxfp8_dual_period_*` YAMLs, four `subtile_mxfp4_*` YAMLs, two `grouped_gemm_many_groups*` YAMLs, and `streamk/gfx950/sk_dynamic_contiguous.yaml`). A twelfth entry (`gemm/gfx950/custom_xfp32.yaml`) only matches because `_find_baseline_key` falls back to matching the stale bare key `custom_xfp32.yaml` by filename.

Between the PR head (2026-11-26) and `origin/develop` (2026-12-08), **13 additional gfx950 YAMLs were added** and **25 existing gfx950 YAMLs were modified** (~4 new files per week). If this check is wired into CI as a monolithic JSON across all `Tests/common` configs, every PR that adds or edits a gfx950 YAML will fail CI and contend on the same 3,503-line JSON file.

**Needed change:** Decide whether to narrow the tracked set to a curated, low-churn subset (or colocate expected counts in tests/YAMLs), then regenerate and verify that `--run-and-verify` passes cleanly on the PR head before merge. Not implemented on the suggestion branch because curating or regenerating the baseline depends on the scope decision.

### Tensile failures, missing solution counts, and empty inputs silently pass

[`kernel_count_validator.py` L670-L673](https://github.com/ROCm/rocm-libraries/blob/78c91711ecff902674635455895e514351f35362/projects/hipblaslt/tensilelite/scripts/kernel_count_validator.py#L670-L673), [L775-L781](https://github.com/ROCm/rocm-libraries/blob/78c91711ecff902674635455895e514351f35362/projects/hipblaslt/tensilelite/scripts/kernel_count_validator.py#L775-L781), [L881-L883](https://github.com/ROCm/rocm-libraries/blob/78c91711ecff902674635455895e514351f35362/projects/hipblaslt/tensilelite/scripts/kernel_count_validator.py#L881-L883)

In `_run_single_yaml`, when Tensile exits non-zero without printing counts (for example, `ModuleNotFoundError: rocisa`, a syntax/import breakage in `SolutionStructs.py`, or a step aborting with `0 valid solutions`), lines 776–780 return `(yaml_path, True, "[SKIP] Tensile failed (rc=...)")`. In `run_and_verify`, `[SKIP]` increments `skipped_count` and exits `0`. Similarly:

- If Tensile emits `after SolutionStructs` for step 0 and then crashes in `KernelWriter` or step 1 (`rc != 0`), `_run_single_yaml` ignores `result.returncode` and can still report `[PASS]`.
- `run_and_verify` returns `True` when 0 valid YAMLs are found (L883), and `verify_from_logs_dir` returns `True` when 0 `.log` files are found (L672).

**Fix ([`adb992c2c76`](https://github.com/newling/rocm-libraries/commit/adb992c2c767094262e4bb969ca1f1e1b14502cb)):** `_run_single_yaml` now returns `(yaml_path, False, "[FAIL] ...")` whenever `result.returncode != 0` or no solution counts are parsed, and `run_and_verify` / `verify_from_logs_dir` return `False` on empty inputs. Five regression tests in `tensilelite/Tests/unit/test_kernel_count_validator.py` cover these paths.

### Parallel execution collides on duplicate YAML stems and oversubscribes CPU and memory pools

[`kernel_count_validator.py` L743](https://github.com/ROCm/rocm-libraries/blob/78c91711ecff902674635455895e514351f35362/projects/hipblaslt/tensilelite/scripts/kernel_count_validator.py#L743), [L749-L762](https://github.com/ROCm/rocm-libraries/blob/78c91711ecff902674635455895e514351f35362/projects/hipblaslt/tensilelite/scripts/kernel_count_validator.py#L749-L762), [L903-L909](https://github.com/ROCm/rocm-libraries/blob/78c91711ecff902674635455895e514351f35362/projects/hipblaslt/tensilelite/scripts/kernel_count_validator.py#L903-L909), [L1115](https://github.com/ROCm/rocm-libraries/blob/78c91711ecff902674635455895e514351f35362/projects/hipblaslt/tensilelite/scripts/kernel_count_validator.py#L1115)

Two concurrency hazards affect `-j > 1`:

1. **Shared `work_dir` race:** `run_and_verify` runs `_run_single_yaml` inside a `ThreadPoolExecutor`, where all threads share the same `os.getpid()`. Naming the scratch directory `work_{os.getpid()}_{yaml_path.stem}` causes threads processing same-stem YAMLs from different subdirectories to write to and `shutil.rmtree` the same directory concurrently. Nine pairs among the 181 selected YAMLs collide on stem (`bf16_gate_r`, `fp16_gate_r`, `fp32_tn`, `spmm_bf16`, `spmm_bf16_sb`, `spmm_i8bs`, `spmm_i8hs`, `spmm_vw_lg_one`, `spmm_vw_lg_one_sb`). The sequential script generated by `generate_run_script` (L1115) has the same basename collision.
2. **Unbounded nested worker pools:** `tensilelite/Common/Parallel.py` (`concurrentWorkerCount()`, L89–95) only detects concurrent Tensile processes via `PYTEST_XDIST_WORKER_COUNT`. Because `kernel_count_validator.py -j 8` does not set `PYTEST_XDIST_WORKER_COUNT` (or `CpuThreads`), each of the 8 concurrent Tensile subprocesses assumes it owns 100% of the runner's CPUs and 80% of the cgroup memory limit, multiplying peak CPU and memory demand by 8×.

**Fix ([`1daba4f9a7f`](https://github.com/newling/rocm-libraries/commit/1daba4f9a7f7484dde2f7185f017ea8d802aa343)):** `_run_single_yaml` now allocates a unique directory via `tempfile.mkdtemp(dir=work_base, ...)`, `generate_run_script` uses `${log_name%.log}`, and both `run_and_verify` and `generate_run_script` propagate `PYTEST_XDIST_WORKER_COUNT` when `parallel > 1` (preserving any caller-supplied value). Verified with a regression test covering duplicate-stem YAMLs under `parallel=2`.

### `--validate`, `--run-and-update`, `--arch` filtering, and the default `--yaml-dir` are broken

[`kernel_count_validator.py` L60-L84](https://github.com/ROCm/rocm-libraries/blob/78c91711ecff902674635455895e514351f35362/projects/hipblaslt/tensilelite/scripts/kernel_count_validator.py#L60-L84), [L289-L353](https://github.com/ROCm/rocm-libraries/blob/78c91711ecff902674635455895e514351f35362/projects/hipblaslt/tensilelite/scripts/kernel_count_validator.py#L289-L353), [L403-L455](https://github.com/ROCm/rocm-libraries/blob/78c91711ecff902674635455895e514351f35362/projects/hipblaslt/tensilelite/scripts/kernel_count_validator.py#L403-L455), [L1292-L1365](https://github.com/ROCm/rocm-libraries/blob/78c91711ecff902674635455895e514351f35362/projects/hipblaslt/tensilelite/scripts/kernel_count_validator.py#L1292-L1365), [L1474](https://github.com/ROCm/rocm-libraries/blob/78c91711ecff902674635455895e514351f35362/projects/hipblaslt/tensilelite/scripts/kernel_count_validator.py#L1474)

Four documented CLI paths fail at runtime:

1. **`--validate` crashes on the shipped baseline format:** `validate_tensile_log` compares `actual < baseline_entry[problem_key]` (L339), raising `TypeError: '<' not supported between instances of 'int' and 'dict'` on every entry in `kernel_count_baseline_gfx950.json`. It also matches baseline keys by bare filename only (colliding on the 9 duplicate stems) and runs a raw regex matching both `after SolutionStructs` and `after KernelWriter` lines into the same `matches` list.
2. **`--run-and-update` crashes with `TypeError`:** `run_tensile_and_get_actual` is annotated `-> List[int]` but returns `List[Tuple[int, int]]` from `parse_actual_counts_from_log`. `run_and_update_baseline` writes the tuple directly into `"actual"` and crashes at L1362 (`sum(actual_counts[:len(problem_keys)])`: `unsupported operand type(s) for +: 'int' and 'tuple'`).
3. **`--arch` is ignored for YAML filtering:** `KERNEL_COUNT_VALIDATOR.md` documents `--arch gfx942`, but `run_and_verify`, `generate_run_script`, `add_yaml_to_baseline`, `run_and_update_baseline`, and `calculate_yaml_counts` all hardcode `_is_gfx950_yaml()`.
4. **Stale default `--yaml-dir`:** L1474 defaults to `Tensile/Tests/common`, which does not exist (`tensilelite/Tests/common` is the real directory).

**Fix ([`0430ed93fbd`](https://github.com/newling/rocm-libraries/commit/0430ed93fbd677485764ceb7f419ae1bdb9364ed)):** Added `_is_arch_yaml(yaml_data, arch)` and wired `arch` through all entry points (verified to select 181 gfx950, 122 gfx942, and 292 gfx1250 YAMLs on `Tests/common`), updated `validate_tensile_log` to use `_find_baseline_key`, `parse_actual_counts_from_log`, and dict-entry unwrapping, unpacked `(actual, attempted)` tuples in `run_and_update_baseline`, and fixed the default `--yaml-dir` to `tensilelite/Tests/common`. Covered by 4 regression tests.

### PR description fails `therock-pr-bot`

The `therock-pr-bot` check failed because the PR description puts a bare JIRA URL under `## Motivation` without a `JIRA ID:` / `ISSUE ID:` line (for example, `JIRA ID : AIHPBLAS-5100`).

## Suggestions

### Consolidate duplicated verification and subprocess-invocation code and remove dead code

[`kernel_count_validator.py` L289-L1374](https://github.com/ROCm/rocm-libraries/blob/78c91711ecff902674635455895e514351f35362/projects/hipblaslt/tensilelite/scripts/kernel_count_validator.py#L289-L1374)

The script is 1,652 lines largely because it repeats baseline lookup + count comparison in 3 separate methods (`validate_tensile_log`, `verify_from_log`, `_run_single_yaml`) and Tensile subprocess execution in 3 separate methods (`run_tensile_and_get_actual`, `_run_single_yaml`, `add_yaml_to_baseline`) plus a 4th copy in `generate_run_script`. The `--validate` and `--run-and-update` crashes occurred directly because earlier copies drifted when the JSON format and parser return type changed. Factoring out one shared count-comparison helper and one shared execution helper would cut the file roughly in half and eliminate drift. Also remove unused import `Any` (L33) and unused locals (`yaml_path_result` L934, `expected` L1268).

### Update `KERNEL_COUNT_VALIDATOR.md` for accuracy and repository conventions

[`KERNEL_COUNT_VALIDATOR.md` L19](https://github.com/ROCm/rocm-libraries/blob/78c91711ecff902674635455895e514351f35362/projects/hipblaslt/tensilelite/scripts/KERNEL_COUNT_VALIDATOR.md#L19), [L62](https://github.com/ROCm/rocm-libraries/blob/78c91711ecff902674635455895e514351f35362/projects/hipblaslt/tensilelite/scripts/KERNEL_COUNT_VALIDATOR.md#L62), [L230](https://github.com/ROCm/rocm-libraries/blob/78c91711ecff902674635455895e514351f35362/projects/hipblaslt/tensilelite/scripts/KERNEL_COUNT_VALIDATOR.md#L230), [L270](https://github.com/ROCm/rocm-libraries/blob/78c91711ecff902674635455895e514351f35362/projects/hipblaslt/tensilelite/scripts/KERNEL_COUNT_VALIDATOR.md#L270)

- L62 documents the default `--yaml-dir` as `Tensile/Tests/common` (update to `tensilelite/Tests/common`).
- L19 and L270 hardcode `python3.10` in `LD_LIBRARY_PATH` (CI runs Python 3.11/3.12, and `invoke rocisa` handles the install).
- L230 claims the tool skips YAMLs with empty `ForkParameters` (e.g., `CustomKernels`-only configs), which is false for `--run-and-verify` and `--add-yaml` (`custom_xfp32.yaml` is in the baseline JSON).
- Consider documenting the tool's measured runtime and whether it is a manual utility or intended for a specific CI lane.

## Scope decisions

Two design choices need author direction before further work:

1. **`SolutionStructs`-only in-process check vs. `KernelWriter` check:** If the goal is catching `SolutionStructs.py` regressions, an in-process check (reusing `BenchmarkProcess` + `_generateForkedSolutions` + `_generateCustomKernelSolutions`, as `Tests/unit/characterization/_codegen/config_harness.py` already does) takes **62.4 s** on 8 cores across all 181 gfx950 YAMLs — and only **~14 s** if the 6 largest Cartesian-grid YAMLs are trimmed or deduplicated. If catching `KernelWriter.py` rejections is also required, the validator must parse and baseline `after KernelWriter` (not ignore it) and should still avoid assembly/linking/msgpack postprocessing (for example via `GenerateSourcesAndExit=True` or `config_harness.py`), or attach count assertions directly to the existing `Tests/common` CI run (`preliminary` / `tensilelite-common`) where those kernels are already being compiled once.
2. **Repo-wide monolithic baseline vs. curated/pairwise coverage:** Baselining all 181 `Tests/common` YAMLs in one JSON incurs high maintenance churn (~4 new YAMLs/week) and heavy redundant grid work (detailed below). A curated set of representative configs (or pairwise-reduced grids, or per-test count checks in `Tests/unit`) would give nearly the same signal against `SolutionStructs.py` regressions in seconds without breaking unrelated PRs that add a single runtime regression YAML.

## Commentary

### Test value, redundancy, and redundant grid testing

Tracking accepted solution counts addresses a real gap (silent partial drops that leave ≥ 1 valid solution), but wrapping all 170–181 existing `Tests/common` YAMLs as-is introduces substantial redundancy:

1. **Extreme concentration in a handful of full Cartesian grids:** Across all 181 selected gfx950 YAMLs (`115,551` actual / `363,914` attempted solutions), the top 4 YAMLs account for **60.7%** of all solutions (`63.2%` of the 170-file baseline), the top 10 for **~78%**, and the top 20 for **~90%**. Even in `SolutionStructs`-only mode, the top 6 grid YAMLs (`dtl`, `cgemm`, `bufferLoadStore0`, `zgemm`, `plr_zero`, `spmm_f16_sb`) consume **70.1%** (`262.8 / 374.8` core-seconds) of total CPU time; the remaining 175 YAMLs together take only `112` core-seconds (~14 s wall on 8 cores).
2. **Redundant orthogonal Cartesian-grid expansion within top YAMLs:** Greedy pairwise covering arrays over each step's multi-value `ForkParameters` axes show 16×–180× grid blowup in the heaviest configs:

| YAML | Steps | Attempted (full grid) | Actual (SS) | Sum of pairwise covers | Reduction | Source of grid blowup |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| `gemm/cgemm.yaml` | 9 | 55,296 | 22,880 | 306 | 180× | Same 8-axis grid (6,144) repeated across 9 transpose/conjugate types; `1LDSBuffer` even listed twice in YAML |
| `gemm/zgemm.yaml` | 9 | 48,384 | 19,008 | 279 | 173× | Same 8-axis grid (5,376) repeated across 9 transpose/conjugate types; `1LDSBuffer` listed twice |
| `gemm/bufferLoadStore0.yaml` | 17 | 70,656 | 12,914 | 547 | 129× | 9-axis grid (3,072–6,144) repeated across `C`/`D`/`S` × transpose/conjugate variants |
| `gemm/gfx950/dtl.yaml` | 26 | 54,864 | 15,289 | 384 | 143× | 6–8 axis products (`PGR × GRVWA × GRVWB × LRVW × DTL × MI × ...`) across 26 steps |
| `sparse/gfx950/spmm_f16_sb.yaml` | 8 | 20,778 | 4,080 | 204 | 102× | Step 0 alone is an 11-axis product (`18,432` vs `36` pairwise, 512×); duplicated in non-SB `spmm_f16.yaml` (`12,372` / `1,409`) |
| `gemm/gfx950/dot2_gfx950.yaml` | 2 | 5,760 | 496 | 36 | 160× | Identical 9-axis product (`2,880`) repeated twice |
| `gemm/fp16_tn.yaml`, `bf16_tn.yaml`, `fp32_tn.yaml`, `fp16_HH_BHS_bf16mfma.yaml` | 6 | 20,560 | 10,320 | 1,066 | 19× | 128 `MatrixInstruction` shapes × 5–6 boolean axes; 50% rejected on orthogonal `GSU=1 × GSUAlgorithm` |
| `sparse/gfx950/spmm_{b8,f8,i8}{,_sb}.yaml` | 48 | 17,280 | 4,500 | — | — | Same 384/336-way grid repeated across 6 files × 8 problems (identical 1,200/2,880 and 300/2,880 counts) |

3. **Zero-value single-solution YAMLs:** **34 of 181 YAMLs** (30 of 170 baselined; **172 of 837 steps = 20.5%**) have `actual == 1` on every step. Because `BenchmarkProblems.py:1053` already fails hard (`"Your parameters resulted in 0 valid solutions"`) if a step drops from 1 to 0, these configs cannot experience a silent partial drop in existing `Tests/common` CI; re-running them in a separate validator adds startup/compile overhead and maintenance churn with no new detection power.
4. **Cross-file duplicates:** Six problem specs are exact duplicates across different YAML files (`ProblemType`, `InitialSolutionParameters`, `ForkParameters`, and `CustomKernels` identical; differing only in runtime `ProblemSizes` or client flags):
   - Whole-file exact duplicates: `gsu/auto_gsu.yaml` == `gsu/auto_gsu_zero_dim.yaml`; `streamk/gfx950/sk_mxfp4_activation_basic.yaml` == `streamk/gfx950/sk_mxfp4_activation_batch_combo.yaml`.
   - Per-problem duplicates: `streamk/sk_dynamic_work_stealing.yaml`, `sk_hybrid.yaml`, and `sk_hybrid_work_stealing.yaml` (both problems identical across all 3 files); two single-kernel regression YAMLs (`subtile_mxfp8_correctness_regression_mt320x256_plr1_wgm4.yaml` and `mt192x256_plr1_wgm4.yaml`) duplicate problems 5 and 6 of `gemm/gfx950/subtile_mxfp8.yaml`.
5. **Overlap with existing CI:** Math CI `preliminary` and TheRock `tensilelite-common` already compile and run `Tests/common` on `gfx950` (~2 hours including GPU execution per `TESTING.md`), and the unit/characterization suite (`Tests/unit`, including `SolutionValidity`, `SolutionDerivationSweep`, `SolutionBreadth`, and `_codegen/test_emit_gfx950_char.py`) already covers `73.9%` of `Solution.py` and `87.4%` of `KernelWriter.py` in a few minutes without a GPU. If kernel-count regression checking is added to CI, running `SolutionStructs` in-process on a deduplicated/curated subset—or checking counts directly inside the existing `Tests/common` run rather than spawning a second build pass—avoids multiplying CI build time.

## Appendix

### Reproducing the `--validate` and `--run-and-update` failures on the submitted head

```bash
# From $SRC_DIR/projects/hipblaslt/tensilelite at 78c91711ecf:
python3 - <<'PY'
import sys, tempfile
from pathlib import Path
sys.path.insert(0, "scripts")
import kernel_count_validator as kcv

v = kcv.KernelCountValidator()
with tempfile.NamedTemporaryFile("w", suffix=".log", delete=False) as tf:
    tf.write("# Config: tensilelite/Tests/common/gemm/fp32_nt.yaml\n"
             "# Actual Solutions: 1 / 1 after SolutionStructs\n")
    log_path = Path(tf.name)
try:
    v.validate_tensile_log(log_path)  # raises TypeError: '<' not supported between 'int' and 'dict'
finally:
    log_path.unlink(missing_ok=True)
PY
```

### Measuring `SolutionStructs` vs. full `--cpu-only --build-only` timing

```bash
# From $SRC_DIR/projects/hipblaslt/tensilelite with rocisa importable:
taskset -c 0-7 python3 tensilelite/bin/Tensile \
    tensilelite/Tests/common/gemm/bf16_tn.yaml /tmp/tensile_prof_bf16 \
    --gpu-targets gfx950 --cpu-only --build-only \
    --global-parameters TimingInstrumentation=True
```

Observed on `gemm/bf16_tn.yaml` (8 cores): `python_benchmark_problems` = 46.54 s (`python_solution_generation` = 1.60 s, `python_kernel_codegen` = 25.99 s, `python_kernel_write_assemble` = 7.26 s, `python_kernel_bench_postprocess` = 9.92 s).

---

**Handoff summary:** Suggestion branch [review/pr13304-suggestions](https://github.com/newling/rocm-libraries/tree/review/pr13304-suggestions) is 3 commits ahead of `78c91711ecf` ([`adb992c2c76`](https://github.com/newling/rocm-libraries/commit/adb992c2c767094262e4bb969ca1f1e1b14502cb), [`1daba4f9a7f`](https://github.com/newling/rocm-libraries/commit/1daba4f9a7f7484dde2f7185f017ea8d802aa343), [`0430ed93fbd`](https://github.com/newling/rocm-libraries/commit/0430ed93fbd677485764ceb7f419ae1bdb9364ed)) with 10 passing unit tests in `tensilelite/Tests/unit/test_kernel_count_validator.py`. Full-suite `--cpu-only --build-only` runtime is extrapolated from 9 measured YAMLs covering 42.4% of solutions; in-process `SolutionStructs`-only runtime (62.43 s) was measured across all 181 YAMLs. The architectural switch away from `--cpu-only --build-only`, `KernelWriter` count tracking, baseline key-order/multi-size-group regeneration, and YAML curation were deliberately left unimplemented pending author design decisions.
