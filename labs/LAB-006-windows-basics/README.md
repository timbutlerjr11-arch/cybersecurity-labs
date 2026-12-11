# LAB-006 | Windows Basics

| | |
| --- | --- |
| **Category** | Windows Fundamentals and Endpoint Security |
| **Platform** | TryHackMe |
| **Difficulty** | Beginner |
| **Date** | December 11, 2026 |
| **Status** | Practical investigation performed. Final affected filename and room completion are **pending verification**. |

## Objective

Develop practical familiarity with Windows administration, system configuration, active user identification, scheduled tasks, and endpoint threat detection using Microsoft Defender.

## Tools and Environment

- TryHackMe Windows virtual machine
- Windows Settings
- Windows Task Manager
- Windows Task Scheduler
- Windows File Explorer
- Windows Security
- Microsoft Defender Antivirus

## Practical Activities

### Exercise 1: System configuration

Navigated to the Time & Language section of Windows Settings to investigate the workstation's regional configuration.

**Finding:** The workstation was configured for the United States.

**Security relevance:** Regional settings provide environmental context during endpoint investigations and system auditing.

### Exercise 2: Active user identification

Opened Windows Task Manager to identify the account currently logged into the workstation.

1. Opened Windows Search.
2. Entered `taskmgr`.
3. Navigated to the Users tab.
4. Identified the active user account.

**Finding:** `Administrator`

**Security relevance:** Identifying active user sessions helps security analysts investigate unauthorized access, privileged accounts and suspicious user activity.

### Exercise 3: Scheduled task investigation

Explored Windows Task Scheduler and examined tasks within the Task Scheduler Library.

| Task | Status | Trigger |
| --- | --- | --- |
| BADR | Ready | At system startup |
| BadrClient | Ready | At system startup |

**Security relevance:** Scheduled tasks are legitimate Windows administrative mechanisms but can also be abused by attackers to establish persistence. Startup-triggered tasks warrant investigation when their purpose is unknown.

The observed tasks were not independently confirmed to be malicious.

### Exercise 4: Microsoft Defender custom scan

Used Windows Security to perform a targeted antivirus scan.

1. Opened Windows Security.
2. Navigated to Virus & threat protection.
3. Selected Scan options.
4. Selected Custom scan.
5. Selected a directory for inspection.
6. Reviewed the scan results.

| Metric | Result |
| --- | --- |
| Scan type | Custom |
| Scan duration | 40 seconds |
| Files scanned | 3 |
| New threats detected | 0 |

### Exercise 5: Threat history and quarantine investigation

After the custom scan returned no new threats, investigated Microsoft Defender's Threat history to determine whether the test file had previously been detected.

| Detection | Severity | Status |
| --- | --- | --- |
| `Tool:Win32/EICAR_Test_File` | Severe | Quarantined |
| `Virus:DOS/EICAR_Test_File` | Severe | Quarantined |

Located the most recent `Virus:DOS/EICAR_Test_File` detection, dated December 11, 2026.

The final investigation step was to expand the detection, select See details, and inspect the Affected items section to identify the associated filename.

**Affected filename:** Pending verification.

The EICAR test file is a harmless standardized file used to evaluate antivirus detection capabilities without introducing actual malware.

## Troubleshooting

During the investigation, I initially opened Task Scheduler instead of Task Manager. I resolved this by launching Task Manager directly using `taskmgr`.

The custom antivirus scan returned zero threats. Rather than assuming the test file was absent, I investigated the existing threat history and discovered previously quarantined EICAR detections.

This reinforced the importance of examining historical security events alongside current scan results.

## Technical Findings

| Area | Finding |
| --- | --- |
| Regional configuration | United States |
| Active user | `Administrator` |
| Startup scheduled tasks | BADR and BadrClient, both Ready; not confirmed malicious |
| Custom scan | 3 files scanned in 40 seconds, 0 new threats |
| Threat history | Two EICAR test-file detections, Severe, Quarantined |
| Affected filename | Pending verification |

## Key Concepts

Security+ alignment:

| Security concept | Practical application |
| --- | --- |
| Endpoint security | Microsoft Defender |
| Identity and access management | Active user identification |
| Least privilege | Awareness of administrator accounts |
| Malware detection | EICAR test file |
| Threat containment | Antivirus quarantine |
| Persistence mechanisms | Startup scheduled tasks |
| Security monitoring | Threat history investigation |
| Incident investigation | Reviewing detection details |

## Skills Demonstrated

- Windows system navigation
- Active user enumeration
- Scheduled task inspection
- Endpoint antivirus scanning
- Threat history analysis
- Quarantine investigation
- Security troubleshooting
- Technical documentation

## Reflection

- A clean antivirus scan does not necessarily mean a workstation has no previous detections.
- Quarantine isolates detected files to prevent execution.
- Scheduled tasks can provide valuable evidence during persistence investigations.
- Administrator accounts require particular attention because of their elevated privileges.
- Security analysts must investigate historical evidence rather than relying exclusively on current system status.

This lab provided hands-on experience with Windows administration and defensive cybersecurity operations. By examining system settings, identifying active users, reviewing scheduled tasks, performing antivirus scans, and investigating quarantined threats, I developed foundational skills applicable to endpoint security and SOC analyst responsibilities.

---

[Back to lab index](../../README.md)
