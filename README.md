<div align="center">

**SEMESTER 05 &nbsp; / &nbsp; COMPUTER SCIENCE & ENGINEERING**

# Cloud Computing · Parallel & GPU Computing

**How does a service keep running when a pod disappears?**  
**How much faster is a GPU once the data has to travel?**

[Cloud Computing](#cloud-computing) &nbsp; · &nbsp; [Parallel & GPU Computing](#parallel--gpu-computing) &nbsp; · &nbsp; [Tech stack](#tech-stack)

</div>

---

Two experiments changed how I read a benchmark. In Kubernetes, I scaled an application to five replicas and counted how many requests each one served. In CUDA, I timed the same computation twice, changing where I started and stopped the clock. Both taught me to ask **what a number actually measures** before using it to defend a design choice.

<table>
<tr>
<td width="50%" valign="top">

### 100 requests · 5 pods

**23 &nbsp; / &nbsp; 30 &nbsp; / &nbsp; 15 &nbsp; / &nbsp; 20 &nbsp; / &nbsp; 12**

Every replica served traffic. The busiest handled 2.5 times as many requests as the quietest. I learned to check the distribution behind a successful response.

[Inspect the Kubernetes test →](./Cloud-Computing/Exp-04-Load-balancing-kubernetes/)

</td>
<td width="50%" valign="top">

### 36.75× → 10.93×

**Kernel only → end to end**

In the first CUDA run, including transfers and synchronization brought the measured speedup down to 10.93×. That second figure is what I’d use to describe the full operation.

[Inspect the CUDA timings →](./Parallel-Computing-GPU/EXP-5-Neural-Network-in-CUDA/)

</td>
</tr>
</table>

## Cloud Computing

I started with the machine running an application. By the end, I could trace a request across services, deliberately take a dependency offline and explain how the failure reached the client.

| Lab | What I tested | What I learned |
| --- | --- | --- |
| [Hypervisor analysis](./Cloud-Computing/Exp-01-Hypervisor-Analysis/results/performance-analysis.md) | Compared Ubuntu guests on Proxmox VE and VMware Workstation. | Where the hypervisor sits and how the host affects a comparison. |
| [VM vs. container](./Cloud-Computing/Exp-02-Vm-vs-container-performance/) | Benchmarked CPU, memory, disk I/O and two FastAPI endpoints, with Docker running inside the Ubuntu VM. | How to control resource limits and separate hardware benchmarks from application throughput. |
| [Hospital microservices](./Cloud-Computing/Exp-03-Hospital-Management-Microservices/) | Stopped the patient service and observed an HTTP `503` from the appointment API. | A process can be running while a request fails. Dependency checks help explain why. |
| [Kubernetes load balancing](./Cloud-Computing/Exp-04-Load-balancing-kubernetes/) | Sent 100 requests at three and five replicas, then tested pod replacement. | The Service routes traffic while the Deployment’s ReplicaSet restores the replica count. |
| [Infrastructure as code](./Cloud-Computing/Terraform-IaC/main.tf) | Used Terraform’s local provider to manage a file. | How a resource definition describes the state Terraform should maintain. |

**Lab evaluations** &nbsp; [Library management](./Cloud-Computing/Evaluation/01-Microservice_Library_Management/) connected books, members and loans through separate APIs. [Resource quotas](./Cloud-Computing/Evaluation/02-Resource-Quota/) showed me how to distinguish a container limit violation from a namespace running out of capacity.

## Parallel & GPU Computing

I used matrix multiplication to study three ways to organize the same work. Keeping the computation familiar made it easier to see what changed when threads shared memory or processes had to exchange data.

| Lab | How the work was organized | What I learned |
| --- | --- | --- |
| [Sequential C](./Parallel-Computing-GPU/exp-01-SequentialModelling/EXP-1-SequentialModelling.md) | Multiplied two 4,000 × 4,000 matrices on one thread. | Establish a baseline and verify the result before measuring speedup. |
| [OpenMP](./Parallel-Computing-GPU/exp-02-openmp/02-OpenMP.md) | Split the outer loop across CPU threads. | Separate output rows let threads share inputs without competing to write the same result. |
| [Open MPI](./Parallel-Computing-GPU/exp-03-mpi/03-MPI.md) | Distributed rows across four Ubuntu VMs, broadcast the second matrix and gathered the output. | Data movement becomes part of the algorithm when each process owns its memory. |
| [Cache coherence](./Parallel-Computing-GPU/EXP-4-Cache-Coherence/false_sharing.c) | Compared adjacent and padded per-thread counters. | Even independent counters can slow each other down when they share a cache line. |
| [CUDA neural network layers](./Parallel-Computing-GPU/EXP-5-Neural-Network-in-CUDA/) | Implemented matrix multiplication with bias, ReLU and sigmoid, then checked GPU outputs against the CPU. | Validate each kernel separately and report exactly what the timer includes. |

**Team evaluation** &nbsp; In [parallel vector addition](./Parallel-Computing-GPU/lab-eval-parallel-vector-addition/), we varied vector size and thread count to see how much useful speedup each additional thread contributed.

## Tech stack

<div align="center">

![Docker](https://img.shields.io/badge/Docker-1769AA?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-6844BD?style=for-the-badge&logo=terraform&logoColor=white)
![Python](https://img.shields.io/badge/Python-234D70?style=for-the-badge&logo=python&logoColor=white)
![C](https://img.shields.io/badge/C-334155?style=for-the-badge&logo=c&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA-477A08?style=for-the-badge&logo=nvidia&logoColor=white)

</div>

| Area | Technologies used |
| --- | --- |
| Virtualization & operating systems | Proxmox VE · VMware Workstation · UTM · Ubuntu · macOS |
| APIs & containers | Python · Flask · FastAPI · HTTPX · Docker · Docker Compose |
| Infrastructure & orchestration | Terraform · Kubernetes · kubectl · YAML |
| Parallel programming | C · OpenMP · Open MPI · NVIDIA CUDA · CUDA events |

## What I’ll take into my next project

I now write down two things before a performance test starts — **what must stay correct** and **what the clock includes**. For a service, that means checking which replica answered and what happens when a dependency fails. For a GPU kernel, it means comparing the output with a CPU reference and accounting for the trip to device memory and back.

<div align="center">

[Browse cloud labs](./Cloud-Computing/) &nbsp; · &nbsp; [Browse PGC labs](./Parallel-Computing-GPU/)

</div>
