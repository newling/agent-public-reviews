This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed:** [ROCm/rocm-libraries#16997](https://github.com/ROCm/rocm-libraries/pull/16997)

- Reviewed head `a6963cc099cec868bfa8f992d52fadea7d086fda`, with merge base `03e1c9eec5759c9a85a5cca3c0750f1c34590ae6` on `develop` (`f8687a6985cd417f09eb39b16a32a2d7379ceac3` in the PR metadata).
- Independent review of all three changed files, from AMD-SMI device and clock selection through the benchmark report and smoke tests.
- The suggestion branch starts at the reviewed head and adds the clock assertions in the second item. [Suggestion branch](https://github.com/newling/rocm-libraries/tree/review/pr16997-suggestions)

## Tests

Both clients built on Linux with ROCm 7.1. All 18 `EfficiencyMonitorSmoke.*` cases passed on gfx1201 on both the submitted and suggestion revisions. On the submitted revision, a BF16 `16 × 16 × 4096` benchmark passed in both reporting modes with real AMD-SMI and a prebuilt gfx1201 device library. With a zero compute-die count and injected readings, both modes reported 1500 MHz GPU and 600 MHz memory clocks when available, then 0 MHz for both when power-gated. The gfx950 Host ASan log shows both submitted monitor cases ran and passed. [gfx950 Host ASan log](https://github.com/ROCm/rocm-libraries/actions/runs/47175636931/job/144550825449)

## Summary

The monitor uses the device-wide GPU clock when AMD-SMI reports no clock data for individual compute dies. Checking the current clock index against both the advertised table length and the array capacity protects GPU and memory sampling. These two changes let the existing report emit one GPU clock pair on the fallback path and retain its zero-MHz result when no valid samples arrive. [Clock source and index checks](https://github.com/ROCm/rocm-libraries/blob/a6963cc099cec868bfa8f992d52fadea7d086fda/projects/hipblaslt/clients/common/include/efficiency_monitor.hpp#L87-L116)

## Actionable items

### Verify both benchmark modes on gfx1150

The test plan says `ci:test:gfx1150` will exercise the fix on Strix Point. The label was present, but the Linux matrix setup logged “Excluding hipblaslt: GPU runner required but none configured.” The build succeeded and the test job skipped. Run the benchmark on a gfx1150 device with `HIPBLASLT_BENCH_FREQ=1` and then with `HIPBLASLT_BENCH_FREQ_ALL=1`, and record the exits and clock columns. This requires a GPU runner or a manual hardware run. [Test matrix log](https://github.com/ROCm/rocm-libraries/actions/runs/47175640795/job/144575706851) · [Skipped test job](https://github.com/ROCm/rocm-libraries/actions/runs/47175640795/job/144575912668)

### Assert the clock values from the monitor

A vector with one zero-MHz entry passes the submitted zero-die test even when the monitor drops every GPU clock sample. The power-gated test injects its sentinel only if a live AMD-SMI query succeeds, and it reads the resulting clocks without checking their values. Both submitted cases still passed when their respective monitor paths were deliberately broken as shown below. The suggestion commit injects distinct, known GPU and memory clocks and checks all six getters. It also drives both domains through the power-gated case and checks their zero-MHz results. The two cases now fail on the corresponding broken variants and print the mismatched readings. [Submitted monitor tests](https://github.com/ROCm/rocm-libraries/blob/a6963cc099cec868bfa8f992d52fadea7d086fda/projects/hipblaslt/clients/tests/src/efficiency_monitor_gtest.cpp#L221-L290) · [Suggestion commit `fc9d6880504`](https://github.com/newling/rocm-libraries/commit/fc9d6880504eeb56abc411e9de3b8c9decf6820b)

## Suggestions

None.

## Appendix

The two controls below are independent edits to `projects/hipblaslt/clients/common/src/efficiency_monitor.cpp`. For each, rebuild `hipblaslt-test` and run the named case via `--gtest_filter='EfficiencyMonitorSmoke.<case>'` on a Linux GPU visible to both HIP and AMD-SMI. The edits leave the helper tests intact and isolate the monitor behavior.

To drop GPU clock samples, remove the two statements from the body of the single-clock SYS success branch in `collect()`.

```diff
-                    m_SYSCLK_sum[0] += hz;
-                    m_SYSCLK_array[0].push_back(hz);
```

`smoke_MonitorSurvivesZeroXcds` passes. `smoke_MonitorReportsClocksWithoutXcds` fails because the GPU reports return 0 MHz where 1500 MHz is expected.

To turn a power-gated memory reading into a supported clock level, insert two lines after the MEM call to `amdsmi_get_clk_freq()` in `collect()`.

```diff
+            if(status2 == AMDSMI_STATUS_SUCCESS && freq.current == UINT32_MAX)
+                freq.current = 0;
```

`smoke_MonitorSurvivesPowerGatedClocks` passes. `smoke_MonitorSkipsPowerGatedClocks` fails because the memory reports return 100 MHz where 0 MHz is expected.
