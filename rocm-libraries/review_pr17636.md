> This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed:** [ROCm/rocm-libraries#17636](https://github.com/ROCm/rocm-libraries/pull/17636)

- **Reviewed head:** [`9af5dfd101f`](https://github.com/ROCm/rocm-libraries/commit/9af5dfd101f2d777cd50a98ba21d97ac61704da7)
- **Base:** `develop`
- **Scope:** independent review of both changed files (`docs/reference/ext-reference.rst` and `docs/reference/data-type-support.rst`), checking each documented rule against the library source. The PR's comments were not read.
- **Suggestion branch:** none. No changes are suggested.

## Tests

No local docs build. The four Sphinx labels the new text links to (`grouped-gemm`, `hipblaslt-data-type-support`, `datatypes`, and `api-reference` nearby) exist at the reviewed head. The one failing CI job, a host-ASAN test lane, can't be affected by a documentation-only change.

## Summary

The PR replaces "It shares the same class with normal GEMM" with rules that hold as kernels are added: grouped GEMM has its own, smaller, architecture-dependent kernel set, the grouped heuristic is the way to ask whether a problem is supported, and two settings select kernels that callers otherwise miss. Dropping the generated per-architecture table is a sound choice. The table would have tied every logic-file PR to a docs page.

Each rule matches the code:

- `Gemm` and `GroupedGemm` both derive from `GemmInstance` ([`hipblaslt-ext.hpp:695`](https://github.com/ROCm/rocm-libraries/blob/9af5dfd101f2d777cd50a98ba21d97ac61704da7/projects/hipblaslt/library/include/hipblaslt/hipblaslt-ext.hpp#L695) and [`:914`](https://github.com/ROCm/rocm-libraries/blob/9af5dfd101f2d777cd50a98ba21d97ac61704da7/projects/hipblaslt/library/include/hipblaslt/hipblaslt-ext.hpp#L914)).
- `hipblasLtMatmulAlgoGetHeuristic` sends any layout with `HIPBLASLT_BATCH_MODE_GROUPED` to `rocblaslt_grouped_matmul_algo_get_heuristic`, which, once `validateGrouped` accepts the problem, reports success and only appends the solutions it finds. `GemmInstance::algoGetHeuristic` documents the same "success, possibly empty" contract. So "success with no algorithms" is the right signal to describe.
- For mixed-width inputs, `roc2TensileComputeInputTypeA/B` in `tensile_host.cpp` use the narrower input type unless the compute type names one, and `rocblaslt_compute_f32_fast_f16` maps both to `Half`. That is the f16 x 8-bit float rule.
- `HIPBLASLT_MATMUL_MATRIX_SCALE_BLK32_UE8M0_32_8_EXT` is documented in `hipblaslt.h` as the pre-swizzled layout, and `GemmEpilogue::setScalingAType`/`setScalingBType` are the extension-API setters the text names.

The description's probe across five architectures covers what the source can't show: which combinations the shipped logic files actually provide.

## Actionable items

None.

## Suggestions

None.

## Commentary

The gfx950 bullet is the one statement tied to current tuning state rather than to a rule, which the description acknowledges. Its wording, "On gfx950, grouped kernels for MX block-scaled FP8 and FP4 inputs use pre-swizzled scales", is accurate today and easy to find if a VEC32 grouped kernel is added later.
