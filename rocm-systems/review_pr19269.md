> This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed:** [ROCm/rocm-systems#19269](https://github.com/ROCm/rocm-systems/pull/19269)

Independent review of `9d3af1faa308` on its parent `0fb255ef3a00`, covering all seven changed files. The suggestion branch adds one documentation commit to the reviewed head, changing one file (+2/-0). [Suggestion branch](https://github.com/newling/rocm-systems/tree/review/pr19269-suggestions) · [Combined diff against the submitted PR head](https://github.com/newling/rocm-systems/compare/9d3af1faa30809e8abf5aca9aacbbdd2243f90c0...fd29247a34c8128c5e092043135c52e9edf69941)

## Tests

- **Release build, reviewed head:** a Clang 23 Release build of `rocjitsu_tests` (benchmarks excluded) passed 12,963 tests and skipped 1,010. The only failures were the two `EffectiveConfigTest.*LaunchConfigHandoff` cases. They need the invocation directory that the CLI launcher creates, so they cannot run as plain gtest entries. This PR does not touch them.
- **ThreadSanitizer, reviewed head:** all 44 `RdnaDispatchTest` cases passed under ThreadSanitizer, as did a 484-test subset of the dispatch, command-processor, checkpoint, KFD WGP, SoC, PM4 and CPU-dispatch suites. There were no reports.
- **New tests against the parent library:** built with the parent's library, all eight new tests fail. `QueueIdleFaultStillLetsTheOtherQueueRetire` fails there only with two workers: the healthy queue never retires. The new doorbell wake therefore also fixes an existing multi-worker stall.
- **Suggestion branch:** the schema compiles and the changed-file hooks pass.
- **CI:** GitHub reports 37 passing and 54 skipped checks at the reviewed head, including the TSan and ASan jobs.

The corpus benchmarks were not rerun, including the gfx1201 split-K case that the description flags. The commentary includes a local one-thread timing comparison.

## Summary

The PR changes RDNA functional dispatch in three ways.

**Placement.** WGP-mode workgroups now advance `next_spi_` after each placement, as clocked dispatch already did. Each WGP also keeps its own preferred CU (`next_half`). Functional CU-mode dispatch still starts at engine 0, and `next_spi_` never moved in functional mode before, so CU-mode placement is unchanged.

**Driver.** On WGP-capable targets, `batches_cu_quanta()` sends functional execution through the command processor's continuation batch at every dispatch width. With one thread, the batch runs the due CUs in SPI order on the CP thread. `notify_wg_complete` now defers retirement during that serial batch, as pooled workers already did. The CP therefore refills after a whole batch at any width. The new tests confirm that their kernels read the same `HW_ID1` engine with one or two workers. Batched RDNA CUs are limited to `kFunctionalQuantum` steps per batch.

**Wakeups.** `dispatch_wfs` and `dispatch_wf_at` now call `schedule_work()` after releasing the wave-state lock, because a batched wakeup takes `hw_queue_mutex_`. A queue-idle publication fault now schedules another doorbell pass, so healthy queues are not left behind.

Placement that does not depend on the thread count is a useful property. The new tests check it directly by running each scenario with one and with two workers. `set_dispatch_threads` evaluates `batches_cu_quanta()` before and after changing the width, so changing RDNA between one and two threads only rebinds the CUs.

## Actionable items

None.

## Suggestions

### Document the batch bound where `functional_quantum` is configured

The [configuration schema](https://github.com/ROCm/rocm-systems/blob/9d3af1faa30809e8abf5aca9aacbbdd2243f90c0/emulation/rocjitsu/schemas/simulation_config.fbs#L21) still documents `functional_quantum` as "0 = unbounded". On WGP-capable targets, [`set_cu_dispatch_driver`](https://github.com/ROCm/rocm-systems/blob/9d3af1faa30809e8abf5aca9aacbbdd2243f90c0/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/command_processor.cpp#L596) now limits every functional CU to 1024 steps per batch at any dispatch width. A configured 0 or a value above 1024 therefore acts as 1024. `vm-design.md` describes this, but users find the key in the schema. Commit `fd29247a34c` adds one sentence to the schema comment. [Schema comment commit](https://github.com/newling/rocm-systems/commit/fd29247a34c8128c5e092043135c52e9edf69941)

## Scope decisions

### Should the step bound follow batching rather than the ISA?

[`set_cu_dispatch_driver`](https://github.com/ROCm/rocm-systems/blob/9d3af1faa30809e8abf5aca9aacbbdd2243f90c0/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/command_processor.cpp#L596) gives a general reason for the bound: "Even a lone CU must yield. A batch holds the queue structure lock, and the host may need to register or close a queue." The bound only applies when `supports_wgp_mode` is true. A CDNA CU batched with more than one thread still receives `UINT32_MAX`. `handle_doorbell_sync` [holds `queue_structure_mutex_` shared](https://github.com/ROCm/rocm-systems/blob/9d3af1faa30809e8abf5aca9aacbbdd2243f90c0/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/command_processor.cpp#L5745) across the batch, and registration and removal take it exclusively. With `functional_quantum: 0`, a batch running a lone CDNA CU therefore blocks queue registration and removal until that CU's waves finish or yield. This predates the PR. Either of two choices would make the code and comment agree:

- **Bound every batched CU.** Pass `kFunctionalQuantum` regardless of ISA. On CDNA multi-worker runs, this matters only when the configured quantum is 0 or above 1024. None of the shipped configurations set `functional_quantum`.
- **Keep the RDNA-only bound and state the actual reason.** Before this PR, one-thread RDNA was self-driven and retired completions within the quantum. The bound preserves that progress now that the path is batched.

The stated reasons need only a finite bound: other workgroups run, completions publish and the host can register queues. Replacing only an unbounded quantum would keep a configured finite value above 1024 meaningful. If the policy changes, the schema sentence in [`fd29247a34c`](https://github.com/newling/rocm-systems/commit/fd29247a34c8128c5e092043135c52e9edf69941) should change with it.

## Commentary

### One-thread cost of batching on RDNA

The description's timings come from the benchmark workflow. It runs under `taskset -c 0-15` with the W7900 and R9700 allocation tables, or about 16 dispatch threads. The one-thread RDNA path changed the most. Each 1024-step batch now starts from `dispatch_continuation_event_`, whose [handler](https://github.com/ROCm/rocm-systems/blob/9d3af1faa30809e8abf5aca9aacbbdd2243f90c0/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/vm/amdgpu/command_processor.cpp#L108) runs all of `handle_doorbell_sync`: inbox drains, queue fetch, dispatch scan and completion drains. Self-driven CUs ran only `execute_quantum()` from their own tick events. I expected a measurable cost only when few waves share each batch.

A temporary probe (see the appendix) timed the same kernels with the parent's library and the PR's library. It used one dispatch thread and 12 alternating pairs pinned to one core:

| Case | PR/parent geometric mean | 95% CI | Pairs where the PR was faster |
|---|---:|---|---:|
| RDNA3, 8 workgroups, WGP mode | 1.037 | 1.014–1.060 | 1/12 |
| RDNA3, 8 workgroups, CU mode | 1.032 | 1.008–1.056 | 3/12 |
| RDNA3, 60 sequential kernels of 4 workgroups | 1.039 | 1.014–1.063 | 1/12 |
| RDNA3, 1,536 workgroups, WGP mode | 1.012 | 0.995–1.029 | 4/12 |
| RDNA3, 1,536 workgroups, CU mode | 1.009 | 0.984–1.035 | 7/12 |
| CDNA3 control, 1,280 workgroups | 1.007 | 0.996–1.017 | 4/12 |

The CU-mode small grid, whose placement does not change, costs as much as the WGP-mode grid. That points to batching rather than rotation. These results are exploratory:

- The host was shared and loaded.
- An earlier 8-pair set on the same core was disturbed by contention and was inconclusive. In several of its pairs, both libraries ran about twice as slowly.
- Hardware counters were unavailable, so the overhead's source has not been profiled.
- The kernel does inexpensive VALU work, which inflates the per-batch share.

About 3% on small one-thread grids is the cost of placement that does not depend on the thread count. Whether that tradeoff is acceptable is the author's call.

### The split-K regression

For CU-mode kernels at about 16 threads, this PR changes neither placement nor the quantum:

- Functional CU-mode placement still starts at engine 0.
- Engine rotation and the per-pair cursor apply only in WGP mode.
- Multi-worker dispatch was already batched.
- The new step bound equals the default quantum.

A slowdown in a CU-mode kernel would therefore point to code layout or noise. Tensile's gfx12 assembly does not request CU mode, and the assembler sets `WGP_MODE` by default for gfx1201. A minimal descriptor assembled with the SDK's `llvm-mc` has `compute_pgm_rsrc1 = 0xE00C0000`, with bit 29 set. The split-K kernels therefore most likely take the WGP path, where this PR does change placement. I did not inspect the benchmark's code objects.

The regression is emulator wall time. Functional mode has no timing model, so placement does not change the GEMM's results or any modeled GPU performance. Placement changes how the emulator divides work among its dispatch threads, and which modeled CUs and caches each workgroup uses. If placement causes the slowdown, the more hardware-like layout is slightly slower to emulate for this shape.

The data cannot yet separate placement from code layout. A slowdown above 2% in both run orders rules out run-to-run noise, but a code-layout change is fixed for each binary and appears in both orders too. Two pairs for one case out of 66 is also a small sample. The gfx1100 pointer-array GEMM moved from +3.90% in one setup to −10.91% in another.

The slowdown would indicate a defect if the new placement left fewer workgroups resident, left CUs idle, or cost more as the grid or split-K factor grows. None of the other 27 RDNA cases slowed by more than 2%, so there is no sign of a general loss. Matching hardware placement is the purpose of this PR, so I would accept this cost and would not move placement toward emulation speed. To close the item the description raises, run this case a few times in one build with WGP rotation disabled, then with the shared pair cursor restored. Either timing result supports keeping the new placement. Only a placement trace showing fewer resident workgroups would point to a defect.

## Appendix: one-thread timing probe

<details>
<summary>Setup, probe source and every timing</summary>

Both binaries are Clang 23 Release builds of `rocjitsu_tests` containing the PR's test file and the probe below. Only `emulation/rocjitsu/lib` differs: one uses the parent's library and the other uses the PR's. Both binaries also contain an identical, unintended change to the queue ring size of one existing test, which the probe does not run. Each run executes the six cases once, in order, in one process. It is pinned with `taskset` to one idle core of a 96-core Threadripper PRO 9995WX whose SMT sibling was also idle. Other jobs kept the host's load average between about 55 and 68. Pairs alternate which binary runs first. Each value is the wall time of one `engine->run()`, except the sequential case, which sums 16 fresh fixtures of 60 barrier-ordered dispatches. Confidence intervals are t intervals on log ratios with 11 degrees of freedom. Bold marks the faster observed time in each pair; it does not indicate significance.

```cpp
struct TmpD1Case {
  const char *name;
  const char *arch;
  uint32_t cus_per_engine;
  uint32_t engines;
  uint32_t groups;
  uint16_t wg_size;
  uint32_t trips;
  bool wgp_mode;
  uint32_t dispatches = 1;
  uint32_t repeats = 1;
};

double run_tmp_d1_once(const TmpD1Case &c) {
  VmFixture f;
  f.initialize(c.arch, c.cus_per_engine, 16, 64, std::nullopt, 256, c.engines,
               /*max_ticks=*/100'000'000'000ull);
  EXPECT_EQ(f.cp()->dispatch_threads(), 1u);
  const bool rdna = std::string_view(c.arch).starts_with("rdna");
  constexpr uint32_t kBody = 16;
  std::vector<uint32_t> code;
  code.push_back(0xB0090000u | c.trips); // s_movk_i32 s9, trips
  for (uint32_t i = 0; i < kBody; ++i) {
    code.push_back(rdna ? 0x06020501u : 0x02020501u); // v_add_f32 v1, v1, v2
  }
  code.push_back(0x80898109u); // s_sub_u32 s9, s9, 1
  code.push_back(0xBF078009u); // s_cmp_lg_u32 s9, 0
  const uint32_t back = static_cast<uint16_t>(-static_cast<int32_t>(kBody + 3));
  code.push_back((rdna ? 0xBFA20000u : 0xBF850000u) | back); // s_cbranch_scc1
  code.push_back(rdna ? 0xBFB00000u : 0xBF810000u);          // s_endpgm
  const auto kernel = f.write_kernel(0x100000, code.data(), code.size() * sizeof(uint32_t), 104,
                                     64, 2, 0, c.wgp_mode, 0, 0, rdna);
  constexpr uint64_t kSignal = 0xF0021000;
  init_completion_signal(f.mem(), kSignal);
  test::AqlQueue queue(f.mem(), f.cp());
  for (uint32_t d = 1; d < c.dispatches; ++d) {
    queue.dispatch_with_barrier(kernel, c.groups * c.wg_size, c.wg_size);
  }
  auto last = make_dispatch_packet(kernel, kSignal, c.groups * c.wg_size, c.wg_size);
  last.header |= 1u << HSA_PACKET_HEADER_BARRIER;
  queue.submit(last);
  const auto start = std::chrono::steady_clock::now();
  f.engine->run();
  const std::chrono::duration<double> elapsed = std::chrono::steady_clock::now() - start;
  EXPECT_EQ(completion_signal_value(f.mem(), kSignal), 0);
  EXPECT_EQ(f.mem()->read64(test::AqlQueue::DEFAULT_READ_PTR_ADDR), c.dispatches);
  return elapsed.count();
}

void run_tmp_d1_case(const TmpD1Case &c) {
  double total = 0;
  for (uint32_t r = 0; r < c.repeats; ++r) {
    total += run_tmp_d1_once(c);
  }
  std::printf("TMPD1 case=%s seconds=%.6f\n", c.name, total);
}

TEST(TmpD1Bench, DISABLED_Run) {
  const TmpD1Case cases[] = {
      {"rdna3_small_wgp", "rdna3", 16, 6, 8, 32, 32000, true},
      {"rdna3_small_cu", "rdna3", 16, 6, 8, 32, 32000, false},
      {"rdna3_large_wgp", "rdna3", 16, 6, 1536, 32, 400, true},
      {"rdna3_large_cu", "rdna3", 16, 6, 1536, 32, 400, false},
      {"rdna3_seq_small_wgp", "rdna3", 16, 6, 4, 32, 50, true, 60, 16},
      {"cdna3_large_cu", "cdna3", 10, 4, 1280, 64, 400, false},
  };
  for (const auto &c : cases) {
    SCOPED_TRACE(c.name);
    run_tmp_d1_case(c);
  }
}
```

Run it with `--gtest_also_run_disabled_tests --gtest_filter='TmpD1Bench.*'`.

**Reported set (12 pairs)**

`rdna3_small_wgp`

| | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Parent first | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 |
| Parent time (s) | **0.439** | **0.429** | **0.435** | **0.430** | **0.429** | **0.424** | **0.428** | 0.441 | **0.431** | **0.427** | **0.426** | **0.426** |
| PR time (s) | 0.455 | 0.441 | 0.457 | 0.448 | 0.469 | 0.458 | 0.433 | **0.435** | 0.431 | 0.466 | 0.430 | 0.431 |

`rdna3_small_cu`

| | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Parent first | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 |
| Parent time (s) | **0.446** | **0.431** | **0.451** | **0.428** | **0.426** | **0.429** | **0.423** | 0.441 | 0.434 | **0.423** | 0.437 | **0.425** |
| PR time (s) | 0.447 | 0.449 | 0.463 | 0.441 | 0.466 | 0.439 | 0.456 | **0.438** | **0.433** | 0.462 | **0.431** | 0.434 |

`rdna3_large_wgp`

| | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Parent first | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 |
| Parent time (s) | **0.937** | 0.956 | 0.956 | **0.924** | **0.922** | **0.918** | **0.915** | **0.930** | 0.934 | **0.948** | 0.937 | **0.916** |
| PR time (s) | 0.954 | **0.937** | **0.951** | 0.937 | 0.988 | 0.932 | 0.947 | 0.932 | **0.924** | 0.991 | **0.918** | 0.919 |

`rdna3_large_cu`

| | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Parent first | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 |
| Parent time (s) | 0.941 | 0.955 | **0.963** | 0.927 | **0.934** | 0.943 | **0.917** | 0.932 | **0.929** | **0.932** | 0.937 | 0.942 |
| PR time (s) | **0.925** | **0.944** | 0.975 | **0.918** | 1.043 | **0.925** | 0.929 | **0.927** | 0.932 | 0.996 | **0.923** | **0.923** |

`rdna3_seq_small_wgp`

| | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Parent first | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 |
| Parent time (s) | 0.350 | **0.339** | **0.349** | **0.335** | **0.337** | **0.337** | **0.331** | **0.335** | **0.342** | **0.332** | **0.336** | **0.333** |
| PR time (s) | **0.343** | 0.348 | 0.370 | 0.347 | 0.378 | 0.338 | 0.347 | 0.347 | 0.353 | 0.364 | 0.339 | 0.340 |

`cdna3_large_cu`

| | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Parent first | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 |
| Parent time (s) | 0.859 | **0.841** | 0.874 | 0.830 | 0.838 | **0.826** | **0.817** | **0.823** | **0.828** | **0.828** | **0.821** | **0.836** |
| PR time (s) | **0.841** | 0.845 | **0.864** | **0.822** | **0.832** | 0.837 | 0.822 | 0.855 | 0.847 | 0.843 | 0.838 | 0.839 |

**Earlier set (8 pairs, disturbed by contention in pairs 5–8)**

`rdna3_small_wgp`

| | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Parent first | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 |
| Parent time (s) | **0.429** | **0.427** | **0.431** | 0.455 | 1.022 | **0.887** | **0.868** | **0.514** |
| PR time (s) | 0.437 | 0.432 | 0.445 | **0.435** | **0.952** | 0.912 | 0.903 | 0.872 |

`rdna3_small_cu`

| | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Parent first | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 |
| Parent time (s) | **0.428** | **0.431** | **0.428** | **0.437** | 0.991 | **0.888** | **0.867** | **0.513** |
| PR time (s) | 0.437 | 0.433 | 0.496 | 0.501 | **0.953** | 0.922 | 0.892 | 0.598 |

`rdna3_large_wgp`

| | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Parent first | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 |
| Parent time (s) | 0.918 | 0.920 | **0.924** | 1.019 | **1.824** | **1.808** | 1.802 | **1.077** |
| PR time (s) | **0.916** | **0.919** | 0.943 | **0.932** | 1.843 | 1.843 | **1.771** | 1.099 |

`rdna3_large_cu`

| | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Parent first | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 |
| Parent time (s) | **0.926** | 0.942 | **0.941** | 1.002 | **1.176** | 1.837 | 1.817 | **1.105** |
| PR time (s) | 0.926 | **0.924** | 0.944 | **0.961** | 1.853 | **1.834** | **1.768** | 1.109 |

`rdna3_seq_small_wgp`

| | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Parent first | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 |
| Parent time (s) | **0.338** | **0.335** | **0.335** | 0.387 | **0.432** | **0.680** | **0.668** | **0.407** |
| PR time (s) | 0.347 | 0.345 | 0.373 | **0.352** | 0.658 | 0.711 | 0.695 | 0.415 |

`cdna3_large_cu`

| | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Parent first | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 |
| Parent time (s) | 0.855 | **0.830** | **0.820** | 1.085 | 1.059 | **1.679** | 1.676 | 1.000 |
| PR time (s) | **0.824** | 0.839 | 0.853 | **0.872** | **1.039** | 1.696 | **1.666** | **0.994** |

</details>
