<div align="center">

[← Cloud Computing](../Cloud-Computing/) &nbsp; / &nbsp; **PARALLEL & GPU COMPUTING** &nbsp; / &nbsp; [Semester 05 →](../)

# Parallel & GPU Computing

**Eight threads gave me a 2.98× speedup. Where did the rest go?**

![C](https://img.shields.io/badge/C-334155?style=for-the-badge&logo=c&logoColor=white)
![OpenMP](https://img.shields.io/badge/OpenMP-11666D?style=for-the-badge)
![Open MPI](https://img.shields.io/badge/Open_MPI-234D70?style=for-the-badge)
![CUDA](https://img.shields.io/badge/CUDA-477A08?style=for-the-badge&logo=nvidia&logoColor=white)

</div>

I used the same matrix multiplication problem to explore three ways of organizing work. With one thread, I had a baseline. With OpenMP, I had to decide which loop iterations could run independently. With MPI, I also had to decide which data each machine needed before it could start.

## The first speedup I had to explain

| 4,000 × 4,000 matrix multiplication | Time | Speedup | Parallel efficiency |
| --- | ---: | ---: | ---: |
| [Sequential C](./exp-01-SequentialModelling/EXP-1-SequentialModelling.md) | 246.61 s | 1.00× | Baseline |
| [OpenMP · 8 threads](./exp-02-openmp/02-OpenMP.md) | 82.75 s | **2.98×** | **37.3%** |

The parallel run saved about **164 seconds**. Dividing speedup by thread count gave me a second measure, parallel efficiency. The timings alone couldn’t tell me how much of the gap came from memory traffic, scheduling or other overhead. That made the next experiment especially useful.

### Same increments, different memory layout

In the [false sharing experiment](./EXP-4-Cache-Coherence/false_sharing.c), each thread updates its own counter. I compared counters stored side by side with counters spaced eight `long` values apart. When two cores write to different counters on the same cache line, they can repeatedly invalidate each other’s cached copy. Moving the counters apart lets me test that effect while keeping the arithmetic unchanged.

## Experiment guide

| Lab | Idea I explored | Tech stack |
| --- | --- | --- |
| [01 · Sequential modelling](./exp-01-SequentialModelling/EXP-1-SequentialModelling.md) | Establish a reference result and execution time for matrix multiplication. | C, macOS |
| [02 · Shared memory](./exp-02-openmp/02-OpenMP.md) | Assign independent output rows to threads sharing the input matrices. | C, OpenMP |
| [03 · Distributed memory](./exp-03-mpi/03-MPI.md) | Scatter rows of A, broadcast B and gather the product across four Ubuntu VMs. | C, Open MPI, Ubuntu |
| [04 · Cache coherence](./EXP-4-Cache-Coherence/false_sharing.c) | Compare adjacent and padded counters to investigate false sharing. | C, OpenMP |
| [05 · Neural network layers](./EXP-5-Neural-Network-in-CUDA/) | Implement matrix multiplication with bias, ReLU and sigmoid, then verify the outputs against a CPU reference. | NVIDIA CUDA, CUDA events |
| [Team evaluation · Vector addition](./lab-eval-parallel-vector-addition/) | Vary thread count and test vectors of 1 million to 100 million elements to study scaling. | C, OpenMP, shell scripts |

## CUDA performance from two perspectives

For the [neural network layers](./EXP-5-Neural-Network-in-CUDA/), I timed the GPU kernels with inputs already on the device and then measured the full operation, including transfers and synchronization. Both runs used an NVIDIA RTX 4500 Ada Generation GPU.

| Run | CPU compute | GPU kernels | GPU end to end | Kernel speedup | End-to-end speedup |
| --- | ---: | ---: | ---: | ---: | ---: |
| 1 | 0.7222 ms | 0.0197 ms | 0.0661 ms | 36.75× | **10.93×** |
| 2 | 0.7204 ms | 0.0428 ms | 0.1791 ms | 16.81× | **4.02×** |

**Correctness check** · The kernel tests passed and the reported maximum absolute difference between CPU and GPU outputs was `0.000000`.

The two runs varied enough that I’d report both. For a pipeline that keeps data on the GPU, kernel time helps me locate expensive operations. For a caller that sends inputs from the CPU and needs the result back, end-to-end time answers the more useful question.

---

[← Cloud Computing](../Cloud-Computing/) &nbsp; · &nbsp; [Semester overview](../)
