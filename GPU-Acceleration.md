## What is GPU Acceleration
GPU Acceleration refers to utilising the GPU (graphics processing unit) on top of the standard CPU to perform computationally-intesive tasks more efficiently. The tasks are parallelized on the GPU by writing code in the kernels. GPU Acceleration can be achieved using the NVIDIA CUDA toolkits and libraries where multiple threads execute the kernel code in parallel and help break the tasks into smaller, independent tasks.

## Our GPU Acceleration implementation
We experimented it with the 1d RLE algorithm by first allocating memory for sharing the dataset of block slices to be compressed into the GPU in a unified memory space with a cudaMalloc function and cudaMemcpy for copying the dataset over, and conversely have a cudaFree to deallocate memory after copying the data back from the GPU kernel after compression is done. 
During the process, the compressBlock function is made global to be executed on the GPU and callable from the host. Since the function will be run in parallel by multiple threads, the starting indices are also mapped to different threads with a unique thread ID each for tracking. However, the kernel is launched with a fixed number of threads and threads per block to map with the size and dimension of dataset to be compressed. (4,4,4 for intro).

## Interface
GPU Acceleration with CUDA Guide:
[https://developer.nvidia.com/how-to-cuda-c-cpp](https://developer.nvidia.com/how-to-cuda-c-cpp)

## Complexities
## Future developments
We explored using the CUDA framework for GPU acceleration, ultimately we decided against it due to the complexity involved in implementing compressors in CUDA in limited timeframe. However, we did manage to test it out with a few simpler algorithms like 1D RLE.