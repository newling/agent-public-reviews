This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed:** [ROCm/rocm-libraries#16998](https://github.com/ROCm/rocm-libraries/pull/16998)

Independent review of all nine changed files at `1816349e28eaec398d53917d0b3fe10875ef1cd5`, against `develop` at `e72e5582cadfd4c64bd892930167e8043ab4b80d`. [Suggestion branch](https://github.com/newling/rocm-libraries/tree/review/pr16998-suggestions) · [Compare all five suggestions](https://github.com/newling/rocm-libraries/compare/1816349e28eaec398d53917d0b3fe10875ef1cd5...d76a5f105d224606feb8a34d536d6b47e2988761)

## Tests

On Linux with Python 3.12, 269 focused tests passed on the submitted head and 272 on the suggestion branch. The timeout and argument tests also passed with two xdist workers. The worker-cancellation and clock-reset regressions both failed against the submitted code. The process tests launched a real shell and a CPU-only stand-in for the GPU client. Windows process termination and the GPU clock reset were tested with mocks. Math CI reported success on the reviewed head. The separate gfx1250 emulation check reported nine tests over its 45-minute limit. [FFM check](https://github.com/ROCm/rocm-libraries/runs/143793168860)

## Summary

When the client deadline fires first on Linux, the new process group lets TensileLite kill the benchmark even though the generated shell script sits between Python and the client. The submitted regression checks the grandchild's PID and reacquires the GPU lock. The remaining cleanup gap is one process higher, where pytest can interrupt the Python helper that owns both the deadline and the lock.

## Actionable items

### Clean up the client when pytest times out first

In `hw-common`, the 5,400-second pytest timer includes building kernels and waiting for the GPU lock. The 3,600-second client timer starts after both. If pytest expires first, `_call_helper_in_subprocess` unwinds through `subprocess.run`, which kills the Python helper before its `runClient` handler can stop the detached client. The gfx1250-strict hardware runner also invokes this tox environment with a 1,200-second outer timer. [Worker launch](https://github.com/ROCm/rocm-libraries/blob/1816349e28eaec398d53917d0b3fe10875ef1cd5/projects/hipblaslt/tensilelite/tensilelite/Tests/common/test_config.py#L88) · [Hardware runner](https://github.com/ROCm/rocm-libraries/blob/1816349e28eaec398d53917d0b3fe10875ef1cd5/.github/scripts/gfx1250_blas_tests.py#L768)

I reproduced this with two seconds of preparation, a three-second client limit, and a 4.5-second pytest limit. After pytest failed the direct run, another process could take the lock while the first client was still alive. In the verification path, a second Python helper outlived pytest and still held the lock. The suggestion forwards cancellation through both Python launch sites so the process running the client can clean up. The same probe found the client gone and the lock available on both paths. The committed `test_worker_deadline_stops_the_client_before_reusing_the_gpu` reproduces the direct case. [Commit 9e5a074de7d](https://github.com/newling/rocm-libraries/commit/9e5a074de7dd02994b1f576591966e852f575b01)

### Restore pinned clocks before handing the GPU to another worker

When `PinClocks` is enabled, the script sets the GPU fan and performance level before benchmarking. Killing the whole group skips the reset at the end of the script. The Python exit handler can run after the next worker acquires the lock. The suggestion calls the existing reset while the interrupted benchmark still owns the lock. Its regression records the reset command and attempts a second lock acquisition at that instant. [Reset in the generated script](https://github.com/ROCm/rocm-libraries/blob/1816349e28eaec398d53917d0b3fe10875ef1cd5/projects/hipblaslt/tensilelite/tensilelite/ClientWriter.py#L516) [Commit 6e8ab80ea2f](https://github.com/newling/rocm-libraries/commit/6e8ab80ea2f09bc2d7a34420378a6ce64d9f9d58)

### Handle a failed Windows tree kill before waiting

The Windows branch discards the result and diagnostics from `taskkill /F /T`, then calls `process.wait()` under the GPU lock. If termination fails and the wrapper stays alive, that wait has no deadline. A simulated exit status of 5 with a live wrapper reached this wait. The suggestion reports the failure immediately and still accepts the race where the wrapper has already exited. A rejected termination can leave a client alive and requires attention from the runner. [Windows cleanup](https://github.com/ROCm/rocm-libraries/blob/1816349e28eaec398d53917d0b3fe10875ef1cd5/projects/hipblaslt/tensilelite/tensilelite/ClientWriter.py#L283) [Commit af1dc77135e](https://github.com/newling/rocm-libraries/commit/af1dc77135ea86af1a0c44b3c7a904ad55b7822d)

### Make the timeout tests runnable on Windows

Two tests patch `os.killpg`, which is absent on Windows. Both raised `AttributeError` before exercising their assertions when I ran them with that attribute absent. The suggestion mocks the platform-independent cleanup function in these two tests. The Linux grandchild test and the Windows tree-kill test still exercise their respective implementations. [Timeout test](https://github.com/ROCm/rocm-libraries/blob/1816349e28eaec398d53917d0b3fe10875ef1cd5/projects/hipblaslt/tensilelite/tensilelite/Tests/unit/test_client_timeout.py#L107) · [Interrupt test](https://github.com/ROCm/rocm-libraries/blob/1816349e28eaec398d53917d0b3fe10875ef1cd5/projects/hipblaslt/tensilelite/tensilelite/Tests/unit/test_client_timeout.py#L136) [Commit 63e6cd022f1](https://github.com/newling/rocm-libraries/commit/63e6cd022f14c18eced6bfcd3c7d815a0c64bbab)

## Suggestions

### State which launches share the deadline

The script can run multiple config files sequentially. Two stand-in clients that each sleep 0.65 seconds passed individually with a one-second limit. Running both through one script returned `-9` after 1.001 seconds. A script-wide budget bounds how long a worker occupies the GPU. The suggestion documents that interpretation in the parameter, pytest help, timeout message and testing guide. If each executable invocation should get a fresh allowance, the timer needs to move inside the configuration loop. [Script deadline](https://github.com/ROCm/rocm-libraries/blob/1816349e28eaec398d53917d0b3fe10875ef1cd5/projects/hipblaslt/tensilelite/tensilelite/ClientWriter.py#L365) · [Configuration loop](https://github.com/ROCm/rocm-libraries/blob/1816349e28eaec398d53917d0b3fe10875ef1cd5/projects/hipblaslt/tensilelite/tensilelite/ClientWriter.py#L524) [Commit d76a5f105d2](https://github.com/newling/rocm-libraries/commit/d76a5f105d224606feb8a34d536d6b47e2988761)

<details>
<summary>Reproduce the shared deadline on Linux</summary>

Run from `projects/hipblaslt/tensilelite` in a TensileLite test environment.

```python
from pathlib import Path
from tempfile import TemporaryDirectory
from tensilelite import ClientWriter as cw

with TemporaryDirectory() as tmp:
    root = Path(tmp)
    client = root / "slow-client"
    client.write_text("#!/bin/sh\nsleep 0.65\n")
    client.chmod(0o755)
    cw.globalParameters.update(PrebuiltClient=str(client), ClientTimeout=1)
    for configs in (["one.ini"], ["two.ini"], ["one.ini", "two.ini"]):
        print(configs, cw.runClient(None, False, False, "c++", "cc", root,
                                    configPaths=configs))
```

</details>
