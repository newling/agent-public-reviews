This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed:** [ROCm/rocm-libraries#17319](https://github.com/ROCm/rocm-libraries/pull/17319)

Independent review of submitted head `346e74db4b50ac35e8e1996c511f04a59c816773` against merge base `f69f66be83bf3feffb26bcec9e900fbb4205e54b`. I reviewed descriptor lifetime, allocation failure, and setup cost across the C API, its rocBLAS caller, and the C++ GEMM constructors. The suggestions branch is based directly on the submitted head. [Suggestion branch](https://github.com/newling/rocm-libraries/tree/review/pr17319-suggestions) · [Compare the two commits](https://github.com/newling/rocm-libraries/compare/346e74db4b50ac35e8e1996c511f04a59c816773...3c76606e7c65474d0a410fa171b9b85e4bd385f2)

## Tests

Both revisions built on Linux with ROCm 7.2.0, AMD clang 22, and rocRoller disabled. With the same client binary, `MatmulDescRecycle.smoke_CreateAndDestroyDuringThreadExit` segfaulted against the submitted library and passed against the suggestions branch. The branch passed 204 focused tests on gfx1201, with one skip for the disabled rocRoller path. The submitted library returned `HIPBLAS_STATUS_ALLOC_FAILED` with a non-null descriptor on the second allocation. The branch passed all 68 injected failure positions, leaving the output null and completing two create/destroy retries after each.

The Windows and gfx942 local-kernel merge builds failed in the rocRoller-off test because it used a macro removed from the test harness. That call site was migrated on develop in #17323. [Windows job](https://github.com/ROCm/rocm-libraries/actions/runs/47552103256/job/145940474077) · [gfx942 job](https://github.com/ROCm/rocm-libraries/actions/runs/47550824719/job/145769977815) · [Upstream fix](https://github.com/ROCm/rocm-libraries/pull/17323)

## Summary

Recycling in hipBLASLt’s descriptor lifecycle gives rocBLAS and direct C API callers the same benefit. The cache checks that the descriptor still holds its original problem data and is its sole owner. Full assignment from an immutable default restores the problem and its auxiliary fields while retaining the existing vector capacity. The main beneficiaries are callers that repeatedly construct and destroy same-type descriptors. [Cache and reset](https://github.com/ROCm/rocm-libraries/blob/346e74db4b50ac35e8e1996c511f04a59c816773/projects/hipblaslt/library/src/amd_detail/rocblaslt/src/tensile_host.cpp#L4338-L4396) · [rocBLAS call site](https://github.com/ROCm/rocm-libraries/blob/f69f66be83bf3feffb26bcec9e900fbb4205e54b/projects/rocblas/library/src/hipblaslt_host.cpp#L724)

The performance claim also held in a separate MI300X experiment with the cache and safety fixes applied to develop `85e0299c86e`. For a 64³ complex FP32 NT GEMM with a fresh descriptor each call, median completed-batch time per call went from 8.475 to 5.781 µs. The paired saving was 2.577 µs with a 95% bootstrap interval of 2.338–2.740 µs. The reused-descriptor control’s interval crossed zero. Both variants selected the same kernel and produced the expected output.

## Actionable items

### Guard descriptor operations during thread teardown

A caller can construct a thread-local owner before creating the first descriptor on that thread. Its destructor runs after the later-initialized cache is destroyed. The submitted destroy path then searches a dead map, and a create in the same destructor can also access it. The public C API regression reproduces the crash. Commit `5ac7d347e2d` records the end of the cache lifetime and uses uncached descriptor operations after teardown. [Thread-local map](https://github.com/ROCm/rocm-libraries/blob/346e74db4b50ac35e8e1996c511f04a59c816773/projects/hipblaslt/library/src/amd_detail/rocblaslt/src/tensile_host.cpp#L4349-L4352) · [Release lookup](https://github.com/ROCm/rocm-libraries/blob/346e74db4b50ac35e8e1996c511f04a59c816773/projects/hipblaslt/library/src/amd_detail/rocblaslt/src/tensile_host.cpp#L4387-L4395) · [Fix commit `5ac7d347e2d`](https://github.com/newling/rocm-libraries/commit/5ac7d347e2dea0a368cf656bc13176174017b21c)

### Complete initialization before publishing the descriptor or its cache entry

Create writes the descriptor to the output pointer before building problem data. If that allocation fails, a caller who checks the status and discards the output leaks the partial descriptor. The map also inserts a default entry before building its pristine problem, so a failure there leaves a key present without its configured default and the next create skips initialization. Commit `5ac7d347e2d` holds the descriptor in a local `unique_ptr` until initialization completes and constructs the pristine state during map insertion. The allocation probe below exercises the public failure and retry path. [Descriptor creation](https://github.com/ROCm/rocm-libraries/blob/346e74db4b50ac35e8e1996c511f04a59c816773/projects/hipblaslt/library/src/amd_detail/rocblaslt/src/rocblaslt_auxiliary.cpp#L1827-L1857) · [Slot creation](https://github.com/ROCm/rocm-libraries/blob/346e74db4b50ac35e8e1996c511f04a59c816773/projects/hipblaslt/library/src/amd_detail/rocblaslt/src/tensile_host.cpp#L4359-L4374) · [Fix commit `5ac7d347e2d`](https://github.com/newling/rocm-libraries/commit/5ac7d347e2dea0a368cf656bc13176174017b21c)

## Suggestions

### Exercise cross-thread recycling in the regression

The submitted test destroys the descriptor on a fresh thread before that thread has a slot for the key. Release discards the data, so the next GEMM exercises fresh allocation. Commit `5ac7d347e2d` opens an empty matching slot on the receiving thread before destruction and requires the FP16 bias setup to find an algorithm. [Submitted test](https://github.com/ROCm/rocm-libraries/blob/346e74db4b50ac35e8e1996c511f04a59c816773/projects/hipblaslt/clients/tests/src/matmul_desc_recycle_test.cpp#L165-L183) · [Test change in `5ac7d347e2d`](https://github.com/newling/rocm-libraries/commit/5ac7d347e2dea0a368cf656bc13176174017b21c)

### Move newly constructed problem data into shared storage

The C++ `Gemm` and `GroupedGemm` constructors deep-copy their temporary problem data into a shared allocation. Commit `3c76606e7c6` moves the data, shares the single-GEMM default builder with descriptor create, and bypasses cache initialization on threads that only destroy descriptors. [C++ constructor helper](https://github.com/ROCm/rocm-libraries/blob/346e74db4b50ac35e8e1996c511f04a59c816773/projects/hipblaslt/library/src/amd_detail/rocblaslt/src/tensile_host.cpp#L4275-L4334) · [Optimization commit `3c76606e7c6`](https://github.com/newling/rocm-libraries/commit/3c76606e7c65474d0a410fa171b9b85e4bd385f2)

Compared with the submitted head, median FP32 C++ `Gemm` create/destroy fell from 2.062 to 1.373 µs per object. The paired median saving was 0.686 µs with a 95% bootstrap interval of 0.661–0.718 µs across 16 interleaved pairs. The warm C API control fell from 293 to 260 ns per descriptor across the two review commits. These timings cover host object lifetimes. The grouped setup change has functional coverage.

## Scope decisions

Keep one spare per initialized type pair per thread. This bounds the number of retained objects and serves the repeated create/destroy workload. Each entry also retains a pristine template for the reset. The C++ improvement removes a copy from its own setup path without introducing a second cache.

## Benchmark runs

<details>
<summary>Host setup on the submitted head and suggestions branch</summary>

Each entry is nanoseconds per create/destroy pair, averaged over 200,000 iterations after 1,000 warm-up pairs. The probe used one pinned CPU on an AMD Ryzen Threadripper PRO 9995WX, Release builds, and a live hipBLASLt handle. The C++ constructor used FP32 inputs, outputs, and compute, with A non-transposed and B transposed. The C control created and destroyed a warmed FP32 descriptor. Each process timed the C++ case first. A 1 in the order row means the submitted library ran first in that pair. Bold marks the faster observed time in each pair.

| Pair | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Submitted first | 1 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 1 | 1 | 0 | 1 | 1 | 0 | 1 | 0 |
| C++ submitted | **2032.791** | 3128.163 | 2048.927 | 2039.026 | 2079.893 | 2074.797 | 2098.301 | 2036.954 | 2044.666 | 2071.838 | 2077.356 | 2055.872 | 2034.296 | 2063.76 | 2117.097 | 2060.077 |
| C++ review branch | 2740.385 | **1373.296** | **1402.913** | **1354.25** | **1361.969** | **1364.932** | **1352.978** | **1361.031** | **1403.167** | **1353.259** | **1417.017** | **1355.007** | **1373.153** | **1376.781** | **1391.029** | **1388.046** |
| C descriptor submitted | **287.605** | 361.24 | 292.39 | 290.713 | 294.851 | 290.312 | 293.274 | 293.624 | 293.733 | 294.708 | 288.64 | 299.508 | 295.327 | 283.596 | 287.23 | 317.417 |
| C descriptor review branch | 324.865 | **260.021** | **258.396** | **262.228** | **255.984** | **259.121** | **261.354** | **257.68** | **257.404** | **259.967** | **261.617** | **251.943** | **263.595** | **267.705** | **256.885** | **271.909** |

</details>

<details>
<summary>64³ CGEMM completion on MI300X against develop 85e0299c86e</summary>

Each entry is microseconds per call, averaged over a batch of 600 calls with a single stream synchronization at the end. The Release builds used ROCm 7.2.1, a 304-CU gfx942 device, the same device library, and the same algorithm selected before timing. The order rows show which library and mode ran first in each pair. Both libraries in a pair used the same mode order.

**Fresh descriptor per call**

| Pair | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Develop first | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 1 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 1 |
| Fresh descriptor first | 0 | 1 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| Develop | 8.79687 | 8.34062 | 8.65664 | 8.16792 | 8.50735 | 8.17484 | 8.42622 | 8.10311 | 8.81912 | 8.09399 | 8.54686 | 8.97453 | 8.53349 | 8.89226 | 8.44326 | 8.27323 |
| Cache and safety fixes | **6.05665** | **5.66875** | **6.32597** | **5.70466** | **5.64811** | **5.69356** | **5.67602** | **5.80556** | **6.30946** | **5.75563** | **5.40488** | **6.19227** | **6.36965** | **6.24812** | **6.33558** | **5.58318** |

**Reused descriptor**

| Pair | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Develop first | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 1 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 1 |
| Fresh descriptor first | 0 | 1 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| Develop | 5.26722 | 5.84741 | **5.16602** | **5.48313** | **5.71673** | 5.8025 | 5.59137 | **4.83557** | **5.22493** | **4.83348** | 5.26983 | 5.23496 | **5.18035** | 5.25761 | **5.13813** | 5.5627 |
| Cache and safety fixes | **5.16721** | **5.83545** | 5.28984 | 5.65211 | 5.75535 | **5.75166** | **5.5674** | 5.87466 | 5.2408 | 5.69456 | **5.05214** | **5.23406** | 5.28646 | **5.16971** | 5.28512 | **4.87581** |

</details>

## Allocation failure reproduction

Build the host library with shared linking. Compile and run the following source against each build by setting `BUILD_DIR` to its build directory and `SRC_DIR` to the repository checkout.

```sh
"$ROCM_PATH/bin/amdclang++" -std=c++20 -D__HIP_PLATFORM_AMD__ -pthread \
  -I"$SRC_DIR/projects/hipblaslt/library/include" -I"$BUILD_DIR/library/include" \
  -I"$ROCM_PATH/include" allocation_probe.cpp -L"$BUILD_DIR/library" -lhipblaslt \
  -Wl,-rpath-link,"$BUILD_DIR/tensilelite" -Wl,-rpath-link,"$ROCM_PATH/lib" -o allocation_probe
LD_LIBRARY_PATH="$BUILD_DIR/library:$BUILD_DIR/tensilelite:$ROCM_PATH/lib" ./allocation_probe
```

```cpp
#include <hipblaslt/hipblaslt.h>

#include <cstddef>
#include <cstdio>
#include <cstdlib>
#include <new>
#include <thread>

thread_local int fail_after = -1;

void* operator new(std::size_t size)
{
    if(fail_after >= 0 && fail_after-- == 0)
        throw std::bad_alloc();
    if(auto p = std::malloc(size ? size : 1))
        return p;
    throw std::bad_alloc();
}

void operator delete(void* p) noexcept
{
    std::free(p);
}

void operator delete(void* p, std::size_t) noexcept
{
    std::free(p);
}

int main()
{
    int failures = 0;
    for(int index = 0; index < 120; ++index)
    {
        int result = 0;
        std::thread([&] {
            hipblasLtMatmulDesc_t desc = nullptr;
            fail_after = index;
            auto status = hipblasLtMatmulDescCreate(&desc, HIPBLAS_COMPUTE_32F, HIP_R_32F);
            bool injected = fail_after < 0;
            fail_after = -1;
            if(!injected)
                return;
            if(status == HIPBLAS_STATUS_SUCCESS || desc)
            {
                std::fprintf(stderr, "Allocation %d: status=%d, descriptor=%p\n",
                             index, static_cast<int>(status), static_cast<void*>(desc));
                std::exit(1);
            }
            for(int i = 0; i < 2; ++i)
            {
                status = hipblasLtMatmulDescCreate(&desc, HIPBLAS_COMPUTE_32F, HIP_R_32F);
                if(status != HIPBLAS_STATUS_SUCCESS || !desc
                   || hipblasLtMatmulDescDestroy(desc) != HIPBLAS_STATUS_SUCCESS)
                    std::exit(2);
            }
            result = 1;
        }).join();
        if(!result)
            break;
        ++failures;
    }
    std::printf("%d injected allocation failures preserved a null output and successful retries\n",
                failures);
    return failures > 0 ? 0 : 3;
}
```
