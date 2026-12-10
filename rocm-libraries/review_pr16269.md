> This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed:** [ROCm/rocm-libraries#16269](https://github.com/ROCm/rocm-libraries/pull/16269)

- **Reviewed head:** [`bae9e1950ff`](https://github.com/ROCm/rocm-libraries/commit/bae9e1950ff997a1db3e5aa59847ecd78e1bc25a)
- **Base:** [`2d398ea25d8`](https://github.com/ROCm/rocm-libraries/commit/2d398ea25d8), the merged #17419 (pin bump to `10.4.0a20261207`) this PR was stacked on
- **Scope:** independent review of the PR's own ten commits (16 files), focused on design simplifications as requested. Correctness was checked where the design items depend on it. The later stack PRs were read only to check whether they use the APIs changed here (they don't use `_enum_registry` or the parser). Existing PR discussion was not an input.
- **Suggestion branch:** [`review/pr16269-suggestions`](https://github.com/newling/rocm-libraries/tree/review/pr16269-suggestions), based on the reviewed head ([changes](https://github.com/newling/rocm-libraries/compare/bae9e1950ff997a1db3e5aa59847ecd78e1bc25a...6decade887c56bd8b4be2d13a1eadc029b7aefbd))

| Item | Commit |
| --- | --- |
| Python enum names aren't checked against the C names | [`c2f40e38b0b`](https://github.com/newling/rocm-libraries/commit/c2f40e38b0bebcb11a9105c3d8b98a395fea37f1) |
| The fused all-to-all bindings never compile | [`156f5e5235b`](https://github.com/newling/rocm-libraries/commit/156f5e5235b2abf204af72ce792cfaaad3abe51b) |
| The parser handles input it never receives | [`6e5eee82864`](https://github.com/newling/rocm-libraries/commit/6e5eee828640a933738a1a9acd3adaad9466878d) |
| Statuses are listed three times | [`6decade887c`](https://github.com/newling/rocm-libraries/commit/6decade887c56bd8b4be2d13a1eadc029b7aefbd) |

Together the four commits remove 446 lines (354 added, 800 removed). `enums.cpp` goes from 569 to about 320 lines, `_coverage.py` drops its comment, guard, CRLF and expression-evaluation code (including the `eval` call), and `test_errors.py` loses its second header parser.

## Tests

The bindings were built with `pip install` against the pinned nightly `10.4.0a20261207` (CPU wheels plus the gfx1201 device wheel) and run on a gfx1201 host. Reviewed head: 211 passed, 10 skipped. Suggestion head: 188 passed, 10 skipped; the difference is per-enum value checks and parser cases removed in the third item. Pre-commit and `git diff --check` pass over the suggestion branch's changes. Each item's evidence (a mutation or a before/after comparison) is given in that item. On the PR, the four bindings lanes pass; the gfx950 HOST_ASAN hipBLASLt and hipSPARSELt test jobs fail, but this PR changes nothing they build.

## Summary

The PR binds every value of hipBLASLt's public enums and makes completeness a test: the headers the bindings were built against are run through the build's own preprocessor and compared with what `_core` registered, minus an allow-list where every entry has a reason. Moving enum upkeep to the pin-bump PR and dropping the header triggers from the bindings lanes is a good simplification. It removes the one place where hipBLASLt developers had to think about the bindings, and makes the CI trigger match what the lanes actually build against. The "deliberate red" error message, which says exactly which line to add, is worth keeping.

The design wins are mostly about letting each fact have one owner. The compiler already owns each value's number, and the C name already determines the Python name. The preprocessor has already removed comments and `#if`s. `status.hpp` and the `Status` binding hold the same list. The PR builds machinery that re-derives or re-checks each of these. Meanwhile the one thing a caller actually types, the Python name, is the one thing nothing checks.

## Actionable items

### Python enum names aren't checked against the C names

[`csrc/enums.cpp:37`](https://github.com/ROCm/rocm-libraries/blob/bae9e1950ff997a1db3e5aa59847ecd78e1bc25a/projects/hipblaslt/python/csrc/enums.cpp#L37)

Each `reg(e, "<C enum>", "<Python name>", <C value>)` call gives the Python name as a separate string. The coverage tests check that the C name is in the header and that the registered number matches it. `test_python_enum_matches_the_registry` compares the Python enum with the registry, but both come from the same `reg` call, so it can't disagree with itself. Nothing compares the Python name with the C name.

Counterexample: exchanging the Python names on the `RELU` and `GELU` lines ([line 110](https://github.com/ROCm/rocm-libraries/blob/bae9e1950ff997a1db3e5aa59847ecd78e1bc25a/projects/hipblaslt/python/csrc/enums.cpp#L110)) builds, and the full CPU suite still passes (209 passed), with `int(Epilogue.RELU) == 32`, GELU's value. A caller asking for ReLU would silently get GELU. That is the failure the PR's motivation describes ("every call that uses it is quietly wrong"), on the Python side of the binding.

Every bound name is already the C name with a per-enum prefix removed (one exception: `MatrixLayoutAttr`'s `GROUPED_*` values drop only `HIPBLASLT_`). In [`c2f40e38b0b`](https://github.com/newling/rocm-libraries/commit/c2f40e38b0bebcb11a9105c3d8b98a395fea37f1) each enum names its prefixes once, and the Python name is derived from the stringified C value. The binding is `Enum<hipblasLtEpilogue_t> e(m, "Epilogue", "hipblasLtEpilogue_t", {"HIPBLASLT_EPILOGUE_"})` followed by `ENUM_VALUE(e, HIPBLASLT_EPILOGUE_RELU);` lines. A mismatched name can no longer be written. A value without one of its enum's prefixes fails at import (`ImportError: HIPBLASLT_EPILOGUE_DEFAULT has none of hipblasLtEpilogue_t's prefixes`), and a value of the wrong enum type doesn't compile. This also replaces the `#define reg` macro that shadows the function of the same name. The registry built from the suggestion is identical to the reviewed head's for all 169 values, except that GemmType's keys no longer carry the `hipblaslt_ext::GemmType::` scope the test used to strip.

### The fused all-to-all bindings never compile

[`csrc/enums.cpp:240`](https://github.com/ROCm/rocm-libraries/blob/bae9e1950ff997a1db3e5aa59847ecd78e1bc25a/projects/hipblaslt/python/csrc/enums.cpp#L240) and [line 525](https://github.com/ROCm/rocm-libraries/blob/bae9e1950ff997a1db3e5aa59847ecd78e1bc25a/projects/hipblaslt/python/csrc/enums.cpp#L525)

Four enum blocks and two `MatmulDescAttr` values sit under `#if HIPBLASLT_HAS_GEMM_A2A_FUSION`. The pinned nightly defines that macro as 0. #17289, which is in this PR's base, removed it and moved the API to the opt-in `hipblaslt-experimental-gemm-a2a.h` under `HIPBLASLT_EXPERIMENTAL_` names. So these lines compile against neither the pinned headers nor the next nightly's, and the names they use no longer exist. The coverage tests can't notice, because they read the preprocessed headers, where the guarded values aren't present either. The docs describe an opt-in-guard workflow that has no remaining user: the `TESTING.md` upkeep steps, the "Opt-in values" bullet in `DESIGN.md`, the README sentence, and the `test_enums.py` docstring. The #16272 review noted the same dead blocks there.

[`156f5e5235b`](https://github.com/newling/rocm-libraries/commit/156f5e5235b2abf204af72ce792cfaaad3abe51b) removes the blocks and the opt-in guidance. `DESIGN.md` now says instead that enums in the experimental headers aren't bound, because `hipblaslt.h` and `hipblaslt-ext.hpp` don't include them. Binding the experimental API would be a separate change, made against its own opt-in header.

## Suggestions

### Read only names from the preprocessed headers

[`src/hipblaslt/_coverage.py:123`](https://github.com/ROCm/rocm-libraries/blob/bae9e1950ff997a1db3e5aa59847ecd78e1bc25a/projects/hipblaslt/python/src/hipblaslt/_coverage.py#L123)

The coverage tests always parse `-E -P` output ([`test_enums.py:31`](https://github.com/ROCm/rocm-libraries/blob/bae9e1950ff997a1db3e5aa59847ecd78e1bc25a/projects/hipblaslt/python/tests/test_enums.py#L31)), where the preprocessor has already removed comments and resolved every `#if`. `subprocess.run(text=True)` also normalizes line endings. So the parser's comment stripping (the brace-in-a-comment case that motivated it), its `#if HIPBLASLT_HAS_...` guard tracking and the `guard` field, and its CRLF handling only ever run in `test_coverage_parser.py`. On the pinned headers, the preprocessed text contains only `#pragma GCC` lines and `//` inside deprecation-message strings.

Value evaluation (`_eval`, including its `eval` call, hex and expression handling, and back-references) feeds only `test_bound_values_match_the_header`. That test compares each number the compiler took from the header enumerator with the parser's reading of the same header, so it can only find parser bugs.

[`6e5eee82864`](https://github.com/newling/rocm-libraries/commit/6e5eee828640a933738a1a9acd3adaad9466878d) reduces `parse_enums` to returning enumerator names for the preprocessed text. It also reduces the registry to C names, replaces the value check with a check that each binding's C enum label is right, and drops the self-comparison test from the first item. On the pinned headers, the new parser returns the same 18 enums with the same names as the reviewed one. This is a separate commit so it can be taken or left independently of the first two.

### Statuses are listed three times

[`csrc/status.hpp:23`](https://github.com/ROCm/rocm-libraries/blob/bae9e1950ff997a1db3e5aa59847ecd78e1bc25a/projects/hipblaslt/python/csrc/status.hpp#L23), [`csrc/enums.cpp:93`](https://github.com/ROCm/rocm-libraries/blob/bae9e1950ff997a1db3e5aa59847ecd78e1bc25a/projects/hipblaslt/python/csrc/enums.cpp#L93), [`tests/test_errors.py:21`](https://github.com/ROCm/rocm-libraries/blob/bae9e1950ff997a1db3e5aa59847ecd78e1bc25a/projects/hipblaslt/python/tests/test_errors.py#L21)

`status.hpp` names statuses by number "so the bindings still compile against an installed hipblas-common.h that predates a status named here". `enums.cpp` now binds every status by enumerator, so that is no longer possible, and the reason for the numbers is gone. A new status needs two hand-kept entries, and `test_errors.py` reads the header a third time with its own regex. The `TESTING.md` upkeep list gives these as alternatives, but a new status needs both.

[`6decade887c`](https://github.com/newling/rocm-libraries/commit/6decade887c56bd8b4be2d13a1eadc029b7aefbd) keeps one table in `status.hpp`, written with enumerators. Error messages and Python's `Status` both come from it. The generic coverage test checks it against the header: dropping `HIPBLAS_STATUS_INVALID_ENUM` from the table fails `test_every_value_is_bound_or_allowed[hipblasStatus_t]`. `test_errors.py` runs every bound status through `_raise_test_status`. `status_name` and the test hook still take an `int`, which keeps the existing guarantee that an out-of-range value is never stored in a `hipblasStatus_t`.

## Scope decisions

### Whether the allow-list should record hipBLASLt's type support

[`src/hipblaslt/_coverage.py:84`](https://github.com/ROCm/rocm-libraries/blob/bae9e1950ff997a1db3e5aa59847ecd78e1bc25a/projects/hipblaslt/python/src/hipblaslt/_coverage.py#L84)

Most of `ALLOWED_MISSING` (14 complex types, 7 integer types, `HIP_R_8F_UE8M0` and 8 compute types) exists because hipBLASLt doesn't accept those HIP and hipBLAS values. That is a fact about hipBLASLt's sources, not its headers, so the coverage test can't keep it current. When hipBLASLt starts accepting one of these values, no header changes, the test stays green, and `DataType` silently lacks it. The other entries (sentinels, values marked "Not supported yet") are header facts and don't have this problem. There are two reasonable choices:

1. Bind every value of `hipDataType` and `hipblasComputeType_t`, and leave rejection to hipBLASLt's status codes or the bindings' own validation in the later PRs. The allow-list shrinks to header facts, and nothing needs to track support.
2. Keep the support-based exclusions, and say in `_coverage.py` that someone must update them when hipBLASLt adds support for a type, since no test will flag it.

This changes the Python API surface, so it is left to the author and not implemented.

## Appendix: unchecked-name probe

From the reviewed head, with the bindings built against the pinned nightly as in `scripts/ci_lane.sh`:

```sh
sed -i 's/"hipblasLtEpilogue_t", "RELU", HIPBLASLT_EPILOGUE_RELU)/"hipblasLtEpilogue_t", "GELU", HIPBLASLT_EPILOGUE_RELU)/; s/"hipblasLtEpilogue_t", "GELU", HIPBLASLT_EPILOGUE_GELU)/"hipblasLtEpilogue_t", "RELU", HIPBLASLT_EPILOGUE_GELU)/' projects/hipblaslt/python/csrc/enums.cpp
python -m pip install projects/hipblaslt/python
cd "$OUTSIDE_SRC_DIR" && python -m pytest "$SRC_DIR/projects/hipblaslt/python/tests" -m "not gpu" -q   # all pass
python -c "import hipblaslt._core as c; print(int(c.Epilogue.RELU))"                                 # 32, GELU's value
```
