# LAB-002 | Virtualisation Basics

| | |
| --- | --- |
| **Category** | Infrastructure and Virtualization |
| **Platform** | TryHackMe |
| **Difficulty** | Beginner |
| **Date** | December 10, 2026 |

## Objective

Understand how virtualization enables multiple independent computing environments to operate on shared physical infrastructure.

## Tools and Environment

- TryHackMe Virtualization Manager
- Simulated enterprise infrastructure
- Virtual machine management dashboard

## Practical Activities

- Examined an environment containing multiple virtual machines.
- Identified running and stopped virtual machines.
- Reviewed CPU and memory allocations.
- Compared resource requirements across different servers.
- Examined virtual machine management controls.
- Investigated the relationship between virtual machines and their underlying physical infrastructure.

## Technical Findings

| Virtual Machine | CPU | Memory | Observed Status |
| --- | --- | --- | --- |
| WebServer-PROD | 4 cores | 8 GB | Running |
| AppServer-STAGE | 2 cores | 4 GB | Stopped |
| DB-Cluster-01 | 8 cores | 32 GB | Running |
| Backup-SERVER | 2 cores | 16 GB | Running |
| Mail-SERVER | 2 cores | 8 GB | Running |

DB-Cluster-01 had the largest memory allocation among the machines visible in the dashboard.

## Key Concepts

- Virtual machines
- Hypervisors
- Physical hosts
- Guest operating systems
- Resource allocation
- CPU and memory management
- Virtual machine isolation
- Virtual machine lifecycle management

## Cybersecurity Applications

Virtualization is widely used in enterprise infrastructure, malware analysis environments, cybersecurity laboratories and cloud computing.

Understanding virtualization helps security professionals recognize infrastructure dependencies, evaluate isolation boundaries and investigate resource availability issues.

## Skills Demonstrated

- Virtual infrastructure analysis
- Resource allocation interpretation
- Virtual machine status monitoring
- Infrastructure inventory review
- Hypervisor fundamentals

## Reflection

This lab introduced me to the management of multiple virtual systems within a shared physical environment. It helped me understand how organizations can operate separate servers without requiring dedicated physical hardware for every system.

## Evidence

Screenshots of the virtualization management dashboard, virtual machine inventory and resource allocations. Upload pending.

---

[Back to lab index](../../README.md)
