# Rhapsody of Absurdity

**Proprietary Lossless Archiving Technology — Technical Overview & Benchmarks**  
*December 2026 | Evaluation-Stage C++ Engine*

---

## Executive Summary
**Rhapsody of Absurdity** is a privately developed native C++ archiving system built to pack and restore large directory trees with zero data loss.

In testing on a 5.14-million-file software project, Rhapsody restored the full directory tree in **51m 07s**, matching **TAR + Zstandard** (51m 04s) while outperforming **ZIP**, **solid .7z**, and **TAR + LZ4**. It reduces storage footprint while prioritizing rapid file-tree reconstruction.

> **Note:** Benchmarks reflect a single controlled Windows workload and do not claim universal superiority across all file types or hardware.

---

## Core Architecture & Origin
* **Independent Design:** Built from the ground up as a reversible archival representation—not a fork or wrapper around ZIP, 7-Zip, LZ4, or Zstandard.
* **Small-File Focus:** Engineered to eliminate the filesystem bottleneck of creating and restoring millions of tiny files.
* **Proprietary Core:** Source code, mathematical models, and container specifications remain private; confidential audits are available upon agreement.

---

## Benchmark Comparison (5.14M Files)
*Dataset: 5,140,303 files across 967 directories (1,331.43 MB total; 259-byte average file size).*  
*Hardware: Windows PC, Intel Core i7-7700HQ (4 cores / 8 threads).*

* **TAR + Zstd:** 405.79 MB archive | 26m 42s pack | 51m 04s extract | **PASS**
* **Rhapsody:** 595.78 MB archive | 26m 59s pack | 51m 07s extract | **PASS**
* **TAR + LZ4:** 750.60 MB archive | 26m 39s pack | 59m 42s extract | **PASS**
* **ZIP (64-bit):** 1,745.11 MB archive | 29m 02s pack | 1h 49m 22s extract | **PASS**
* **Native .7z:** 168.63 MB archive | 44m 07s pack | 2h 06m 11s extract | **PASS**

### Key Takeaways
* **Fastest Restoration Tier:** Rhapsody and TAR + Zstd tied at ~1,676 files/sec end-to-end extraction, finishing over twice as fast as ZIP and 7-Zip.
* **Balanced Compression:** Rhapsody cut original payload size by **55.25%**, landing between TAR + LZ4 and TAR + Zstd while avoiding ZIP's 31% metadata bloat.
* **Workload Trade-offs:** In a separate test of 250,000 synthetic files on an i3 machine, solid `.7z` packed faster and smaller, confirming Rhapsody excels specifically on multi-million-file trees.

---

## Integrity & Stress Testing
* **Full Verification:** All five benchmark runs passed independent directory enumeration, timestamp/mode checks, 10,000-file SHA-256 sampling, and byte-for-byte logical readback (1.56 GB captured state).
* **64-Bit Stream Test:** Processed a 5 GiB logical stream (73.43% size reduction) at **171.22 MiB/s** decoding speed with exact byte recovery.
* **Fault Detection:** Rejected 100% of malformed containers (10/10) and single-bit archive corruptions (90/90) without outputting damaged files.
* **Extended Paths:** Verified Windows path reconstruction up to 1,299 characters and virtual byte-stream labels up to 10 million characters.

---

## Potential Applications & Scope
* **Target Use Cases:** High-volume backup systems, build/deployment pipelines, log archives, and node storage where recovery speed outweighs maximum compression.
* **Current Limitations:** Evaluation-stage software; lacks encryption, random-access extraction, incremental updates, and third-party security audits.

---

## Contact & Licensing
For commercial licensing, acquisition, or confidential technical verification:  
**Email:** gznymbrf1@gmail.com
