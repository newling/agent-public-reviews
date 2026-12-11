> This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed:** [ROCm/rocm-libraries#17696](https://github.com/ROCm/rocm-libraries/pull/17696)

- **Reviewed head:** [`7fdf1997491`](https://github.com/ROCm/rocm-libraries/commit/7fdf19974915c313321f9b95fed0082204727e64)
- **Base:** `develop`
- **Scope:** independent review of the one changed file, `projects/hipblaslt/tensilelite/TESTING.md`. I checked each changed statement against `tox.ini`, `test_categories.yaml`, `therock-multi-arch-ci.yml` and `gfx1250_hipblaslt_tensilelite_test.yml` at the reviewed head. Math CI's Jenkins configuration is internal, so the `preliminary` stage order is taken from the existing document and the linked run. The PR's comments were not read.
- **Suggestion branch:** [`review/pr17696-suggestions`](https://github.com/newling/rocm-libraries/tree/review/pr17696-suggestions), based on the reviewed head ([changes](https://github.com/newling/rocm-libraries/compare/7fdf19974915c313321f9b95fed0082204727e64...6e30206c616d814f0ac03b2672a19ecb34ec3fea))

| Item | Commit |
| --- | --- |
| Say which lanes run the GPU-guarded unit tests | [`6e30206c616`](https://github.com/newling/rocm-libraries/commit/6e30206c616d814f0ac03b2672a19ecb34ec3fea) |

## Tests

`git diff --check` passes on both revisions. The failing `TensileLite coverage / Linux` job on this PR fails while building `rocisa` (`RocisaHwInstMappings.hpp: error: hardware instruction 'global_load_b128' not found in Gfx1251`) before any test runs. The host-ASAN build failures are also in compiled code. A Markdown-only change can't cause either.

## Summary

The rewrite replaces several statements that no longer match the configuration with ones that do:

- `[testenv:unit]` really is two pytest passes, `-m 'not gpu'` then `-m gpu`, and tox stops at the first failing command, so a host failure does skip the GPU roundtrips.
- `[testenv:py3]` runs `rocisa/test` before building the client and running the GEMM selection.
- The gfx950 family override in `therock-multi-arch-ci.yml` adds only `test:hipblaslt` and `test:hipsparselt`, so the old claim that gfx950 runs `tensilelite-common` per PR was wrong.
- `quick` and `standard` in `test_categories.yaml` both exclude `gpu`, and `comprehensive`/`full` don't.
- `gfx1250_hipblaslt_tensilelite_test.yml` runs on eligible PRs and nightly.

The removed fail-fast paragraph was also wrong for the coverage lanes, since `[testenv:coverage-unit]` sets `ignore_errors = true` and runs every pass. The new table is easier to use because it says what each lane selects instead of only where it runs.

## Actionable items

None.

## Suggestions

### Say which lanes run the GPU-guarded unit tests

[`TESTING.md:199`](https://github.com/ROCm/rocm-libraries/blob/7fdf19974915c313321f9b95fed0082204727e64/projects/hipblaslt/tensilelite/TESTING.md#L199)

The suite-size paragraph, outside the changed hunks, still says the whole tree, GPU-guarded tests included, "run[s] in four separate CI lanes". The corrected lane table now says Component CI skips the roundtrips without hardware and TheRock's PR tiers exclude `gpu`. [`6e30206c616`](https://github.com/newling/rocm-libraries/commit/6e30206c616d814f0ac03b2672a19ecb34ec3fea) changes the sentence to "Four CI lanes run the host tests, and only some of them run the GPU-guarded ones" and keeps the link to the table.
