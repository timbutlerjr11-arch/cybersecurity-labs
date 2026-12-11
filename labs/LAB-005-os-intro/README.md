# LAB-005 | OS Intro v2

| | |
| --- | --- |
| **Category** | Operating Systems and Linux Fundamentals |
| **Platform** | TryHackMe |
| **Difficulty** | Beginner |
| **Date** | December 11, 2026 |
| **Status** | The last screenshot shows **88% room progress**. **100% room completion was not verified.** |

## Objective

Use an Ubuntu machine to practice inspecting system information, identifying the filesystem type, and navigating to a text file from the terminal.

This write-up covers the hands-on system-information and terminal work.

## Tools and Environment

- TryHackMe in-browser Ubuntu machine
- MATE desktop and System Monitor
- Terminal (bash)

## Practical Activities

### Find the user directories

I opened Terminal from the Ubuntu desktop panel and ran:

```bash
cd /home
ls
```

The terminal listed `alex`, `guest` and `ubuntu`: 3 directories under `/home`.

### Navigate to Alex's Documents folder

From `/home`, I entered Alex's directory and listed its contents:

```bash
cd alex
ls
```

The listing showed a folder named `Documents`. The prompt read `ubuntu@tryhackme:/home/alex`.

### Read the note

```bash
cd Documents
ls
cat note.txt
```

### Errors I hit

| What I typed | Result | Cause |
| --- | --- | --- |
| `1s` | `command not found` | Digit one instead of a lowercase L. The valid command is `ls`. |
| `cd documents` | `bash: cd: documents: No such file or directory` | Lowercase `d`. Linux paths are case-sensitive, so `documents` and `Documents` are different names. |

The failed `cd` left the shell in `/home/alex`. Using the capital `D` shown by `ls` fixed it.

## Technical Findings

System details from the System Monitor window:

| Item | Observed value |
| --- | --- |
| Hostname | `tryhackme` |
| Operating system | Ubuntu 24.04.1 LTS (Noble Numbat), 64-bit |
| Kernel | Linux `6.8.0-1016-aws` (`x86_64`) |
| Desktop environment | MATE 1.26.2 |
| Memory | 1.9 GiB |
| Processor | AMD EPYC 7571 × 2 |
| Graphics | llvmpipe (LLVM 17.0.6, 256 bits) |
| Available disk space | 9.1 GB at the time of capture |

Room answers:

| Question | Result | Status |
| --- | --- | --- |
| Filesystem type | `ext4` | Marked correct by TryHackMe |
| User directories under `/home` | 3 | Found in the terminal; the answer field was still blank in the last screenshot |
| Contents of `note.txt` | Flag (redacted here) | Submitted and marked correct by TryHackMe |

`ext4` is a journaling filesystem commonly used on Linux. Ubuntu is the operating system; `ext4` is how the disk organizes files and directories.

## Key Concepts

- Operating system versus filesystem
- System information: OS release, kernel, memory, processor, disk
- Home directories under `/home`
- Relative and absolute paths
- Case sensitivity in Linux paths

## Skills Demonstrated

- Reading system specifications from System Monitor
- Terminal navigation with `cd` and `ls`
- Reading a file with `cat`
- Troubleshooting from shell error messages

## Reflection

- Use `ls` to check exact names before navigating.
- Read error messages closely. `command not found` pointed to a mistyped command; `No such file or directory` pointed to the wrong capitalization in a path.
- Use relative paths such as `Documents` when starting from a known directory. Use an absolute path such as `/home/alex/Documents/note.txt` when the current directory may vary.
- Read the shell prompt to confirm where you are.

Not tested in this session: typing `cd Doc` and pressing Tab should complete `Documents`, and `cat /home/alex/Documents/note.txt` should read the file from any directory.

## Evidence

Screenshots of System Monitor, the terminal session and the room answers. Upload pending.

---

[Back to lab index](../../README.md)
