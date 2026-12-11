> This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed:** [ROCm/rocm-libraries#17631](https://github.com/ROCm/rocm-libraries/pull/17631)

- **Reviewed head:** [`5b31280efc4`](https://github.com/ROCm/rocm-libraries/commit/5b31280efc4129576673c1d6bdf47c1911748739)
- **Base:** `develop`
- **Scope:** independent review of all four changed files (`hipblaslt_gtest_main.cpp`, the new `death_test_restart_gtest.cpp`, its CMake registration and the `TESTING.md` row), including the other places in `hipblaslt-test` that start a copy of the binary. The PR's comments were not read.
- **Suggestion branch:** none. No code changes are suggested.

## Tests

`hipblaslt-test` built host-only (Release, gfx1201, no device library) at the reviewed head and run on a local gfx1201 GPU from an empty directory, started by bare name through `PATH`. `DeathTestRestart.*` and `DataTypeNames.smoke_LayoutLogNamesInt32AndComplexTypes`, an existing threadsafe death test, both pass. With only the `hipblaslt_gtest_resolve_argv0(argv)` call commented out, the existing death test fails with three `execv(hipblaslt-test, ...) failed: No such file or directory` lines, and the new test fails on the missing `[       OK ]` line after its child prints `execv(hipblaslt-test-started-by-bare-name, ...) failed`. So the regression test distinguishes the fix.

## Summary

The diagnosis and the fix are both narrow and correct. Google Test copies `argv` in `InitGoogleTest` and the threadsafe style re-executes that copy's `argv[0]` with `execv`, which doesn't search `PATH`. Substituting the `/proc/self/exe` path only when `argv[0]` has no `/` leaves explicit relative and absolute starts alone, and `hipblaslt_capture_args` runs before the substitution, so the final `command line:` report still shows what was typed. The regression test doesn't depend on how CI starts the binary, because it builds the bare-name start itself and uses a name no directory holds.

The test's choice to drop every `GTEST_` variable from the child matters more than the comment suggests. Started directly with `GTEST_TOTAL_SHARDS=6 GTEST_SHARD_INDEX=3`, the child command line runs `[  PASSED  ] 0 tests.` and exits 0. Without that filtering, the new test would fail on every shard but the first, and only its `[       OK ]` check would show why.

## Actionable items

None.

## Suggestions

None.

## Commentary

The same sharding behavior applies to `local_kernel_test::spawnWorker` in `local_kernel_test_common.hpp`, which starts a `DISABLED_` worker with `--gtest_filter` and passes the parent's whole environment apart from `HIPBLASLT_LOCAL_KERNEL_LIBRARY`. Under TheRock's gtest sharding, its workers would run no test on any shard but the first, and callers check only the exit code. The `LocalKernelPersist` tests that use it carry no tier token, so the sharded standard tier doesn't select them today, and the unsharded Math CI `precheckin` run is unaffected. `hipblaslt_bench::spawn_rank` is not affected, because its child takes the `--a2a-rank-child` path before Google Test starts. #17634 adds a third self-spawning helper with its own list of `GTEST_` variables to drop. If these keep multiplying, one shared helper that always drops the sharding and report variables would keep this from being rediscovered per test.

This PR and #17634 both add a file to the same `target_sources` block in `clients/tests/src/CMakeLists.txt`, so whichever lands second may need a trivial rebase.
