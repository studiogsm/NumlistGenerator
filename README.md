# NumlistGenerator

**A fast, multi-threaded numeric wordlist generator for PIN and passcode auditing.**

![Platform](https://img.shields.io/badge/platform-Windows-blue)
![License](https://img.shields.io/badge/license-MIT-green)

---

## Overview

NumlistGenerator is a standalone Windows desktop application that generates complete numeric wordlists for any PIN or passcode length from 4 to 12 digits. Designed for security researchers and forensic professionals, it writes output directly to disk at maximum throughput using parallel CPU processing — no temporary files, no merge steps.

---

## Features

### 🔢 PIN Length (4–12 digits)
Select the exact length of the numeric sequences to generate. The tool produces every possible combination for the chosen length — from `0000` to `9999` for a 4-digit PIN, all the way up to 12-digit passcodes.

| Length | Combinations | Approx. Output Size |
|--------|-------------|---------------------|
| 4      | 10,000              | ~50 KB   |
| 6      | 1,000,000           | ~7 MB    |
| 8      | 100,000,000         | ~900 MB  |
| 10     | 10,000,000,000      | ~110 GB  |
| 12     | 1,000,000,000,000   | ~13 TB   |

### ✂️ Split
Divide the output into multiple files of a defined maximum size. Each part is saved as a numbered file (`output_pt1.txt`, `output_pt2.txt`, …). Ideal for working with file size limits or distributing the workload across multiple jobs.

### 🔃 Order
Control the sequence in which combinations are written to the output file. Sequential order generates entries from the lowest to the highest value, giving predictable, reproducible output that is easy to verify or resume.

### ⚡ Performance (CPU Cores)
Set the number of CPU cores dedicated to generation. Each worker thread writes directly to its assigned byte range in the final output file — all in parallel, with no merge step required. This fully utilizes multi-core processors and high-speed storage like NVMe RAID arrays.

---

## Download

👉 [Download latest release](../../releases/latest)

No installation required — download `NumlistGenerator.exe` and run.

---

## Requirements

| | Minimum |
|---|---|
| OS | Windows 10 / 11 (64-bit) |
| RAM | 4 GB |
| Storage | Sufficient free space for the output file |
| CPU | Multi-core processor recommended |

---

## Usage

1. Launch `NumlistGenerator.exe`
2. Select the **PIN length** (4–12 digits)
3. Choose an **output folder** and file name
4. *(Optional)* Enable **Split** and set the maximum part size
5. *(Optional)* Set the **Order** of generated combinations
6. *(Optional)* Adjust **CPU cores** under Performance settings
7. Click **Generate** — progress is shown in real time

---

## Use Cases

- Numeric PIN recovery for encrypted archives, devices, or accounts
- Security auditing and penetration testing of PIN-protected systems
- Forensic brute-force dictionary preparation
- Research and benchmarking of PIN-based authentication strength

---

## Legal Notice

This tool is intended for **lawful use only**, including authorized security testing, personal device recovery, and academic research. The author assumes no responsibility for misuse. Always obtain proper authorization before testing any system you do not own.

---

## License

MIT License — free to use, modify, and distribute.
