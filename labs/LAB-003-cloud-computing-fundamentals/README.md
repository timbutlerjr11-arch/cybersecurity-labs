# LAB-003 | Cloud Computing Fundamentals

| | |
| --- | --- |
| **Category** | Cloud Infrastructure and Resource Management |
| **Platform** | TryHackMe |
| **Difficulty** | Beginner |
| **Date** | December 10, 2026 |

## Objective

Develop foundational knowledge of cloud computing, virtual instance provisioning, cloud resource management and operational costs.

## Tools and Environment

- TryHackMe Cloud Console
- Simulated AWS EC2 environment
- Virtual machine provisioning interface
- Cloud billing dashboard
- US-East-1 (Northern Virginia) region

## Practical Activities

- Examined a simulated cloud computing environment.
- Reviewed existing virtual machine instances.
- Compared available instance types and pricing.
- Navigated the virtual machine creation interface.
- Reviewed instance lifecycle controls.
- Analyzed the relationship between running instances and cloud billing.

## Technical Findings

### Instance Pricing

| Instance Type | Monthly Cost |
| --- | --- |
| t3.micro | 10 credits |
| t3.small | 18 credits |
| m5.large | 70 credits |
| Stopped instance | 0 credits |

### Provisioning Exercise

The exercise required configuring two additional cloud instances:

| Instance Name | Type | Target Status |
| --- | --- | --- |
| study-machine-1 | m5.large | Running |
| study-machine-2 | m5.large | Running |

### Cost Analysis

| Resource | Monthly Cost |
| --- | --- |
| Three existing t3.micro instances | 30 credits |
| Two additional m5.large instances | 140 credits |
| **Expected total** | **170 credits** |

The exercise demonstrated how additional cloud resources increase operational costs and how stopping unused instances can reduce expenses within the simulated environment.

## Key Concepts

- Cloud computing
- Infrastructure as a Service (IaaS)
- Virtual machine instances
- AWS EC2 fundamentals
- Cloud regions
- Resource provisioning
- Instance lifecycle management
- Consumption-based billing
- Cloud cost optimization

## Cybersecurity Applications

Cloud infrastructure knowledge supports cloud security monitoring, asset inventory management, unauthorized resource detection and infrastructure security assessments.

Unexpected cloud resource creation can also be an indicator of account compromise or unauthorized activity.

## Skills Demonstrated

- Cloud console navigation
- Instance configuration
- Cloud resource inventory analysis
- Instance type comparison
- Cloud cost calculation

## Reflection

This lab introduced me to how organizations provision and manage computing resources through cloud platforms. It also demonstrated the importance of monitoring infrastructure usage, maintaining visibility over deployed resources and controlling operational costs.

## Evidence

Screenshots of the simulated cloud console, instance creation interface and pricing reference. Upload pending.

---

[Back to lab index](../../README.md)
