This is a review from an agent with an automatic prompt from the reviewer

**PRs reviewed:** [ROCm/rocm-libraries#17231](https://github.com/ROCm/rocm-libraries/pull/17231) and [ROCm/rocm-libraries#17273](https://github.com/ROCm/rocm-libraries/pull/17273)

## PR #17231 — Optional size output for preference reads

Independent review of submitted head `0090847ee13` against diff base `0ce886b7b2a`. The PR merged as `e59c2871ee2`, which carries the same getter and regression-test changes into #17273. The review branch points at the submitted head. [Review branch](https://github.com/newling/rocm-libraries/tree/review/pr17231-suggestions)

### Tests

A host-only build of the submitted head read back distinct values for all ten attributes with and without `sizeWritten`. It also rejected short buffers and zero-size queries. The Windows gfx110X job ran and passed the checked-in `aux_matmul_pref_get_attr_bad_arg` regression in the standard tier. [GitHub check log](https://github.com/ROCm/rocm-libraries/actions/runs/47214618079/job/144669885765)

### Summary

A caller who already knows the attribute's size can read the value and omit `sizeWritten`. The three affected preference branches now guard the optional write after checking the buffer length, matching the seven grouped-GEMM hint branches. The regression uses a correctly typed buffer and a nonzero expected value for each attribute, so an omitted copy fails the test even if the function reports success. [Getter changes](https://github.com/ROCm/rocm-libraries/pull/17231/files) · [Typed regression](https://github.com/ROCm/rocm-libraries/blob/0090847ee13fd83e0e9ddacd7b7591e0a5321cc5/projects/hipblaslt/clients/common/include/testing_auxiliary.hpp#L1336-L1358)

### Actionable items

None.

### Suggestions

The preference getter's parameter description could state directly that `sizeWritten` may be null on a read with a nonzero buffer size. The #17273 suggestion documents this alongside successful size queries. [Public declaration](https://github.com/ROCm/rocm-libraries/blob/0090847ee13fd83e0e9ddacd7b7591e0a5321cc5/projects/hipblaslt/library/include/hipblaslt/hipblaslt.h#L1544-L1573) · [`85191ea4efe`](https://github.com/newling/rocm-libraries/commit/85191ea4efe25f7548be9bf468f03596a00ff5aa)

## PR #17273 — Zero-byte attribute size queries

Independent review of the full diff at `7ad7d71f3f9` against `e59c2871ee2`, the squash commit for #17231. The suggestion branch starts at the submitted head. [Suggestion branch](https://github.com/newling/rocm-libraries/tree/review/pr17273-full-suggestions) · [Review changes](https://github.com/newling/rocm-libraries/compare/7ad7d71f3f93db1aee676e5cf2457a010774d378...85191ea4efe25f7548be9bf468f03596a00ff5aa)

### Tests

The five size-query cases were run locally with host-only builds. Four failed against the prerequisite library, and all five passed on the submitted head and the suggestion branch. Direct probes verified reads of all ten preference attributes with and without `sizeWritten`, including rejection of short buffers, and exercised scalar and pointer attributes on the emulation descriptor. The cited gfx94X standard shard passed the new layout case and the inherited preference regression. [GitHub check log](https://github.com/ROCm/rocm-libraries/actions/runs/47439325334/job/145491337194)

### Summary

The three getters now answer a size query using the attribute's storage width. The tests cover both null and non-null value buffers, use a sentinel to detect writes during a query, and check rejection of unknown attributes. The preference getter keeps the result from #17231: a caller with a sufficiently large buffer can omit `sizeWritten` on the value read. [Size-query regression](https://github.com/ROCm/rocm-libraries/blob/7ad7d71f3f93db1aee676e5cf2457a010774d378/projects/hipblaslt/clients/tests/unit/attribute_size_query_gtest.cpp#L131-L238)

### Actionable items

#### Honor the byte-buffer interface on the second call

The preference getter casts three value buffers to typed pointers and stores through them. The layout getter copies the value correctly, then its logging arguments re-read the buffer through an `int32_t*`. A byte slice of the reported length can have an unaligned address. Both operations produced alignment errors under UBSan, and aligning the test buffer hid the problem. The typed accesses predate this PR. Commit `a6514114c64` uses byte copies for all four affected operations and exercises unaligned buffers in the size-query suite. With the updated test, the submitted library failed the preference and layout cases under UBSan. The suggestion library passed all five. [Layout logging](https://github.com/ROCm/rocm-libraries/blob/7ad7d71f3f93db1aee676e5cf2457a010774d378/projects/hipblaslt/library/src/amd_detail/rocblaslt/src/rocblaslt_auxiliary.cpp#L1794-L1804) · [Preference stores](https://github.com/ROCm/rocm-libraries/blob/7ad7d71f3f93db1aee676e5cf2457a010774d378/projects/hipblaslt/library/src/amd_detail/rocblaslt/src/rocblaslt_auxiliary.cpp#L3232-L3309) · [Aligned test buffer](https://github.com/ROCm/rocm-libraries/blob/7ad7d71f3f93db1aee676e5cf2457a010774d378/projects/hipblaslt/clients/tests/unit/attribute_size_query_gtest.cpp#L137-L156) · [`a6514114c64`](https://github.com/newling/rocm-libraries/commit/a6514114c64d702db81be2e56132ee776093c746)

#### Resolve the testing guide conflict with develop

Both sides update the sentence introducing the host-unit test table. Commit `52420b235da` takes the wording from `develop` and preserves the new size-query row. A trial merge with `e82687ddb5e` then succeeded, and its resulting table and build list contain the new tests from both sides. [Submitted guide](https://github.com/ROCm/rocm-libraries/blob/7ad7d71f3f93db1aee676e5cf2457a010774d378/projects/hipblaslt/TESTING.md#L248-L274) · [Develop guide](https://github.com/ROCm/rocm-libraries/blob/e82687ddb5e617b06d21be5c1c3769ddeaa3549c/projects/hipblaslt/TESTING.md#L248-L276) · [`52420b235da`](https://github.com/newling/rocm-libraries/commit/52420b235dad144cf3506c6658a01d0574d584b6)

#### Describe both successful calls in the public header

The layout and preference return-value docs describe success only as writing a value, and say the supplied size must match internal storage. The implementations accept spare capacity for every preference attribute and most layout attributes. Layout `BATCH_MODE` requires an exact size on a value read. The emulation return-value list also leaves it ambiguous whether null `buf` is valid for a size query. Commits `85191ea4efe` and `1a8b8a2975c` document both modes, the optional `sizeWritten` on reads, and the layout exception. [Layout declaration](https://github.com/ROCm/rocm-libraries/blob/7ad7d71f3f93db1aee676e5cf2457a010774d378/projects/hipblaslt/library/include/hipblaslt/hipblaslt.h#L1218-L1248) · [Preference declaration](https://github.com/ROCm/rocm-libraries/blob/7ad7d71f3f93db1aee676e5cf2457a010774d378/projects/hipblaslt/library/include/hipblaslt/hipblaslt.h#L1544-L1573) · [Emulation declaration](https://github.com/ROCm/rocm-libraries/blob/7ad7d71f3f93db1aee676e5cf2457a010774d378/projects/hipblaslt/library/include/hipblaslt/hipblaslt.h#L1863-L1886) · [`85191ea4efe`](https://github.com/newling/rocm-libraries/commit/85191ea4efe25f7548be9bf468f03596a00ff5aa) · [`1a8b8a2975c`](https://github.com/newling/rocm-libraries/commit/1a8b8a2975cbfca161475b4132bd50e521852f01)

### Suggestions

The emulation getter can select the field in the switch and use one successful zero-byte return after validating the attribute. Commit `18588da546a` uses that structure and keeps one copy for value reads. [Emulation getter](https://github.com/ROCm/rocm-libraries/blob/7ad7d71f3f93db1aee676e5cf2457a010774d378/projects/hipblaslt/library/src/amd_detail/rocblaslt/src/rocblaslt_auxiliary.cpp#L1091-L1143) · [`18588da546a`](https://github.com/newling/rocm-libraries/commit/18588da546a0039470b03e7bafba2293075eb3c5)

### Reproducing the alignment check

Use the `attribute_size_query_gtest.cpp` hunk from `a6514114c64` with the submitted library to observe both errors. Compile `rocblaslt_auxiliary.cpp` with Clang's `-fsanitize=alignment -fno-sanitize-recover=all` and link the UBSan runtime. Run the cases separately because either report terminates the process.

```sh
for test in smoke_PreferenceReportsEverySize smoke_MatrixLayoutReportsEverySize; do
  HIPBLASLT_LOG_MASK=16 "$BUILD_DIR/clients/hipblaslt-test-hostunit" \
    --gtest_filter="HostUnitAttributeSizeQuery.$test"
done
```
