This is a review from an agent with an automatic prompt from the reviewer

**PR reviewed:** [ROCm/rocm-libraries#17319](https://github.com/ROCm/rocm-libraries/pull/17319)

Independent review of submitted head `346e74db4b50ac35e8e1996c511f04a59c816773` against merge base `f69f66be83bf3feffb26bcec9e900fbb4205e54b`. I reviewed descriptor lifetime, allocation failure, and setup cost across the C API, its rocBLAS caller, and the C++ GEMM constructors. Two commits on the suggestions branch cover the four review items below. The branch is based directly on the submitted head. [Suggestion branch](https://github.com/newling/rocm-libraries/tree/review/pr17319-suggestions) · [Compare the two commits](https://github.com/newling/rocm-libraries/compare/346e74db4b50ac35e8e1996c511f04a59c816773...3c76606e7c65474d0a410fa171b9b85e4bd385f2)

## Tests

Both revisions built on Linux with ROCm 7.2.0, AMD clang 22, and rocRoller disabled. With the same client binary, `MatmulDescRecycle.smoke_CreateAndDestroyDuringThreadExit` segfaulted against the submitted library and passed against the suggestions branch. The branch passed 204 focused tests on gfx1201, with one skip for the disabled rocRoller path. The submitted library returned `HIPBLAS_STATUS_ALLOC_FAILED` with a non-null descriptor on the second allocation. The branch passed all 68 injected failure positions, leaving the output null and completing two create/destroy retries after each.

The Windows and gfx942 local-kernel merge builds failed in the rocRoller-off test because it used a macro removed from the test harness. That call site was migrated on develop in #17323. [Windows job](https://github.com/ROCm/rocm-libraries/actions/runs/47552103256/job/145940474077) · [gfx942 job](https://github.com/ROCm/rocm-libraries/actions/runs/47550824719/job/145769977815) · [Upstream fix](https://github.com/ROCm/rocm-libraries/pull/17323)

## Summary

The hipBLASLt backend in rocBLAS creates a matmul descriptor for each GEMM. Moving the optimization into hipBLASLt, which owns the descriptor state, also serves direct C API callers. The public `hipblasLtMatmulDesc_t` is an opaque pointer that a caller can store on its stack. Each call to create still heap-allocates the descriptor itself. The cache recycles the separate host-side `TensileDataGemm` object owned through the descriptor's `m_data`. It returns an object to the cache when the descriptor still holds the original problem data and is its sole owner. On reuse, assignment from a clean default resets the problem and auxiliary fields, and the vectors can retain their heap allocations. [rocBLAS call site](https://github.com/ROCm/rocm-libraries/blob/f69f66be83bf3feffb26bcec9e900fbb4205e54b/projects/rocblas/library/src/hipblaslt_host.cpp#L724) · [Public handle type](https://github.com/ROCm/rocm-libraries/blob/346e74db4b50ac35e8e1996c511f04a59c816773/projects/hipblaslt/library/include/hipblaslt/hipblaslt.h#L753-L757) · [Create and destroy](https://github.com/ROCm/rocm-libraries/blob/346e74db4b50ac35e8e1996c511f04a59c816773/projects/hipblaslt/library/src/amd_detail/rocblaslt/src/rocblaslt_auxiliary.cpp#L1829-L1889) · [Cache and reset](https://github.com/ROCm/rocm-libraries/blob/346e74db4b50ac35e8e1996c511f04a59c816773/projects/hipblaslt/library/src/amd_detail/rocblaslt/src/tensile_host.cpp#L4338-L4396)

### Why 64³ and what the timings measure

A 64³ CGEMM is short enough for a few microseconds of per-call host setup to affect the rate at which work reaches the GPU. It was a probe for the rocBLAS backend gap. The PR also reports the median across 294 sub-20-µs CGEMM NT shapes falling from 15.1 to 10.4 µs, and shows small-shape improvements in four precisions. These are microbenchmarks. The frequency of these calls and their impact on application runtime remain open. [Prior rocBLAS proposal](https://github.com/ROCm/rocm-libraries/pull/17265) · [PR measurements](https://github.com/ROCm/rocm-libraries/pull/17319)

By default, `rocblas-bench gemm_ex` places HIP events around the warmed loop and reports elapsed time per hot iteration. `ROCBLAS_BENCH_STREAM_SYNC=1` switches to host-wall timing with stream synchronization. Both cover GPU completion, and host submission gaps can show up when the stream runs out of queued work. The PR leaves that timer setting unspecified for the rocBLAS runs. The direct hipBLASLt probe below records host wall time at the end of submission and again after stream synchronization. [Benchmark loop](https://github.com/ROCm/rocm-libraries/blob/f69f66be83bf3feffb26bcec9e900fbb4205e54b/projects/rocblas/clients/include/blas_ex/testing_gemm_ex.hpp#L720-L763) · [Timer implementation](https://github.com/ROCm/rocm-libraries/blob/f69f66be83bf3feffb26bcec9e900fbb4205e54b/projects/rocblas/clients/common/client_utility.cpp#L316-L368)

### MI300X results and low-reuse workloads

The reported MI300A results (228 CUs) agree in direction and scale with the MI300X test (304 CUs) of the cache plus safety fixes (`04459dd8815` against develop `85e0299c86e`). Both GPUs are gfx942. Warm descriptor create/destroy went from 2.6 to 0.43 µs on MI300A and from 2.697 to 0.392 µs on MI300X. For direct C API 64³ CGEMM with a fresh descriptor per call, the reported MI300A range went from 13.2–14.7 to 8.5–8.9 µs. The MI300X measurements cover the direct hipBLASLt path, with the rocBLAS sweep and Tensile backend comparison coming from the PR's MI300A experiments. [PR measurements](https://github.com/ROCm/rocm-libraries/pull/17319)

Each row reports medians from 16 paired runs of complex FP32 NT GEMM. Both builds used the same preselected kernel for each size and produced the expected final outputs. The batches use one stream sync at the end. In the fresh-thread case, each worker's timer starts after device selection and ends at stream sync. Thread startup and exit, including thread-local cache teardown, are outside that interval.

| Workload | Host submission (µs/GEMM) | Through completion (µs/GEMM) | Paired median completion saving (95% bootstrap interval, µs) |
| --- | ---: | ---: | ---: |
| 64³, fresh descriptor per call | 8.449 → 5.755 | 8.475 → 5.781 | 2.577 [2.338, 2.740] |
| 64³, keep one descriptor for the batch | 5.183 → 5.234 | 5.262 → 5.288 | −0.007 [−0.124, 0.051] |
| 512³, fresh descriptor per call | 9.514 → 6.238 | 23.049 → 23.052 | 0.019 [−0.021, 0.032] |
| 64³, fresh descriptor per call in the lifetime experiment | 8.105 → 5.788 | 8.128 → 5.810 | 2.483 [2.296, 2.603] |
| 64³, create and submit in groups of 32 before destroying any | 8.894 → 7.436 | 8.917 → 7.461 | 1.968 [1.502, 1.982] |
| 64³, one GEMM per fresh thread | 13.863 → 13.105 | 25.703 → 25.247 | 0.488 [0.291, 0.588] |

The repeated 512³ calls finished at the same rate within measurement uncertainty even though the host submitted faster. The reused-descriptor control also had no measurable completion gain.

Each thread has a slot per internal data-type and compute-type pair, so alternating shapes or transposes can still reuse the same object. When 32 descriptors with the same key are live together, at most one in the batch gets the spare. The remaining creates still allocate fresh problem data, and they can copy the existing default. Develop builds the default from scratch and copies it into shared storage on every create. [Develop setup](https://github.com/ROCm/rocm-libraries/blob/85e0299c86ebad161dae4d890cd90fc18bbd1692/projects/hipblaslt/library/src/amd_detail/rocblaslt/src/tensile_host.cpp#L4262-L4291)

A fresh thread starts with an empty cache and gained much less. Cold descriptor create/destroy alone fell from 3.761 to 3.165 µs when timed inside the thread. The tested regions showed no measurable slowdown. A workload that pays for cache initialization and teardown every time without reusing a slot can incur extra work, and the fresh-thread timing leaves the full worker lifetime unmeasured.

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

Keep one spare per initialized type pair per thread. This serves the repeated create/destroy workload and bounds the retained object count. Each slot also keeps a clean default for reset. Threads that touch many type pairs or see large problem-state allocations can retain more host memory until they exit. The PR estimates about 36 KB per spare. [Cache implementation](https://github.com/ROCm/rocm-libraries/blob/346e74db4b50ac35e8e1996c511f04a59c816773/projects/hipblaslt/library/src/amd_detail/rocblaslt/src/tensile_host.cpp#L4338-L4396) · [PR description](https://github.com/ROCm/rocm-libraries/pull/17319)

Caller-side descriptor reuse is simpler when the caller controls the lifecycle. Keeping one descriptor for the batch avoids creating and destroying it per operation.

Moving the freshly constructed default into shared storage is a smaller library-side change. In a host-only probe, that uncached path took 1.386 µs per descriptor lifetime, versus 0.257 µs with a warm cache. The uncached case ran after cache teardown to force that path. Constructing from the real inputs at first use would eliminate the placeholder problem. That design would need coordinated changes in heuristic lookup, algorithm support checks, and launch. [Uncached fallback](https://github.com/newling/rocm-libraries/blob/5ac7d347e2dea0a368cf656bc13176174017b21c/projects/hipblaslt/library/src/amd_detail/rocblaslt/src/tensile_host.cpp#L4389-L4413)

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
<summary>64³ and 512³ CGEMM and warm descriptor timings on MI300X</summary>

Each GEMM entry is microseconds per call, averaged over a batch of 600 calls at 64³ or 120 calls at 512³. Each process warmed the same sampled mode for 100 calls. The completion interval includes one stream synchronization after the timed batch. The Release builds used ROCm 7.2.1, a 304-CU gfx942 device, one pinned host CPU, the same device library, and the same algorithm for each size (112680 and 112738, respectively). Both libraries in a pair used the same mode order. The host-only descriptor probe reports microseconds per create/destroy pair averaged over 200,000 lifetimes after 1,000 warm-up lifetimes. A 1 in an order row means that variant or mode ran first. Bold marks the faster observed time in each pair.

**64³ with a fresh descriptor per call**

| Pair | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Develop first | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 1 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 1 |
| Fresh descriptor mode first | 0 | 1 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| Develop submission | 8.76644 | 8.31621 | 8.63242 | 8.1445 | 8.47983 | 8.15039 | 8.40152 | 8.08254 | 8.79532 | 8.07316 | 8.52286 | 8.94818 | 8.51094 | 8.86734 | 8.41779 | 8.24887 |
| Cache and safety fixes submission | **6.03104** | **5.64515** | **6.30253** | **5.68051** | **5.617** | **5.66727** | **5.65288** | **5.78** | **6.28809** | **5.7302** | **5.38343** | **6.16321** | **6.34499** | **6.22436** | **6.31303** | **5.56233** |
| Develop completion | 8.79687 | 8.34062 | 8.65664 | 8.16792 | 8.50735 | 8.17484 | 8.42622 | 8.10311 | 8.81912 | 8.09399 | 8.54686 | 8.97453 | 8.53349 | 8.89226 | 8.44326 | 8.27323 |
| Cache and safety fixes completion | **6.05665** | **5.66875** | **6.32597** | **5.70466** | **5.64811** | **5.69356** | **5.67602** | **5.80556** | **6.30946** | **5.75563** | **5.40488** | **6.19227** | **6.36965** | **6.24812** | **6.33558** | **5.58318** |

**64³ with one descriptor kept for the batch**

| Pair | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Develop first | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 1 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 1 |
| Fresh descriptor mode first | 0 | 1 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| Develop submission | 5.19452 | 5.82435 | **5.1366** | **5.46098** | **5.69304** | 5.77585 | 5.56918 | **4.80372** | 5.18004 | **4.80452** | 5.18412 | 5.16886 | **5.09776** | 5.18171 | **5.10076** | 5.53966 |
| Cache and safety fixes submission | **5.12552** | **5.81322** | 5.21136 | 5.62698 | 5.7317 | **5.72996** | **5.54554** | 5.85183 | **5.14815** | 5.67104 | **4.96997** | **5.14121** | 5.21622 | **5.12672** | 5.25187 | **4.85112** |
| Develop completion | 5.26722 | 5.84741 | **5.16602** | **5.48313** | **5.71673** | 5.8025 | 5.59137 | **4.83557** | **5.22493** | **4.83348** | 5.26983 | 5.23496 | **5.18035** | 5.25761 | **5.13813** | 5.5627 |
| Cache and safety fixes completion | **5.16721** | **5.83545** | 5.28984 | 5.65211 | 5.75535 | **5.75166** | **5.5674** | 5.87466 | 5.2408 | 5.69456 | **5.05214** | **5.23406** | 5.28646 | **5.16971** | 5.28512 | **4.87581** |

**512³ with a fresh descriptor per call**

| Pair | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Develop first | 1 | 1 | 0 | 0 | 1 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 |
| Fresh descriptor mode first | 0 | 1 | 1 | 1 | 0 | 1 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 |
| Develop submission | 9.82911 | 9.51814 | 9.50946 | 9.59902 | 9.62263 | 9.32836 | 10.60467 | 9.89103 | 9.53851 | 9.38503 | 9.17938 | 9.76576 | 9.39963 | 9.33745 | 9.46306 | 9.45196 |
| Cache and safety fixes submission | **6.2951** | **6.03422** | **6.17234** | **6.36996** | **6.23217** | **6.46436** | **6.03538** | **6.02846** | **6.18827** | **6.3269** | **6.17643** | **6.24402** | **6.28867** | **6.25179** | **6.02236** | **6.27182** |
| Develop completion | 22.79854 | **23.33751** | **23.32298** | **23.34778** | 22.84085 | 23.37414 | **23.25697** | **23.3305** | 22.80488 | 22.79837 | 23.33926 | 22.7881 | 22.80914 | 22.80838 | 23.48122 | **22.78426** |
| Cache and safety fixes completion | **22.7851** | 23.38257 | 23.39317 | 23.36838 | **22.76883** | **23.33275** | 23.39433 | 23.3855 | **22.78627** | **22.77317** | **23.31531** | **22.76891** | **22.78728** | **22.75306** | **23.40026** | 22.78944 |

**512³ with one descriptor kept for the batch**

| Pair | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Develop first | 1 | 1 | 0 | 0 | 1 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 |
| Fresh descriptor mode first | 0 | 1 | 1 | 1 | 0 | 1 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 |
| Develop submission | **5.62686** | 5.75605 | 5.79736 | **5.79603** | 5.85211 | 5.94033 | 6.94156 | 5.75863 | **5.51002** | **5.69396** | **5.75029** | 5.78852 | **5.69187** | 5.73202 | 5.99057 | **5.47547** |
| Cache and safety fixes submission | 5.73185 | **5.75556** | **5.74662** | 5.92523 | **5.62161** | **5.43558** | **5.52837** | **5.72633** | 5.70314 | 5.832 | 5.86454 | **5.67018** | 5.77959 | **5.66142** | **5.68412** | 5.78209 |
| Develop completion | **23.26139** | **22.76523** | **22.77608** | **22.77867** | 23.26464 | **22.76082** | 22.77867 | 22.78284 | 23.2987 | 23.3466 | 22.77492 | **23.28568** | **23.32107** | 23.32882 | **22.76057** | **23.25363** |
| Cache and safety fixes completion | 23.44216 | 22.77225 | 22.77642 | 22.78919 | **23.25488** | 22.76891 | **22.76899** | **22.77742** | **23.29845** | **23.19079** | **22.77166** | 23.33266 | 23.33092 | **23.31681** | 22.77367 | 23.32349 |

**Warm descriptor create/destroy**

| Pair | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Develop first | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 1 | 1 | 0 | 1 | 1 | 0 | 1 |
| Develop create/destroy | 2.69841 | 2.74548 | 2.67883 | 2.69677 | 2.68590 | 2.68658 | 2.68227 | 2.72066 | 2.70165 | 2.68247 | 2.69317 | 2.69721 | 2.68357 | 2.75089 | 2.71250 | 2.71307 |
| Cache and safety fixes create/destroy | **0.39185** | **0.39211** | **0.39183** | **0.39587** | **0.38325** | **0.39149** | **0.39912** | **0.38750** | **0.38191** | **0.39153** | **0.39361** | **0.39254** | **0.38609** | **0.39290** | **0.39207** | **0.39256** |

</details>

<details>
<summary>Descriptor lifetime experiments on MI300X</summary>

The same-thread entries report microseconds per 64³ GEMM averaged over a batch of 640 calls after 128 warm-up calls, with one stream synchronization at the end. The fresh-thread GEMM entries are medians across 128 workers that each select the device and time their first create, submit, destroy, and stream synchronization. The host-only entries are medians across 256 fresh workers that create and destroy one descriptor each. Each fresh-worker timer runs inside the thread and ends before thread exit. The tests used complex FP32 NT, the same preselected kernel (112680) and one pinned CPU. Both libraries in a pair used the same sequential/overlap order, followed by the fresh-thread GEMM and host-only runs. A 1 in an order row means that variant or mode ran first. Bold marks the faster observed time in each pair.

**One descriptor at a time**

| Pair | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Develop first | 1 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 1 | 1 | 0 | 1 | 1 | 0 | 1 | 0 |
| Sequential first | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 1 | 0 | 1 | 0 | 0 | 1 | 1 | 1 |
| Develop submission | 9.20615 | 9.43533 | 8.79521 | 8.13588 | 8.37790 | 8.96903 | 7.88531 | 8.15483 | 8.03753 | 8.07512 | 8.06814 | 9.14208 | 8.01343 | 8.07306 | 8.06110 | 8.07091 |
| Cache and safety fixes submission | **6.58890** | **6.57594** | **5.37063** | **5.78325** | **5.68163** | **6.64753** | **6.64928** | **5.95790** | **5.73507** | **6.54371** | **5.52741** | **6.60732** | **5.40994** | **5.79271** | **5.55328** | **5.60359** |
| Develop completion | 9.22876 | 9.45982 | 8.81693 | 8.15893 | 8.40145 | 8.99317 | 7.90790 | 8.17607 | 8.05930 | 8.09579 | 8.08808 | 9.16460 | 8.03343 | 8.09260 | 8.08252 | 8.09723 |
| Cache and safety fixes completion | **6.61024** | **6.59962** | **5.38983** | **5.80484** | **5.71341** | **6.66931** | **6.67088** | **5.98351** | **5.76350** | **6.56569** | **5.54943** | **6.62824** | **5.42996** | **5.81523** | **5.59045** | **5.62379** |

**Groups of 32 overlapping descriptors**

| Pair | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Develop first | 1 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 1 | 1 | 0 | 1 | 1 | 0 | 1 | 0 |
| Sequential first | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 1 | 0 | 1 | 0 | 0 | 1 | 1 | 1 |
| Develop submission | 9.38651 | 9.67803 | 9.31172 | 9.32898 | 9.43417 | 9.39604 | 8.78961 | 8.75602 | 8.59901 | 8.95702 | 8.63635 | 9.55551 | 8.83093 | 8.66966 | 8.65886 | 8.69141 |
| Cache and safety fixes submission | **7.39444** | **7.36245** | **6.90781** | **7.46496** | **7.60754** | **7.44182** | **7.48667** | **8.28767** | **7.42927** | **7.44938** | **6.66215** | **7.46265** | **6.85122** | **7.60480** | **6.68355** | **6.71052** |
| Develop completion | 9.41151 | 9.70689 | 9.33751 | 9.35533 | 9.45832 | 9.43097 | 8.81289 | 8.77900 | 8.62002 | 8.97917 | 8.65598 | 9.58137 | 8.85398 | 8.69100 | 8.67921 | 8.71157 |
| Cache and safety fixes completion | **7.42074** | **7.38782** | **6.92986** | **7.48803** | **7.62804** | **7.46936** | **7.50991** | **8.31282** | **7.45238** | **7.47689** | **6.68180** | **7.48654** | **6.87232** | **7.62933** | **6.70380** | **6.73009** |

**One GEMM per fresh thread**

| Pair | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Develop first | 1 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 1 | 1 | 0 | 1 | 1 | 0 | 1 | 0 |
| Develop submission | 13.77000 | 14.38150 | 13.53500 | 13.65550 | 14.13100 | 13.71500 | 13.53050 | 13.90550 | 13.69000 | 13.82100 | 14.00550 | 13.97550 | 13.92550 | 13.59000 | 14.29650 | 14.03600 |
| Cache and safety fixes submission | **13.16450** | **13.20950** | **12.98400** | **12.95900** | **13.10950** | **12.93900** | **13.15900** | **13.04500** | **12.79900** | **13.16000** | **13.01900** | **13.09950** | **13.25000** | **13.16950** | **13.60000** | **12.88900** |
| Develop completion | 25.44300 | 26.40900 | 25.42300 | 25.39800 | 25.97300 | 25.69300 | **25.39800** | 25.66300 | 25.54800 | 25.71300 | 25.87350 | 25.88350 | 25.96900 | 25.32300 | 26.09900 | 25.86900 |
| Cache and safety fixes completion | **25.33250** | **25.24300** | **25.14750** | **25.10700** | **25.25800** | **25.11250** | 25.41800 | **25.19750** | **25.03700** | **25.34750** | **25.28750** | **25.24300** | **25.55300** | **25.25200** | **25.56300** | **24.92200** |

**Host-only create/destroy on fresh threads**

| Pair | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Develop first | 1 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 1 | 1 | 0 | 1 | 1 | 0 | 1 | 0 |
| Develop create/destroy | 3.80100 | 3.69600 | 3.71050 | 3.72550 | 3.70550 | 3.90050 | 3.73500 | 3.88500 | 3.67050 | 3.75600 | 3.71500 | 3.85100 | 3.76600 | 3.84600 | 3.77050 | 3.77600 |
| Cache and safety fixes create/destroy | **3.04500** | **3.14950** | **3.08500** | **3.17450** | **3.14500** | **3.17500** | **3.12500** | **3.15500** | **3.20500** | **3.18400** | **3.29500** | **3.25950** | **3.42500** | **3.12500** | **3.18500** | **3.14400** |

</details>

<details>
<summary>Host-only descriptor setup with and without recycling</summary>

Each entry is nanoseconds per create/destroy pair, averaged over 200,000 iterations after 1,000 warm-up lifetimes on one pinned Threadripper CPU. The submitted and fixed cache runs timed a warmed thread. The uncached case used the fixed library and timed the same API loop from a thread-local destructor after the slot map had been destroyed. The run-order row labels that case as fresh. Bold marks the fastest observed time in each group.

| Pair | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Run order | fixed → fresh → submitted | submitted → fresh → fixed | fixed → fresh → submitted | fresh → fixed → submitted | fixed → submitted → fresh | fixed → fresh → submitted | fixed → submitted → fresh | fixed → submitted → fresh | submitted → fixed → fresh | submitted → fixed → fresh | fresh → fixed → submitted | fixed → submitted → fresh |
| Submitted cache | 296.332 | 297.310 | 293.373 | 287.829 | 295.908 | 293.220 | 288.788 | 305.679 | 297.716 | 293.750 | 294.224 | 292.061 |
| Cache and safety fixes | **257.124** | **252.729** | **276.853** | **265.460** | **254.075** | **248.706** | **259.601** | **269.894** | **252.685** | **255.950** | **254.924** | **263.118** |
| Uncached fallback | 1391.559 | 1393.041 | 1386.278 | 1382.966 | 1386.589 | 1383.427 | 1374.529 | 1399.046 | 1391.407 | 1391.745 | 1377.738 | 1380.583 |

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
