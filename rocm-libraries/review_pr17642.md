> This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed:** [ROCm/rocm-libraries#17642](https://github.com/ROCm/rocm-libraries/pull/17642)

- **Reviewed head:** [`bc67683e8fd`](https://github.com/ROCm/rocm-libraries/commit/bc67683e8fd79c481a23039f2aa91a9524ff5cef)
- **Base:** `develop` at merge base `34648e979ba`
- **Scope:** independent review of the one changed file, `tensilelite/Tests/unit/test_pure_gemm_arg_bit.py`, and of the harness code it relies on (`canonicalize_asm`, `emit_kernels_from_config`). The PR's comments were not read.
- **Suggestion branch:** [`review/pr17642-suggestions`](https://github.com/newling/rocm-libraries/tree/review/pr17642-suggestions), based on the reviewed head ([changes](https://github.com/newling/rocm-libraries/compare/bc67683e8fd79c481a23039f2aa91a9524ff5cef...b350ca83e8cfc6b74a3e823ebbaa1061f1547200))

| Item | Commit |
| --- | --- |
| Share the label-suffix renaming in `codegen_harness` | [`b350ca83e8c`](https://github.com/newling/rocm-libraries/commit/b350ca83e8cfc6b74a3e823ebbaa1061f1547200) |

## Tests

Host-only, with `rocisa` built from the merge base and ROCm 7.2 `amdclang++`. At the reviewed head, `test_pure_gemm_arg_bit.py` gives 20 passed. On the suggestion branch, `test_pure_gemm_arg_bit.py` and `test_arch_steppings.py` together give 961 passed, and root `pre-commit` passes on the changed files. A mutation that restores the harness's canonical output (`canonical=True`, no `_stableLabels`) fails all three `test_bit_only_adds_code` cases.

## Summary

The diagnosis is right. `canonicalize_asm` renames only `[A-Z0-9]{16}` suffixes, and `_UNIQUE` then renamed whatever was left, so one label could take two different canonical forms depending on whether its random suffix happened to contain a lowercase letter. Renaming every suffix once, before `canonicalize_asm`, removes that dependency, and the two forced cases reproduce the rare shape on each side deterministically rather than waiting for a 1-in-6,000 draw. The `counts` assertion makes the forcing helper prove that it rewrote something in both emits, so a future rename of `label_skipCBPreSignal` can't turn the forced cases into copies of the random one.

The first-appearance numbering in `_stableLabels` can only fail in the safe direction. If the bit kernel ever introduced a 16-character-suffixed label ahead of the others, every later label would be numbered differently and the removed-line assertion would fail, so the test can't pass by misaligning labels.

## Actionable items

None.

## Suggestions

### Share the label-suffix renaming in `codegen_harness`

[`test_pure_gemm_arg_bit.py:83`](https://github.com/ROCm/rocm-libraries/blob/bc67683e8fd79c481a23039f2aa91a9524ff5cef/projects/hipblaslt/tensilelite/tensilelite/Tests/unit/test_pure_gemm_arg_bit.py#L83) and [`test_arch_steppings.py:677`](https://github.com/ROCm/rocm-libraries/blob/bc67683e8fd79c481a23039f2aa91a9524ff5cef/projects/hipblaslt/tensilelite/tensilelite/Tests/unit/test_arch_steppings.py#L677)

`_stableLabels` is now an identical copy, comment included, of the helper in `test_arch_steppings.py`, and both call it immediately before `canonicalize_asm` from `codegen_harness`. The harness comment just above `canonicalize_asm` still says the emitter's suffix is `[A-Z0-9]`, which is the assumption that caused this flake. Keeping the comparison helper beside `canonicalize_asm` gives the next test that compares two emits one obvious function to use, and puts the explanation of the two suffix shapes in one place.

[`b350ca83e8c`](https://github.com/newling/rocm-libraries/commit/b350ca83e8cfc6b74a3e823ebbaa1061f1547200) adds `stable_labels` to `codegen_harness.py`, documents that it also renames fixed 16-character names and so is for emit-to-emit comparison rather than goldens, corrects the harness comment, and switches both tests to it. `canonicalize_asm` and every golden are unchanged.

## Commentary

Two other tests still handle the same suffix with their own patterns: `test_segment_interleave_policy.py:886` and `characterization/_codegen/test_mx_scale_vgpr_interleave_gfx1250_char.py:214`. Both target only `skipCBPreSignal` and already accept mixed case, so they don't share this flake. The deterministic-suffix fix in StinkyTofu that the description mentions would make all of these helpers unnecessary.
