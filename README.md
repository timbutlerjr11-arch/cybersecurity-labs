# Cybersecurity Labs

Hands-on lab write-ups documenting my path into IT and security operations. Each lab records what I did, what I observed and how it applies to security work.

**Level:** beginner, foundations first. Every entry here is a lab I completed myself; nothing is listed until the write-up is in this repo.

## Lab Index

TryHackMe labs and local labs are tracked separately.

### TryHackMe Labs

| ID | Lab | Category | Platform | Date | Status |
| --- | --- | --- | --- | --- | --- |
| [LAB-001](labs/LAB-001-client-server-basics/README.md) | Client-Server Basics | Networking and Web Communication | TryHackMe | Dec 10, 2026 | Documented |
| [LAB-002](labs/LAB-002-virtualisation-basics/README.md) | Virtualisation Basics | Infrastructure and Virtualization | TryHackMe | Dec 10, 2026 | Documented |
| [LAB-003](labs/LAB-003-cloud-computing-fundamentals/README.md) | Cloud Computing Fundamentals | Cloud Infrastructure and Resource Management | TryHackMe | Dec 10, 2026 | Documented |
| [LAB-005](labs/LAB-005-os-intro/README.md) | OS Intro v2 | Operating Systems and Linux Fundamentals | TryHackMe | Dec 11, 2026 | Documented |

### Local Labs

Labs run on my own machine, outside a guided platform.

| ID | Lab | Category | Platform | Date | Status |
| --- | --- | --- | --- | --- | --- |
| [LAB-004](labs/LAB-004-encryption-and-digital-signatures/README.md) | Encryption and Digital Signatures | Cryptography | Local (macOS Terminal) | Dec 11, 2026 | Documented |

Home lab builds are documented separately in [homelab](https://github.com/timbutlerjr11-arch/homelab).

## In Progress

Labs started or finished but not yet written up. A lab moves to the index only when its write-up is in this repo.

| Lab | Platform | Status |
| --- | --- | --- |
| None right now | | |

## Skills Covered So Far

**Networking and web**
- Inspecting HTTP traffic with browser developer tools
- Reading request and response headers and status codes
- Breaking a URL into scheme, host and path

**Infrastructure**
- Reading a virtual machine inventory: status, CPU and memory allocation
- Hypervisor, host and guest fundamentals

**Cloud**
- Navigating a cloud console and configuring instances
- Comparing instance types and calculating running costs

**Operating systems and Linux**
- Reading system specifications from System Monitor
- Terminal navigation with `cd`, `ls` and `cat`
- Troubleshooting from shell error messages

**Cryptography**
- Signing files with RSA and SHA-256 and verifying signatures
- Detecting tampering through failed verification
- Encrypting and decrypting with RSA-OAEP

## Documentation Workflow

Every lab gets documented. The rule: a lab does not count as done until its write-up is in this repo.

1. Start the lab and add it to **In Progress** above.
2. Take notes and screenshots while working, not after.
3. Copy [LAB-TEMPLATE.md](LAB-TEMPLATE.md) to `labs/LAB-0NN-short-name/README.md`. IDs run in order of completion.
4. Fill in the required sections. Record only what was actually done and observed.
5. Add sanitized screenshots to the lab's `evidence/` folder: no credentials, keys or personal data.
6. Add a row to the **Lab Index**, update **Skills Covered So Far** and remove the lab from **In Progress**.

## Write-Up Structure

| Section | Required |
| --- | --- |
| Objective | Yes |
| Tools and Environment | Yes |
| Practical Activities | Optional |
| Technical Findings | Yes |
| Key Concepts | Yes |
| Cybersecurity Applications | Optional |
| Skills Demonstrated | Yes |
| Reflection | Yes |
| Evidence | Optional |

## Repository Layout

```
labs/
  LAB-0NN-short-name/
    README.md      the write-up
    evidence/      screenshots
LAB-TEMPLATE.md    starting point for every new lab
```

## About

TJ Butler · IT and cybersecurity, entry level · Bear, Delaware

[GitHub profile](https://github.com/timbutlerjr11-arch) · [Certifications](https://github.com/timbutlerjr11-arch/certifications) · [Credly](https://www.credly.com/users/tj-butler.5c8a4bb7) · [LinkedIn](https://www.linkedin.com/in/timothybutlerjr1)
