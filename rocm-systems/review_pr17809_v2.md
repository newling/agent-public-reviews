This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed:** [ROCm/rocm-systems#17809](https://github.com/ROCm/rocm-systems/pull/17809)

- Reviewed head `b04f760fb58b865dcd6ad452f5456e1cb0beac16` on merge base `2ff0bc6f723a62155b855d5917c8c3917f135663`.
- Follow-up correctness review. It accounts for the earlier [changes-requested review](https://github.com/ROCm/rocm-systems/pull/17809#pullrequestreview-6243192444) and the [first agent review](https://github.com/newling/agent-public-reviews/blob/cbc0724747184db352e2a5fe0d8d31d28e627851/rocm-systems/review_pr17809.md), both made at `6dca87ab`. The first two commits are unchanged by the rebase, so this pass concentrates on `b04f760` and how it interacts with the descriptor paths it touches.
- The suggestion branch is based on the reviewed head. [Suggestion branch](https://github.com/newling/rocm-systems/tree/review/pr17809-v2-suggestions) · [Combined diff](https://github.com/newling/rocm-systems/compare/b04f760fb58b865dcd6ad452f5456e1cb0beac16...a62b2cf0cac3a738af6ea56473606756fc32335c)
  - [`a46e5254bdd`](https://github.com/newling/rocm-systems/commit/a46e5254bdd58806d6c30ca5449b4bbc8facc905) keeps a lingering socket's close outside the fd locks when `dup2` replaces it.
  - [`a62b2cf0cac`](https://github.com/newling/rocm-systems/commit/a62b2cf0cac3a738af6ea56473606756fc32335c) adds cancellation tests that reach the deferred paths.

## Tests

On the submitted head, the Release build ran the focused `InterposerDupTest`, `GuestKfd`, `PrivateKfdFdTest`, `SimulatedKfdTest` and `DaemonTest` selection: 212 of 215 passed. `ProcMapsNamesRemoteKfdMarker` skips in local mode. `DaemonTest.HipVmmShareableAliasesRoundTrip` and `DaemonTest.TwoIndependentVmmClients` fail on this host with `hipMemImportFromShareableHandle` returning `invalid argument`. They fail the same way on a develop build of the merge base and pass in the hosted release job, so the failure is environmental. The two probes from the first agent review now pass on the submitted head.

On the suggestion branch, 215 of 218 passed with the same skip and the same two environmental failures. The three new tests and four existing replacement and cancellation tests passed five repeats each. Removing the fix in `a46e5254bdd` makes the new `dup2` test fail in 5.3 s. Removing both `DeferCancellation` guards makes the two new cancellation tests hang until the CTest timeout, but the existing `CancelledClosePreservesDescriptorRouting` still passes. Pre-commit hooks pass on the changed files.

## Summary

The third commit replaces the heap-allocated private fd set with `PrivateKfdFd`. This intrusive list holds no heap storage at library unload. Each private descriptor carries its own registration, and `replace` disarms the actual owner under the same lock as creation and the native `dup2`. Moving that record into `FinalCloseWork` keeps the hardware guest's detached fd registered until its native close. Deferring cancellation for the whole of `close()` and `duplicate_fd()` is simpler than the generation counter the first agent review proposed, and it covers both the lingering-close marker and the condition wait. All five earlier findings are fixed at this head:

| Earlier finding | Status at `b04f760` |
| --- | --- |
| Cancellation during lingering `close()` strands the marker or fd lock | Fixed. A cancelled lingering close now completes its bookkeeping and then acts on the cancellation (new test in `a62b2cf0cac`). |
| Private-fd registry leaks on `dlclose` | Fixed. No heap allocation remains, and the hosted ASan/UBSan job passes. |
| A fixed `dup2` waiting on a closing target is cancellable while holding the fd lock | Fixed. The first review's `cancel_dup` probe passes. |
| An embedded or unpublished VM closes the replacement installed over its eventfd | Fixed. The first review's `replace_embedded_backing` probe passes. |
| Deferred hardware guest close can close a replacement | Fixed by inspection. The moved `PrivateKfdFd` stays registered and is disarmed under the registry lock. |

The remaining problems are narrower. The PR's lingering-socket protection covers `close()` but not `dup2`/`dup3` onto a lingering socket, and this PR makes that case block KFD opens. The new cancellation test cannot detect a regression in the deferral it was added for.

## Actionable items

### Keep a replaced lingering socket's close outside the fd locks

The second commit lets other descriptors make progress while `close()` lingers on a socket. The same linger also happens when a socket is the target of `dup2` or `dup3`: Linux runs the displaced file's final close inside that call. This had a ~3 s linger, and a native `dup2` onto the socket took 3.06 s. `duplicate_fd` makes that call while holding `fd_lifecycle_mutex_`, so every interposed `close`, `dup` and KFD publication waits for the whole linger. With the interposer, an unrelated pipe `close()` on another thread took 2.86 s.

The develop baseline already had a close stall here, because it held its DRM lifecycle lock across the call. This PR also takes `init_mutex_` through `lock_fixed_target` and publishes local KFD opens under the lifecycle lock. A second `open("/dev/kfd")` during the lingering `dup2` took 0.00 s on develop and 2.83 s on the PR head. [Lock scope](https://github.com/ROCm/rocm-systems/blob/b04f760fb58b865dcd6ad452f5456e1cb0beac16/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/kmd/linux/interposer.cpp#L5899-L5922) · [Fixed-target lock](https://github.com/ROCm/rocm-systems/blob/b04f760fb58b865dcd6ad452f5456e1cb0beac16/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/kmd/linux/interposer.cpp#L1168-L1173) · [Close-side precedent](https://github.com/ROCm/rocm-systems/blob/b04f760fb58b865dcd6ad452f5456e1cb0beac16/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/kmd/linux/interposer.cpp#L1527-L1542)

The fix holds one extra reference to a socket target just before the kernel operation and closes it with a raw syscall after unlocking. The calling thread still blocks for the linger, as it would with native `dup2`, but now no interposer lock is held. If the process is at its descriptor limit, the extra reference cannot be taken and the call falls back to the current behavior. `LingeringDup2TargetDoesNotBlockOtherCloses` checks that an unrelated close returns while the `dup2` is still lingering. With the fix removed, that test fails in 5.3 s. [Fix commit](https://github.com/newling/rocm-systems/commit/a46e5254bdd58806d6c30ca5449b4bbc8facc905)

### Exercise cancellation while close or dup2 is actually waiting

`CancelledClosePreservesDescriptorRouting` cancels the worker before it calls `close()`. The new `pthread_testcancel()` at the top of `close()` acts on that request before any descriptor work, so the test passes even with both `DeferCancellation` guards removed. Its socket comes from an AF_UNIX socketpair, which never lingers, so `close_socket()` and `wait_for_socket_close()` stay unexercised. No other test reaches that path either. [Test](https://github.com/ROCm/rocm-systems/blob/b04f760fb58b865dcd6ad452f5456e1cb0beac16/emulation/rocjitsu/tests/interposer_dup_test.cpp#L1353-L1384)

`a62b2cf0cac` adds two tests on a TCP loopback socket whose peer never reads:

- `CancelledLingeringCloseReleasesItsNumber` cancels a thread during its lingering `close()`. It then requires the thread to end cancelled and a later `dup2` onto that number to complete.
- `CancelledDup2WaitingForCloseCompletes` cancels a `dup2` while it waits for another thread's lingering close of its target. It then requires the `dup2` to complete before the cancellation takes effect.

Both tests hang without the guards and pass with them. They join the existing non-TSan list next to the author's test. [Fix commit](https://github.com/newling/rocm-systems/commit/a62b2cf0cac3a738af6ea56473606756fc32335c)

## Suggestions

### Refresh the bounded-wait comment in `GuestKfd`

The comment in `forward_wait_events_bounded` says the driver lacks "a private fd that the interposer REGISTERS". `PrivateKfdFd` now provides that registration. The remaining difference is that a replacement disarms the hidden fd rather than relocating it, so the per-slice reload and identity check are still needed. A sentence stating that would keep the reasoning accurate. [Comment](https://github.com/ROCm/rocm-systems/blob/b04f760fb58b865dcd6ad452f5456e1cb0beac16/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/kmd/linux/guest_kfd.cpp#L960-L982)

## Scope decisions

### Cancellation during the first `/dev/kfd` open

The third commit defers cancellation in `close()` and `duplicate_fd()`, but not on the `/dev/kfd` branch of `open()`. That branch creates the VM under `init_mutex_`, and it does the daemon handshake under `remote_mutex_`. In a probe, a thread with a pending cancellation called `open("/dev/kfd")` and was cancelled during VM creation. A later `open("/dev/kfd")` then hung until a 10 s alarm. Develop at the merge base behaves the same way, so this PR does not cause it, and the PR is correct without fixing it. It is the same class of problem as the earlier cancellation request, though, and wrapping that branch in `DeferCancellation` with only an entry `pthread_testcancel()` would be a small change. A trailing check after a successful open would leak the new descriptor. The probe is in the appendix. [Open path](https://github.com/ROCm/rocm-systems/blob/b04f760fb58b865dcd6ad452f5456e1cb0beac16/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/kmd/linux/interposer.cpp#L5056-L5068)

## Commentary

The PR policy bot still reports a missing tracking reference in the description.

## Appendix

Set `SRC_DIR` to the `rocm-systems` checkout and `BUILD_DIR` to a Release rocjitsu build. Save the sources below in the current directory. Each run needs a fresh empty `ROCJITSU_RUNTIME_DIR`.

```bash
cc -std=gnu11 -Wall -Wextra -Werror -pthread kfd_open_during_linger.c -o kfd_open_during_linger
cc -std=gnu11 -Wall -Wextra -Werror -pthread cancel_first_kfd_open.c -o cancel_first_kfd_open
CONFIG="$SRC_DIR/emulation/rocjitsu/configs/gfx950_mi350x_kmd.json"
ROCJITSU_RUNTIME_DIR="$(mktemp -d)" timeout 30s \
  "$BUILD_DIR/tools/rocjitsu/rocjitsu" --config "$CONFIG" -- ./kfd_open_during_linger
ROCJITSU_RUNTIME_DIR="$(mktemp -d)" timeout 30s \
  "$BUILD_DIR/tools/rocjitsu/rocjitsu" --config "$CONFIG" -- ./cancel_first_kfd_open
```

<details>
<summary><code>linger_common.h</code></summary>

```c
#define _GNU_SOURCE
#include <arpa/inet.h>
#include <assert.h>
#include <errno.h>
#include <fcntl.h>
#include <pthread.h>
#include <stdatomic.h>
#include <stdio.h>
#include <sys/ioctl.h>
#include <sys/socket.h>
#include <time.h>
#include <unistd.h>

static double now_s(void) {
  struct timespec ts;
  clock_gettime(CLOCK_MONOTONIC, &ts);
  return (double)ts.tv_sec + (double)ts.tv_nsec * 1e-9;
}

// Returns a connected TCP socket whose final close lingers for linger_s
// seconds because its peer never reads. *peer_out receives the peer.
static int lingering_socket(int linger_s, int *peer_out) {
  const int listener = socket(AF_INET, SOCK_STREAM | SOCK_CLOEXEC, 0);
  assert(listener >= 0);
  const int buffer_size = 4096;
  assert(setsockopt(listener, SOL_SOCKET, SO_RCVBUF, &buffer_size, sizeof(buffer_size)) == 0);
  struct sockaddr_in addr = {.sin_family = AF_INET, .sin_addr.s_addr = htonl(INADDR_LOOPBACK)};
  socklen_t length = sizeof(addr);
  assert(bind(listener, (const struct sockaddr *)&addr, length) == 0);
  assert(listen(listener, 1) == 0);
  assert(getsockname(listener, (struct sockaddr *)&addr, &length) == 0);
  const int s = socket(AF_INET, SOCK_STREAM | SOCK_CLOEXEC, 0);
  assert(s >= 0);
  assert(setsockopt(s, SOL_SOCKET, SO_SNDBUF, &buffer_size, sizeof(buffer_size)) == 0);
  assert(connect(s, (const struct sockaddr *)&addr, length) == 0);
  *peer_out = accept4(listener, NULL, NULL, SOCK_CLOEXEC);
  assert(*peer_out >= 0);
  assert(close(listener) == 0);
  const struct linger linger = {.l_onoff = 1, .l_linger = linger_s};
  assert(setsockopt(s, SOL_SOCKET, SO_LINGER, &linger, sizeof(linger)) == 0);
  char bytes[4096] = {0};
  while (send(s, bytes, sizeof(bytes), MSG_DONTWAIT | MSG_NOSIGNAL) > 0) {
  }
  assert(errno == EAGAIN);
  int pending = 0;
  assert(ioctl(s, TIOCOUTQ, &pending) == 0 && pending > 0);
  return s;
}
```

</details>

<details>
<summary><code>kfd_open_during_linger.c</code></summary>

```c
// Measure whether opening /dev/kfd waits for a dup2 whose target lingers.
#include "linger_common.h"

static int target;
static int source;
static atomic_int entered;

static void *replace_target(void *unused) {
  (void)unused;
  atomic_store(&entered, 1);
  assert(dup2(source, target) == target);
  return NULL;
}

int main(void) {
  const int first = open("/dev/kfd", O_RDWR | O_CLOEXEC);
  assert(first >= 0);
  int peer;
  target = lingering_socket(3, &peer);
  source = open("/dev/null", O_RDONLY | O_CLOEXEC);
  assert(source >= 0);
  pthread_t replacer;
  assert(pthread_create(&replacer, NULL, replace_target, NULL) == 0);
  while (!atomic_load(&entered)) {
    usleep(1000);
  }
  usleep(200000);
  const double start = now_s();
  const int second = open("/dev/kfd", O_RDWR | O_CLOEXEC);
  const double waited = now_s() - start;
  assert(second >= 0);
  fprintf(stderr, "second /dev/kfd open took %.2f s\n", waited);
  assert(pthread_join(replacer, NULL) == 0);
  assert(close(second) == 0);
  assert(close(first) == 0);
  assert(close(target) == 0);
  assert(close(source) == 0);
  assert(close(peer) == 0);
  puts(waited > 1.0 ? "KFD open waited for the lingering dup2" : "KFD open did not wait");
  return 0;
}
```

</details>

<details>
<summary><code>cancel_first_kfd_open.c</code></summary>

```c
// Cancel a thread whose open("/dev/kfd") creates the VM, then open again.
#define _GNU_SOURCE
#include <assert.h>
#include <fcntl.h>
#include <pthread.h>
#include <stdio.h>
#include <unistd.h>

static void *first_open(void *unused) {
  (void)unused;
  pthread_cancel(pthread_self());
  const int fd = open("/dev/kfd", O_RDWR | O_CLOEXEC);
  fprintf(stderr, "first open returned %d without acting on cancellation\n", fd);
  return NULL;
}

int main(void) {
  pthread_t opener;
  assert(pthread_create(&opener, NULL, first_open, NULL) == 0);
  void *outcome = NULL;
  assert(pthread_join(opener, &outcome) == 0);
  fprintf(stderr, "first opener %s\n", outcome == PTHREAD_CANCELED ? "cancelled" : "returned");
  alarm(10);
  const int fd = open("/dev/kfd", O_RDWR | O_CLOEXEC);
  fprintf(stderr, "second open returned %d\n", fd);
  assert(fd >= 0);
  assert(close(fd) == 0);
  puts("PASS: a later open completed");
  return 0;
}
```

</details>
