This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed** [ROCm/rocm-systems#17809](https://github.com/ROCm/rocm-systems/pull/17809)

- Reviewed head `6dca87abed940c7172256b227f9c33935219b0d7` and merge base `3ef9984e9f7f7bf8fa3efc5349bdb7ec1be0a52d`.
- Focused correctness follow-up on local, daemon, and guest descriptor replacement, close, and backend lifetime.
- The suggestion branch is based on the reviewed head. [Suggestion branch](https://github.com/newling/rocm-systems/tree/review/pr17809-suggestions) · [Combined diff](https://github.com/newling/rocm-systems/compare/6dca87abed940c7172256b227f9c33935219b0d7...f2087d8f925bade99d03dce00f573e2dde7ea371)

## Tests

The submitted Release build passed all nine selected local and daemon tests. The cancellation probe timed out after requesting cancellation of the duplicating thread. The embedding probe got `EBADF` on the replacement descriptor after VM destruction. The suggestion build passed both probes five times each, with 40 focused tests passing and the remote-only proc-maps marker test skipping in local mode. Four replacement tests also passed five runs each, including the existing hardware guest test for an overwrite followed by a reopen. The deferred hardware guest close race below was established by code inspection.

## Summary

The application fd table gives opens and duplicates one reference model across the simulator and daemon. The replacement tests compare routing against kernel file identity, which permits either competing operation to win while still checking that bookkeeping follows the actual result. Private backing retirement and socket-close waiters involve lifetimes beyond that table.

## Actionable items

### Keep a fixed-target duplication wait out of pthread cancellation

`dup2` and `dup3` now enter `pthread_cond_wait` through `wait_for_socket_close` when their target is being closed with `SO_LINGER`. The condition wait reacquires the lifecycle mutex when a thread is cancelled. With exceptions disabled, the caller's C++ lock destructor cannot release that mutex during cancellation. A KFD source can also leave a backend reservation behind. A loopback socket probe cancelled a thread blocked in `dup2` and a subsequent close hung. The fix waits for an atomic generation change outside the mutex and checks the target again after reacquiring it. The probe verifies that `dup2` completes before an explicit `pthread_testcancel` observes the pending request. [Socket wait](https://github.com/ROCm/rocm-systems/blob/6dca87abed940c7172256b227f9c33935219b0d7/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/kmd/linux/interposer.cpp#L1521-L1523) · [Fixed-target call site](https://github.com/ROCm/rocm-systems/blob/6dca87abed940c7172256b227f9c33935219b0d7/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/kmd/linux/interposer.cpp#L5871-L5885) · [Fix commit](https://github.com/newling/rocm-systems/commit/86643e24782b993daae5edb3d47e53835fa04766)

### Clear a replaced simulator backing on its actual owner

After a successful fixed-target duplication, the interposer invalidates the private backing through the currently published driver. A VM created directly via `rj_vm_create` is absent from that slot, and an interposed VM can also become unpublished before destruction finishes. In the explicit VM probe, `dup2` successfully installed a pipe write end over the eventfd. Destroying the VM then closed that number, and writing through the replacement returned `EBADF`. The fix records the owning simulator and serializes replacement and retirement under the private fd registry lock. [Post-dup invalidation](https://github.com/ROCm/rocm-systems/blob/6dca87abed940c7172256b227f9c33935219b0d7/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/kmd/linux/interposer.cpp#L5886-L5902) · [Simulator destruction](https://github.com/ROCm/rocm-systems/blob/6dca87abed940c7172256b227f9c33935219b0d7/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/kmd/linux/simulated_kfd.cpp#L3235-L3245) · [Fix commit](https://github.com/newling/rocm-systems/commit/f2087d8f925bade99d03dce00f573e2dde7ea371)

### Keep a deferred hardware guest close serialized with replacement

When the final `WAIT_EVENTS` lease drains, `begin_final_close_locked` moves the hardware KFD fd into `FinalCloseWork` and clears `real_kfd_fd_`. The wait thread releases the guest mutex and tears down the topology overlay before calling native `close`. If `dup2` installs a replacement in that interval, the invalidation check sees `-1` and the deferred close can close the replacement. This path remains open on the suggestion branch. The hardware fd needs an ownership record shared with fixed-target duplication through the native close. A runtime check would need to pause the guest wait thread between detaching the fd and closing it. [Deferred release](https://github.com/ROCm/rocm-systems/blob/6dca87abed940c7172256b227f9c33935219b0d7/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/kmd/linux/guest_kfd.cpp#L955-L982) · [Detached close](https://github.com/ROCm/rocm-systems/blob/6dca87abed940c7172256b227f9c33935219b0d7/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/kmd/linux/guest_kfd.cpp#L831-L859) · [Invalidation](https://github.com/ROCm/rocm-systems/blob/6dca87abed940c7172256b227f9c33935219b0d7/emulation/rocjitsu/lib/rocjitsu/src/rocjitsu/kmd/linux/guest_kfd.cpp#L795-L817)

## Suggestions

None.

## Appendix

Set `SRC_DIR` to the `rocm-systems` checkout and `BUILD_DIR` to a Release rocjitsu build with interposition enabled. Save the sources below in the current directory. Run against the reviewed revision and then the suggestion branch.

```bash
cc -std=gnu11 -Wall -Wextra -Werror -pthread cancel_dup.c -o cancel_dup
cc -std=gnu11 -Wall -Wextra -Werror \
   -I "$SRC_DIR/emulation/rocjitsu/lib/rocjitsu/include" \
   -Wl,--export-dynamic replace_embedded_backing.c -ldl -o replace_embedded_backing
timeout 8s env LD_PRELOAD="$BUILD_DIR/librocjitsu.so" ./cancel_dup
timeout 12s env LD_PRELOAD="$BUILD_DIR/librocjitsu.so" ./replace_embedded_backing \
   "$SRC_DIR/emulation/rocjitsu/configs/gfx942_cdna3_kmd.json"
```

<details>
<summary><code>cancel_dup.c</code></summary>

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
#include <unistd.h>

static int source;
static int target;
static atomic_int entered;
static atomic_int duplicate_result = -2;

static void *close_sender(void *unused) {
  (void)unused;
  assert(close(target) == 0);
  return NULL;
}

static void *duplicate(void *unused) {
  (void)unused;
  atomic_store(&entered, 1);
  atomic_store(&duplicate_result, dup2(source, target));
  pthread_testcancel();
  return NULL;
}

int main(void) {
  const int listener = socket(AF_INET, SOCK_STREAM | SOCK_CLOEXEC, 0);
  assert(listener >= 0);
  const int buffer_size = 4096;
  assert(setsockopt(listener, SOL_SOCKET, SO_RCVBUF, &buffer_size, sizeof(buffer_size)) == 0);
  struct sockaddr_in addr = {.sin_family = AF_INET, .sin_addr.s_addr = htonl(INADDR_LOOPBACK)};
  socklen_t length = sizeof(addr);
  assert(bind(listener, (const struct sockaddr *)&addr, length) == 0);
  assert(listen(listener, 1) == 0);
  assert(getsockname(listener, (struct sockaddr *)&addr, &length) == 0);
  target = socket(AF_INET, SOCK_STREAM | SOCK_CLOEXEC, 0);
  assert(target >= 0);
  assert(setsockopt(target, SOL_SOCKET, SO_SNDBUF, &buffer_size, sizeof(buffer_size)) == 0);
  assert(connect(target, (const struct sockaddr *)&addr, length) == 0);
  const int peer = accept4(listener, NULL, NULL, SOCK_CLOEXEC);
  assert(peer >= 0);
  source = open("/dev/null", O_RDONLY | O_CLOEXEC);
  assert(source >= 0);

  const struct linger linger = {.l_onoff = 1, .l_linger = 5};
  assert(setsockopt(target, SOL_SOCKET, SO_LINGER, &linger, sizeof(linger)) == 0);
  char bytes[4096] = {0};
  while (send(target, bytes, sizeof(bytes), MSG_DONTWAIT | MSG_NOSIGNAL) > 0) {
  }
  assert(errno == EAGAIN);
  int pending = 0;
  assert(ioctl(target, TIOCOUTQ, &pending) == 0 && pending > 0);

  pthread_t closer;
  assert(pthread_create(&closer, NULL, close_sender, NULL) == 0);
  while (fcntl(target, F_GETFD) >= 0) {
    usleep(1000);
  }
  assert(errno == EBADF);
  pthread_t duplicator;
  assert(pthread_create(&duplicator, NULL, duplicate, NULL) == 0);
  while (!atomic_load(&entered)) {
    usleep(1000);
  }
  usleep(100000);
  assert(atomic_load(&duplicate_result) == -2);
  assert(pthread_cancel(duplicator) == 0);
  usleep(100000);
  fprintf(stderr, "requested cancellation while dup2 was waiting\n");
  assert(shutdown(peer, SHUT_RDWR) == 0);
  assert(close(peer) == 0);
  fprintf(stderr, "peer closed; joining close and dup2 threads\n");

  assert(pthread_join(closer, NULL) == 0);
  void *outcome = NULL;
  assert(pthread_join(duplicator, &outcome) == 0 && outcome == PTHREAD_CANCELED);
  assert(atomic_load(&duplicate_result) == target);
  assert(close(target) == 0);
  assert(close(source) == 0);
  assert(close(listener) == 0);
  puts("dup2 completed before pending cancellation and subsequent close succeeded");
}
```

</details>

<details>
<summary><code>replace_embedded_backing.c</code></summary>

```c
#define _GNU_SOURCE
#include <rocjitsu/vm/rj_vm.h>

#include <assert.h>
#include <dlfcn.h>
#include <fcntl.h>
#include <stdio.h>
#include <sys/eventfd.h>
#include <sys/syscall.h>
#include <unistd.h>

static _Thread_local int recording;
static _Thread_local int private_fd = -1;

int eventfd(unsigned int initial_value, int flags) {
  const int fd = (int)syscall(SYS_eventfd2, initial_value, flags);
  if (recording && initial_value == 0 && flags == (EFD_CLOEXEC | EFD_NONBLOCK)) {
    assert(private_fd == -1);
    private_fd = fd;
  }
  return fd;
}

int main(int argc, char **argv) {
  assert(argc == 2);
  __typeof__(&rj_vm_create) create = dlsym(RTLD_DEFAULT, "rj_vm_create");
  __typeof__(&rj_vm_destroy_checked) destroy = dlsym(RTLD_DEFAULT, "rj_vm_destroy_checked");
  assert(create && destroy);
  int pipe_fds[2];
  assert(pipe2(pipe_fds, O_CLOEXEC) == 0);

  rj_vm_t *vm = NULL;
  recording = 1;
  assert(create(argv[1], RJ_VM_MODE_LOCAL, &vm) == ROCJITSU_STATUS_SUCCESS);
  recording = 0;
  assert(private_fd >= 0 && fcntl(private_fd, F_GETFD) >= 0);
  assert(dup2(pipe_fds[1], private_fd) == private_fd);
  assert(destroy(vm) == ROCJITSU_STATUS_SUCCESS);
  if (write(private_fd, "x", 1) != 1) {
    perror("write to successful dup2 target after destroying embedded VM");
    return 1;
  }
  char byte;
  assert(read(pipe_fds[0], &byte, 1) == 1 && byte == 'x');
  puts("embedded VM destruction preserved the replacement");
}
```

</details>
