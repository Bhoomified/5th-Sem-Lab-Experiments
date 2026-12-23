<div align="center">

[← Semester 05](../) &nbsp; / &nbsp; **CLOUD COMPUTING** &nbsp; / &nbsp; [Parallel & GPU Computing →](../Parallel-Computing-GPU/)

# Cloud Computing

**How many requests can a service handle before users start waiting?**

![Docker](https://img.shields.io/badge/Docker-1769AA?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-6844BD?style=for-the-badge&logo=terraform&logoColor=white)
![Python](https://img.shields.io/badge/Python-234D70?style=for-the-badge&logo=python&logoColor=white)

</div>

I started by comparing how virtual machines and containers use resources. By the hospital management lab, I was following a single appointment request through three services. That gave me a way to connect what I saw in Docker’s CPU statistics with the delay a user would experience.

## A closer look at the appointment API

One call to `GET /appointments/1` needs both a patient record and a doctor record. We increased the number of concurrent clients and measured the full request, including both lookups.

| Concurrent clients | Requests per second ↑ | Average response ↓ | 95th percentile ↓ | Failed requests |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 41.65 | 24.11 ms | 40.66 ms | 0 |
| 2 | 79.86 | 25.03 ms | 43.79 ms | 0 |
| **4** | **127.27** | **31.37 ms** | **46.65 ms** | **0** |
| 8 | 131.42 | 61.19 ms | 85.88 ms | 0 |
| 16 | 136.51 | 116.74 ms | 147.01 ms | 0 |

*Three runs per level, after 50 warm-up requests. The 95th percentile shows how long 95% of requests took or less.* [Full benchmark and setup →](./Exp-03-Hospital-Management-Microservices/results/RESULTS.md)

**Why four clients stood out to me.** Going from 4 to 16 clients bought about 7% more throughput while the average wait grew 3.7×. Every request still succeeded. I would have missed that slowdown entirely if I had tracked only errors.

## Experiment guide

| Lab | What I did | Tools |
| --- | --- | --- |
| [01 · Hypervisors](./Exp-01-Hypervisor-Analysis/results/performance-analysis.md) | Compared Ubuntu guests on a bare-metal hypervisor and a hosted hypervisor. | Proxmox VE, VMware Workstation |
| [02 · VM and container performance](./Exp-02-Vm-vs-container-performance/) | Ran CPU, memory, disk and API tests directly in Ubuntu and inside Docker on the same VM. | UTM, Ubuntu, Docker, FastAPI |
| [03 · Hospital microservices](./Exp-03-Hospital-Management-Microservices/) | Followed an appointment lookup across services, then stopped the patient service to reproduce an HTTP `503`. | Flask, Docker Compose |
| [04 · Load balancing](./Exp-04-Load-balancing-kubernetes/) | Counted requests per pod at three and five replicas and watched the cluster replace a deleted pod. | Kubernetes, kubectl, curl |
| [Catalog deployment](./microservices-exp/deployment.yaml) | Defined CPU and memory requests and limits for a catalog container behind a ClusterIP Service. | Kubernetes, YAML |
| [Infrastructure as code](./Terraform-IaC/main.tf) | Declared a local file as a managed resource to learn how Terraform tracks state. | Terraform, local provider |

## Lab evaluations

| Challenge | What I learned to check |
| --- | --- |
| [Library management](./Evaluation/01-Microservice_Library_Management/) | Which service owns each record, and how does the loan service coordinate book availability and membership checks? |
| [Resource quotas and limit ranges](./Evaluation/02-Resource-Quota/) | When Kubernetes rejects a pod, did the container exceed its own limit or did the team exhaust its namespace quota? |

## What changed in my approach

I now test a deployment in three ways. I send a normal request, increase the load, then remove a dependency. Each test answers a different question about the same system — whether it works, when it slows down and how clearly it fails.

---

[Semester overview](../) &nbsp; · &nbsp; [Continue to Parallel & GPU Computing →](../Parallel-Computing-GPU/)
