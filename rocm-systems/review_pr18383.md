This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed:** [ROCm/rocm-systems#18383](https://github.com/ROCm/rocm-systems/pull/18383)

Review of [`2e8971faa08`](https://github.com/ROCm/rocm-systems/commit/2e8971faa089a66462cbbad2a0db569db9401b89) (base `develop` at `a6ba9949a54`). It covers whether the plugin is useful on real hipBLASLt (TensileLite) workloads, whether its records are usable, whether the documentation makes the supported architectures clear, and whether the design is extensible. It skips points raised in the existing review threads. The [suggestion branch](https://github.com/newling/rocm-systems/tree/review/pr18383-suggestions) starts at the reviewed head and adds three commits ([full diff](https://github.com/newling/rocm-systems/compare/2e8971faa089a66462cbbad2a0db569db9401b89...6336f78d30ebcb05eed098c6e7f2e12c0e5a2b2e)):

| Commit | Item |
|---|---|
| [`ed52b6a8180`](https://github.com/newling/rocm-systems/commit/ed52b6a8180b6e14b068562026abe3be24528967) | [gfx950 offsets are 0x100 too small](#gfx950-offsets-are-0x100-too-small-for-kernels-that-preload-kernel-arguments) |
| [`6cbf769e009`](https://github.com/newling/rocm-systems/commit/6cbf769e00944651d2d8ea7fe1b0569b2f553fc7) | [The gfx950 table repeats its fallback](#the-gfx950-table-repeats-its-fallback) |
| [`6336f78d30e`](https://github.com/newling/rocm-systems/commit/6336f78d30ebcb05eed098c6e7f2e12c0e5a2b2e) | [Supported targets and unobserved LDS writers are not stated](#supported-targets-and-unobserved-lds-writers-are-not-stated) |

## Tests

At the reviewed head, `lds_banks_model_test` (30) and `LdsBanksPluginTest` (26) pass in a Release build. On the suggestion branch, 30 and 27 pass; the added test fails without its fix. A full local build fails to link `hsa_init_test` against the host's older ROCm, which is unrelated to this PR.

Workloads: `hipblaslt-bench` from a develop rocm-libraries multi-arch CI build (`556537da481`), on emulated gfx950 (`configs/gfx950_mi350x.json`) and gfx1250 (`configs/gfx1250_mi455x.json`), configured as the documentation describes. I ran 11 problems with the default heuristic (f16, bf16, f32 and f8, all four transpose combinations, a skinny and an odd size) and 4 problems with `--requested_solution 64`. That is 263 distinct GEMM kernels per target. Every run completed. With and without the plugin, the whole process took 3.3–3.9 s against 3.8–4.6 s (gfx950 bf16 2048³) and 9.9–10.1 s against 9.1–10.7 s (gfx1250 f16 NT 1024³), over three alternating pairs each. This is consistent with the overhead reported in the PR discussion.

Hardware: the same develop build, with its own `rocprofv3`, on an MI355X. For the six problems below (solution index pinned) and the 251 kernels from the four 64-solution problems that also ran on hardware, `SQ_LDS_BANK_CONFLICT` equals the dispatch's `extra_cycles`, and `SQ_INSTS_LDS` equals its `issues`, exactly, in every kernel. 158 of the 251 kernels have conflicts. The hardware heuristic picked the same solution as the emulated device in all six default-heuristic cases. Five emulated kernels did not appear in the hardware's 64-solution lists. The suggestion branch leaves every gfx950 record unchanged apart from `pc` and `offset` across all 15 problems.

| Problem (solution index) | `SQ_LDS_BANK_CONFLICT` | `extra_cycles` |
|---|---:|---:|
| f16 NN 1024³ (68319) | 262144 | 262144 |
| f16 NT 1024³ (67165) | 524288 | 524288 |
| f16 TN 1024³ (70249) | 655360 | 655360 |
| f16 TT 1024³ (69331) | 0 | 0 |
| bf16 TN 2048³ (19540) | 0 | 0 |
| bf16 NT 2048³ (12130) | 2097152 | 2097152 |

## Summary

The gfx950 model is accurate on the instructions TensileLite kernels issue: `ds_read_b32`, `b64`, `b128` and `b64_tr_b16`, `ds_read_u16` and `u16_d16_hi`, and `ds_write_b32` and `b128`. The plugin also shows what the counter cannot: which instruction, which lanes and which LDS offsets. That makes its first real result actionable. 166 of the 263 gfx950 hipBLASLt kernels have conflicts, costing between 3% and 74% of their modelled DS cycles (median 48%), mostly 2-way conflicts on `ds_read_b64_tr_b16` and `ds_read_b128`. For example, in f16 NN 1024³, every `ds_read_b64_tr_b16` has lanes 4 and 12 sixty-four dwords apart in one 32-lane phase (LDS offsets 4352 and 4608). On gfx1250, 2 of the 263 kernels show conflicts (`ds_load_b128` in MT32x16x32 and MT32x32x16).

The tool is useful now for GEMM-style DS loads and stores on gfx950. Coverage is narrower elsewhere, and the report shows that through its `inferred` and `unmodelled` flags. The items below are about making the records easy to act on and the model easy to extend.

## Actionable items

### gfx950 offsets are 0x100 too small for kernels that preload kernel arguments

`plugin.cpp:295` measures `offset` from `KernelDispatchInfo::entry_pc`. For a CDNA2–CDNA4 kernel that preloads kernel arguments, `command_processor.cpp:4639` moves `entry_pc` 256 bytes past the descriptor's code entry. `llvm-objdump` places the kernel symbol at the code entry. Every gfx950 hipBLASLt kernel I disassembled preloads kernel arguments. For example, the `offset` reported for `ds_read_b64_tr_b16` in f16 NN 1024³ pointed at a `ds_write_b128`, and all 194 PCs that could be checked matched only after adding 0x100. gfx1250 offsets were correct.

[`ed52b6a8180`](https://github.com/newling/rocm-systems/commit/ed52b6a8180b6e14b068562026abe3be24528967) adds `KernelDispatchInfo::code_entry_pc` (the descriptor's code entry; equal to `entry_pc` for PM4 dispatches) and measures `offset` from it. The docs now say how to use `offset` with `llvm-objdump`. Regression: `LdsBanksPluginTest.OffsetIsFromCodeEntryWhenPreloadSkipsPrologue`. With the fix, all 198 PCs of that GEMM land on the reported mnemonic.

### Supported targets and unobserved LDS writers are not stated

Neither the PR description nor `docs/plugins.md` says plainly that only gfx950 and gfx1250 are supported. On any other target, the plugin writes an empty `lds-banks.log` and prints nothing. I confirmed this with hipBLASLt on `configs/gfx942_cdna3.json`. An empty report therefore looks the same as a kernel without DS instructions.

Tensor DMA is mentioned only in the output section (`docs/plugins.md:371`). On gfx1250 it is the main LDS writer: the bf16 TN 2048³ kernel fills LDS with five `tensor_load_to_lds` and issues 422 `ds_load_b128`, and only the loads appear in the report. Unlike the global loads to LDS, which are counted and flagged `unmodelled`, tensor DMA leaves no trace at all.

[`6336f78d30e`](https://github.com/newling/rocm-systems/commit/6336f78d30ebcb05eed098c6e7f2e12c0e5a2b2e) adds an opening paragraph that states the supported targets and configurations, what happens on other targets, and the tensor DMA blind spot. It also cites [HipKittens](https://arxiv.org/abs/2511.08083) (Appendix D.2, Table 5), which measured `ds_read_b64`, `b96` and `b128` and `ds_write_b64` on MI355X with the same counter method; its phases and bank counts agree with the PR's gfx950 table. The title could name the targets as well.

## Suggestions

### The gfx950 table repeats its fallback

`gfx950_fallback()` (`bank_model.cpp:45`) returns the same period and phase function as `kGfx950` (`bank_model.cpp:28`) for every row, given the row's direction, request size and address-set count. The 23-row table only decides whether `inferred` is false, and a later change to one copy would silently disagree with the other. [`6cbf769e009`](https://github.com/newling/rocm-systems/commit/6cbf769e00944651d2d8ea7fe1b0569b2f553fc7) keeps the opcode names as a list of measured opcodes and derives every row from one function. All 30 model tests pass, and the gfx950 records of all 15 hipBLASLt problems are unchanged.

### Key opcode rules on the decoded operation

`onAmdgpuMemoryAccessRouted` receives the `Instruction` but ignores it (`plugin.cpp:153`). Opcodes are classified by mnemonic strings instead: substring checks in `addresses_no_lds` (`plugin.cpp:64`), prefix checks in `gfx1250_plain` (`bank_model.cpp:359`), and the measured lists (`bank_model.cpp:273`). The race detector already identifies the DS permutes and swizzle by `inst.amdgpu_operation()` (`race_detector/plugin.cpp:1589`). Keying these rules on `amdgpu::Operation` would turn a misspelled name into a compile error instead of a silent `inferred`. It would also make variants explicit: `ds_read_u16_d16_hi` is currently `inferred`, although it moves the same bytes as the measured `ds_read_u16`, and its hipBLASLt kernels matched the hardware counter exactly.

### Report the kernel identity once per dispatch

Every PC record repeats `kernel_name` and `kernel_symbol`, which are about 1.5 KB each for hipBLASLt kernels. They make up 82% of the bytes of a gfx950 bf16 NT 2048³ log (643 KB of 786 KB). The dispatch record already carries them, and the PC records carry `dispatch_id`. Since the schema is `v1`, this is easiest to change before it ships.

### Say when a target is not observed

A single message when the plugin first meets a dispatch it cannot model (for example, "lds-banks: gfx942 is not supported; its dispatches are not reported") would separate "no conflicts" from "not observed", without bringing back the empty records the earlier review removed.

### Flag tensor DMA as unmodelled where it is visible

If tensor DMA instructions reach the plugin through an existing hook, counting their issues per PC with `unmodelled: true`, as the global loads to LDS are, would show readers that a gfx1250 kernel writes LDS by a path the model does not cost.

### Take transferred bytes from the pipeline

`bound_to_allocation` (`plugin.cpp:78`) recomputes the LDS pipeline's per-target transfer granule (`memory_pipeline.cpp:2189`). If the observation reported the bytes each lane actually transferred, the plugin would need no copy of that rule, and the rule could not drift for the plugin alone.

### Make the measurements reproducible and extend them

The measurement section describes the method, but the PR includes no kernels, scripts or raw data, so the tables cannot be rechecked or extended. Counting the decoded DS opcodes, 97 of 126 on gfx950 and 80 of 128 on gfx1250 have no measured row and take a fallback. On gfx950 that includes every atomic and the `ds_read_b64_tr_b4`, `ds_read_b64_tr_b8` and `ds_read_b96_tr_b6` transposes used by low-precision GEMMs.

On gfx950 the counter makes the full set practical: a per-opcode generated kernel, a lane-pair search at separations of 16, 32 and 64 dwords, and then random address patterns with random lane masks, requiring the model to match `SQ_LDS_BANK_CONFLICT` exactly. Recorded patterns and counter values could then become model test fixtures that need no GPU.

On gfx1250, a few measurements would test assumptions the current layouts cannot:

- The atomic layouts vary how many lanes share one bank, not which banks they use. Pairs of atomic lanes at every separation from 1 to 63 dwords, for example for `ds_add_u32` and `ds_add_f32`, would test the model's assumption that all 64 banks are independent for every atomic.
- Two store lanes at the same dword would show whether stores broadcast as loads do. The model treats every same-dword access as a broadcast.

rocprofiler-sdk in the tested build defines no LDS bank-conflict counter for gfx1250, although it exposes 53 counters in the gfx1250 TCP block. It would be worth asking whether the hardware has such an event. If it does, gfx1250 could be validated the way gfx950 is above.

### Smaller points

- `json_string` (`plugin.cpp:24`) is a third way of escaping JSON among the plugins; `throughput/plugin.cpp:16` and `instruction_mix/plugin.cpp:21` each define `json_escape`.

## Commentary

The gfx950 result is worth passing to the hipBLASLt maintainers: the conflicts are confirmed on hardware for the default heuristic solutions of common f16 and bf16 shapes, and the plugin names the lanes and offsets to fix.

## Appendix: hardware comparison

For each problem, with `$PREFIX` the installed develop build:

```bash
$PREFIX/bin/rocprofv3 --pmc SQ_LDS_BANK_CONFLICT SQ_INSTS_LDS \
  --kernel-include-regex '^Cijk_A' --output-format csv -d out -o pmc -- \
  $PREFIX/bin/hipblaslt-bench -m 1024 -n 1024 -k 1024 --transA N --transB T \
  --a_type f16_r --b_type f16_r --c_type f16_r --d_type f16_r --compute_type f32_r \
  --algo_method index --solution_index 67165 -i 1 -j 0
```

The emulated side runs the same `hipblaslt-bench` arguments under `rocjitsu --config <config with "lds-banks">`. Compare the `Cijk_A` dispatch record's `extra_cycles` and `issues` with the two counters.
