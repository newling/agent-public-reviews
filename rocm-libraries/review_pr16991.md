> This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed:** [ROCm/rocm-libraries#16991](https://github.com/ROCm/rocm-libraries/pull/16991)

**Reviewed head:** `c606f5ba9545` (merge base with `develop`: `de0e431e0948`)

**Review scope:** Independent review of all 8 changed files and their surrounding CI trigger, workflow, and `TensileLogic --check-all` wiring.

**Suggestion branch:** [`review/pr16991-suggestions`](https://github.com/newling/rocm-libraries/tree/review/pr16991-suggestions), based on `c606f5ba9545`

| Commit | Item |
| --- | --- |
| [`568cb8d303e`](https://github.com/newling/rocm-libraries/commit/568cb8d303ec3fff5ecacdc54f707f262e0e2f93) | 1. Import scan misses package star imports and re-exported imports |
| [`8a3dee51f59`](https://github.com/newling/rocm-libraries/commit/8a3dee51f59d98118c00e9f10df7494f444059ad) | 2. Wrong Jira host in the `ROCM-33914` link in `tensilelite/TESTING.md` |

The commits are independent and can be cherry-picked separately.

## Tests

On the PR head (`c606f5ba9545`), `.github/scripts/tests/test_component_ci_paths.py` passes (10/10), `tensilelite/Tests/unit/test_run_tensile_logic_check.py` passes with `--noconftest` (41/41), and `pre-commit` passes on all 8 changed files. On the suggestion branch (`8a3dee51f59`), `test_component_ci_paths.py` passes (10/10), `test_run_tensile_logic_check.py` passes with `--noconftest` and `HIPBLASLT_REQUIRE_LOGIC_CORPUS=1` (45/45), and `pre-commit` and `git diff --check` pass. The four new import-scan cases fail when run against the PR head's `_tensilelite_imports` implementation.

- Local validation did not run a full `tox -e logic-corpus` or whole-corpus `TensileLogic --check-all` sweep. On `c606f5ba9545`, the PR's own `hipBLASLt logic corpus / Linux` CI job ran the whole-corpus sweep and passed in 41m8s (41/41 in `test_run_tensile_logic_check.py`, 728,755/728,755 solutions kept, `needs_logic_corpus: 44 ran, 0 skipped`), and `TensileLite coverage / Linux` also passed.
- CI status at review time: `pre-commit`, `rocm-pr-bot`, `clang-tidy summary`, `hipBLASLt ASAN CI Summary`, `Multi-Arch CI ASAN Summary`, `hipBLASLt logic corpus / Linux`, and `TensileLite coverage / Linux` passed on `c606f5ba9545`; `Component CI Summary` failed on an unrelated `StinkyTofu / Windows` job; `codecov/project/TensileLite-CPP` failed on pre-existing project coverage; Math CI and one `miopen-dbsync` TheRock job were still running.

## Summary

This PR closes a pre-merge blind spot in `Component CI: hipBLASLt Logic Corpus`: previously, changes to code outside `tensilelite/logic/` that `TensileLogic --check-all` relies on (such as `SolutionStructs/Validators/MatrixInstruction.py`, `Common/Capabilities.py`, `Common/Utilities.py`, `CustomKernels/**`, or `rocisa/include/hardware_caps.hpp`) skipped the lane or ran it with an empty architecture set. The PR adds those 20 direct-dependency paths to both `.github/scripts/component_ci.py` and `projects/hipblaslt/scripts/run_tensile_logic_check.py`, adds a daily whole-corpus `schedule` run on `develop` in `.github/workflows/component-ci-logic-corpus.yml` to catch deeper transitive changes without paying a 45-minute run on a quarter of TensileLite PRs, adds an AST import-scanning guard in `test_run_tensile_logic_check.py` so new imports in `logic/` or its two validators must appear in both selectors, and skips TheRock CI when only Component CI's own scripts change.

Several design choices hold up well under inspection:

- Keeping the path list duplicated across `component_ci.py` and `run_tensile_logic_check.py` is justified by `Configure CI`'s sparse checkout (which omits `projects/hipblaslt/`) and standalone local/installed script usage, and checking both selectors from `test_run_tensile_logic_check.py` (with `.github/scripts` added to the lane's sparse checkout and `HIPBLASLT_REQUIRE_LOGIC_CORPUS=1` preventing silent skips) keeps the two lists from drifting apart.
- Both `component_ci.py` (`detect_renames=False`) and `component-ci-logic-corpus.yml` (`git diff --name-only --no-renames HEAD^ HEAD`) preserve both sides of a rename, and all 20 added entries align 1-to-1 between `component_ci.py` and `run_tensile_logic_check.py`.
- Skipping `List changed files` on `schedule` leaves `LOGIC_CORPUS_CHANGED_FILES` unset so `tox -e logic-corpus` passes `--changed-files=`, which runs the whole corpus; the `github.event_name != 'schedule' || github.repository == 'ROCm/rocm-libraries'` job condition prevents forks from running scheduled jobs.
- `.github/skip-ci-config.toml` excludes only `component_ci*.py` and `test_component_ci*.py`, leaving `ci_utils.py` (imported by TheRock's `get_changed_projects.py`) triggering TheRock CI.

## Actionable items

### 1. Import scan misses package star imports and re-exported imports

`projects/hipblaslt/tensilelite/tensilelite/Tests/unit/test_run_tensile_logic_check.py:164-230` (`_defines`, `_reexport_sources`, and `_tensilelite_imports`) guards against new imports in `logic/` or its validators bypassing `component_ci.py` and `run_tensile_logic_check.py`. Three valid Python import forms bypass the scanner today, verified against `c606f5ba9545`:

1. **Star imports from a package `__init__.py`:** line 228 guards `_reexport_sources` with `and alias.name != "*"`, so `from ..Common import *` returns only `['Common/__init__.py']` (missing `Common/Constants.py`, `Common/Parallel.py`, `Common/Types.py`, and `Common/Utilities.py`), and `from ..SolutionStructs import *` returns only `['SolutionStructs/__init__.py']` (missing `SolutionStructs/Naming.py`, `SolutionStructs/Solution.py`, and `SolutionStructs/Problem.py`).
2. **Imported names re-exported through a star-imported module:** `_defines()` checks only `FunctionDef`, `AsyncFunctionDef`, `ClassDef`, `Assign`, and `AnnAssign`, ignoring `ImportFrom` and `Import`. In the current tree, `Common/__init__.py` star-imports `.Utilities`, and `Common/Utilities.py:25` imports `isPersistentDataParallel`, `hasStaticAssignment`, and `isStreamKSpatialCluster` from `..ExecutionPolicy`. Scanning `from ..Common import isPersistentDataParallel` on `c606f5ba9545` returns only `['Common/__init__.py']`, missing both `Common/Utilities.py` and `ExecutionPolicy.py`.
3. **Other re-export forms inside `__init__.py`:** `_reexport_sources()` restricts to `node.level == 1 and node.module`, so `from . import Mod as alias` (`node.module is None`), `from ..Other import helper` (`node.level > 1`), and `from tensilelite.Other import helper` (`node.level == 0`) are ignored.

Implemented in [`568cb8d303e`](https://github.com/newling/rocm-libraries/commit/568cb8d303ec3fff5ecacdc54f707f262e0e2f93). It extracts `_resolve_import_from` to share relative and `tensilelite.*` resolution across `_tensilelite_imports` and `_reexport_sources`, handles `alias.name == "*"` on package `__init__.py` files, follows named and star re-exports across `Import`/`ImportFrom` bindings (with cycle protection), and adds regression tests covering package star imports, `from ..Common import isPersistentDataParallel`, and the additional `__init__.py` re-export forms. The existing tree passes `test_every_module_logic_decides_with_runs_the_lane_and_checks_everything` with no false positives.

### 2. Wrong Jira host in the `ROCM-33914` link in `tensilelite/TESTING.md`

`projects/hipblaslt/tensilelite/TESTING.md:275` links `[ROCM-33914](https://amd.atlassian.net/browse/ROCM-33914)`. Every other Jira ticket link in `projects/hipblaslt/` — including `[ROCM-33834](https://amd-hub.atlassian.net/browse/ROCM-33834)` three lines below in the same paragraph at line 278 — uses `amd-hub.atlassian.net`.

Implemented in [`8a3dee51f59`](https://github.com/newling/rocm-libraries/commit/8a3dee51f59d98118c00e9f10df7494f444059ad), updating the host to `amd-hub.atlassian.net`.

## Suggestions

### Consider adding `rocisa/rocisa/include/instruction/mfma.hpp` to both trigger lists

`.github/scripts/component_ci.py:92` and `projects/hipblaslt/scripts/run_tensile_logic_check.py:176` already include `Common/MatrixInstructionNaming.py` and `rocisa/rocisa/include/hardware_caps.hpp`. `validateMIParameters()` -> `unsupportedMatrixInstructionMnemonic()` calls `Common/MatrixInstructionNaming.py:matrixInstructionMnemonic()`, which constructs `MFMAInstruction` / `MXMFMAInstruction` and calls `.preStr()` in `projects/hipblaslt/tensilelite/rocisa/rocisa/include/instruction/mfma.hpp`. Commit `22723efcc5e` (#16856) recently modified only `mfma.hpp` (plus unit tests) specifically to change which gfx1250 matrix instructions `validateMIParameters()` rejects. `mfma.hpp` changed in only 6 commits since August 2026 (compared to 20 for `hardware_caps.hpp`), so adding it would cover that verdict path pre-merge at low CI cost. Left unimplemented because deciding which C++ headers belong in the pre-merge trigger list versus the daily `develop` run is a cost/coverage boundary choice for the author.

### Scan nested `logic/` subdirectories and imported `SolutionStructs/Validators/` modules automatically

`projects/hipblaslt/tensilelite/tensilelite/Tests/unit/test_run_tensile_logic_check.py:240-243` builds `sources` with `(package / "logic").glob("*.py")` plus a hardcoded two-file list (`MatrixInstruction.py`, `WorkGroup.py`). Switching `glob("*.py")` to `rglob("*.py")` matches the recursive patterns used by `component_ci.py` (`logic/**`) and `run_tensile_logic_check.py` (`logic`). Similarly, if `logic/` later starts calling another validator in `SolutionStructs/Validators/` (where `MXScaleFormat.py` and `Subtile.py` already live), deriving validator sources from any `SolutionStructs/Validators/*.py` file imported by `logic/` ensures the new validator's own imports are checked automatically instead of waiting on a manual update to `sources`.

### Sync `projects/hipblaslt/scripts/README.md` with the new triggers and daily run

`projects/hipblaslt/scripts/README.md:42-44` still describes the pre-PR trigger set and mentions only manual runs of the workflow. Updating that paragraph alongside `TESTING.md` and `tensilelite/TESTING.md` keeps the script's own CI documentation accurate.

### Consider adding `workflow_dispatch` to `component-ci-logic-corpus.yml`

`.github/workflows/component-ci-logic-corpus.yml:31-34` triggers on `workflow_call` and `schedule` only. Manually re-running the lane today requires dispatching `.github/workflows/component-ci.yml`, which triggers all seven component workflows across Linux and Windows. Adding `workflow_dispatch:` (already handled by line 97's `github.event_name != 'workflow_dispatch'`) would allow re-running the logic-corpus lane standalone when triaging a daily failure.
