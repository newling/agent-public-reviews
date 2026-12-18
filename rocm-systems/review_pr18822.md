> This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed:** [ROCm/rocm-systems#18822](https://github.com/ROCm/rocm-systems/pull/18822)

**Reviewed head:** [`1432f8ee2ddb`](https://github.com/ROCm/rocm-systems/commit/1432f8ee2ddb0e3a5e667b2d18e4c06119d01662) on [`236da69cafdb`](https://github.com/ROCm/rocm-systems/commit/236da69cafdbda49a35525b150cbf10d7dc6696a). Independent review of the dependency boundaries, test assembly, and how the changes hold up as the project grows.

**Suggestion branch** `review/pr18822-suggestions` at `f2ffdd2a146`, based on the reviewed head. [Branch](https://github.com/newling/rocm-systems/tree/review/pr18822-suggestions) · [Compare both suggestions](https://github.com/newling/rocm-systems/compare/1432f8ee2ddb0e3a5e667b2d18e4c06119d01662...f2ffdd2a146ff91a2e5968661d4a41d1a535cd4e)

## Tests

The submitted head built with amdclang++ 23 Release. The focused runtime selection passed 517 tests, the FP-mode binary passed 31,588, and waitcheck passed 848. The two standalone CU registry fixtures, the hook unit tests, the probe and text-edit fixtures, and the scalar, FP, conversion and dot arithmetic binaries also passed. The HSA hooks and translation drivers compiled and linked locally. Build-time and model performance figures come from the PR's measurements. [Submitted corpus run](https://github.com/ROCm/rocm-systems/actions/runs/50340919445)

On the suggestion branch, all 462 bridge test names matched the submitted binary. The 517 focused runtime tests, full FP-mode and waitcheck binaries, and both registry fixtures passed again. Ninja confirmed that the CDNA5 SOP1 object no longer depends on the simulation engine header. All-ISA and DBT regeneration, 482 focused Python generator tests, standalone compilation of seven headers, and changed-file pre-commit passed.

## Summary

I would keep the dependency changes. Event descriptors can be consumed without the event queue, metric producers can update counters without the writer, and test executables link the execution or model libraries they use. Those boundaries save work every time a new caller uses the narrow interface. The two CU registry fixtures still distinguish executable, decode-only, and missing targets after the link changes. Ninja dependency records confirm that the two generated operand headers and the CU test utility reach the bridge fixture object alone within the two-file bridge test split.

The Ninja ordering change depends on the current mix of source files, compiler, and available jobs. Its measured effect is a useful scheduling improvement for the reported build. The other changes reduce dependency fan-out or repeated instantiation and should carry forward when a different compile becomes the longest job.

## Actionable items

### Add the tracking reference to the PR description

The required PR bot fails because the description has no tracking reference. Add the existing issue or JIRA for this work. The author needs to supply that reference. [Failing bot run](https://github.com/ROCm/rocm-systems/actions/runs/50342501032/job/155298485431)

## Suggestions

### Read simulation time through the instruction CU view

The generated shader-cycle instruction gets the engine pointer and reads its clock. That makes the generator scan for `scalar_shader_cycles` just to add the simulation header. The instruction needs a tick, so the existing instruction-facing CU view can expose the value. The suggested commit moves the engine access behind that view, keeps the same global tick and zero fallback, and removes the generator's include rule for this instruction. The CU's own cycle counter and checkpoint-adjusted clock are separate quantities. [Generator include rule](https://github.com/ROCm/rocm-systems/blob/1432f8ee2ddb0e3a5e667b2d18e4c06119d01662/emulation/rocjitsu/lib/python/amdisa/codegen/_generator.py#L17860) · [Suggested commit](https://github.com/newling/rocm-systems/commit/f2ffdd2a146ff91a2e5968661d4a41d1a535cd4e)

### Register tests beside the operands they exercise

Five bridge tests are registered in the main test source and each forwards to a body in the fixture source. Register each case beside its body so new cases can use the same split without adding declarations or forwarding functions. The suggested commit moves the registrations and keeps the shared FP6 helper used by the mixed-architecture test. [Bridge fixture declarations](https://github.com/ROCm/rocm-systems/blob/1432f8ee2ddb0e3a5e667b2d18e4c06119d01662/emulation/rocjitsu/tests/rj_arith_bridge_fixture.h#L73) · [Suggested commit](https://github.com/newling/rocm-systems/commit/a061e21fc1461029a1d6899be9bc28db6eaccbf7)

### Keep Ninja source ordering independently measurable

Keep the ordering changes separable from the dependency and test-link changes. The measured tail improvement depends on which files currently take longest, so a later compiler or larger suite can change the best order. A separate commit makes it easy to measure the contribution and revisit the ordering when the tail moves. Capture the actual job count with the timings. [Test target order](https://github.com/ROCm/rocm-systems/blob/1432f8ee2ddb0e3a5e667b2d18e4c06119d01662/emulation/rocjitsu/tests/CMakeLists.txt#L1957)
