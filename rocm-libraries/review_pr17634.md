> This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed:** [ROCm/rocm-libraries#17634](https://github.com/ROCm/rocm-libraries/pull/17634)

- **Reviewed head:** [`d16ed90c1bc`](https://github.com/ROCm/rocm-libraries/commit/d16ed90c1bc2354934bb04e79c5e50e59b81958a)
- **Base:** `develop`
- **Scope:** independent review of all five changed files: the new `debug_env_matmul_gtest.cpp`, its CMake registration, and the `TESTING.md`, `run_coverage_tests.sh` and `test_inventory.yaml` text. The PR's comments were not read.
- **Suggestion branch:** [`review/pr17634-suggestions`](https://github.com/newling/rocm-libraries/tree/review/pr17634-suggestions), based on the reviewed head ([changes](https://github.com/newling/rocm-libraries/compare/d16ed90c1bc2354934bb04e79c5e50e59b81958a...fd12647d82c9639652dcad506a72c9165548f8e8))

| Item | Commit |
| --- | --- |
| Keep every `GTEST_` variable from the child | [`fd12647d82c`](https://github.com/newling/rocm-libraries/commit/fd12647d82c9639652dcad506a72c9165548f8e8) |

## Tests

`hipblaslt-test` built host-only (Release, gfx1201, no device library) at the reviewed head and on the suggestion branch. I couldn't run the child's smoke matmul cases locally: with no matching gfx1201 device library for this host build, 3,189 of the 3,190 smoke matmul cases fail on their own, so the GPU behavior rests on the PR's CI runs, which show both cases running and passing in TheRock's gfx94X and gfx950 standard tier. The child's environment was checked directly by reading `/proc/<child>/environ` while `DebugEnvMatmul_pre_checkin.CheckNumerics` ran with `GTEST_REPEAT=3`, `GTEST_TOTAL_SHARDS=1`, `GTEST_SHARD_INDEX=0` and `GTEST_OUTPUT` set in the parent:

| Revision | Child's `GTEST_` and check-numerics variables |
| --- | --- |
| Reviewed head | `GTEST_REPEAT=3`, `HIPBLASLT_CHECK_NUMERICS=2`, `GTEST_LISTENER=NO_PASS_LINE_IN_LOG` |
| Suggestion branch | `HIPBLASLT_CHECK_NUMERICS=2`, `GTEST_LISTENER=NO_PASS_LINE_IN_LOG` |

Root `pre-commit` passes on the suggestion commit.

## Summary

The PR moves the only matmul-suite runs of `HIPBLASLT_CHECK_NUMERICS` and `HIPBLASLT_LOG_MASK` from an unrequired job into a required one, which closes a real gap: a regression in either mode could previously merge with every required check green. The reasons for running a child process rather than adding CTest entries both hold up. The logger reads its variables once per process (`logging.h` reads `HIPBLASLT_LOG_LEVEL` first and the mask only when the level is unset), and a second `standard` CTest entry would change which gtest shards of the main suite run. Dropping `HIPBLASLT_LOG_LEVEL` and the scan-control variables from the child is the right call for the same reason. The coverage-build skip is keyed to the `CODE_COVERAGE` definition that `clients/CMakeLists.txt` adds to `hipblaslt-test`, so it matches the build where passes 3 and 4 run.

The `LogMaskAll` case clears its directory before use, so a log left by an earlier process with the same pid can't satisfy the non-empty check, and the deadline handling kills and reaps the child.

## Actionable items

None.

## Suggestions

### Keep every `GTEST_` variable from the child

[`debug_env_matmul_gtest.cpp:52`](https://github.com/ROCm/rocm-libraries/blob/d16ed90c1bc2354934bb04e79c5e50e59b81958a/projects/hipblaslt/clients/tests/src/debug_env_matmul_gtest.cpp#L52)

The child drops six named `GTEST_` variables, and every other one reaches it. The table above shows the result for `GTEST_REPEAT`: each repetition of the parent case runs the whole smoke matmul set three times, nine child runs for a three-repeat parent. `GTEST_FAIL_FAST`, `GTEST_SHUFFLE`, `GTEST_RANDOM_SEED` and `GTEST_BREAK_ON_FAILURE` would carry over the same way. None of them is set in CI today, so this matters when a developer runs these cases by hand with one exported. #17631's `DeathTestRestart` drops the whole `GTEST_` prefix for the same purpose.

[`fd12647d82c`](https://github.com/newling/rocm-libraries/commit/fd12647d82c9639652dcad506a72c9165548f8e8) does the same here. It removes the `kGtestVariables` list and skips any entry starting with `GTEST_` when building the child's environment. `GTEST_LISTENER=NO_PASS_LINE_IN_LOG` is still added back explicitly, and the comment now gives the reason once, where the filtering happens.

## Commentary

With #17631, `hipblaslt-test` would have four places that start a copy of itself: `local_kernel_test::spawnWorker`, `hipblaslt_bench::spawn_rank`, `DeathTestRestart` and this file, each with its own environment filtering and wait loop. `selfExe()` here duplicates the one in `local_kernel_test_common.hpp`. `spawnWorker` passes the gtest sharding variables through, so under sharding its single-test workers run nothing and exit 0. Its `LocalKernelPersist` callers aren't in the sharded standard tier today. One shared helper that always drops the `GTEST_` variables would fix that and replace most of the spawn code in this file. That spans code outside this PR, so I haven't changed it here.

The new file and #17631's `death_test_restart_gtest.cpp` are both added to the same `target_sources` block in `clients/tests/src/CMakeLists.txt`, so whichever lands second may need a trivial rebase.
