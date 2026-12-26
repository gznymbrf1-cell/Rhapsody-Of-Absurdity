Rhapsody Of Absurdity

A zero-dependency, multi-threaded native C++ streaming compression and 64-bit binary container engine—capable of unpacking 4.05 million files in 12.6 seconds, streaming 5 GiB containers at 171 MiB/s, and preserving 10,000,000-character filenames bit-for-bit.

Why Rhapsody Exists

Modern filesystems and legacy archive formats impose arbitrary boundaries between metadata (filenames, directory trees) and payloads (file bytes):
• The Small-File Wall: Extracting millions of tiny files on Windows NTFS causes standard .ZIP tools to stall for 4–5 hours and crash with MAX_PATH (260-character) errors.
• The 16-Bit Filename Ceiling: Traditional formats like .ZIP store filename lengths in a uint16_t field, hitting an unbreakable ceiling at 65,535 bytes (and 250 characters in Windows Explorer).
Rhapsody Of Absurdity eliminates those boundaries. Its core C++ codec treats directory structures, filenames, and file payloads uniformly as a continuous stream of raw information—processing data across parallel worker threads in 64 KiB chunks and emitting strictly bounded internal segments (≤ 482 bytes each) with full 64-bit (uint64_t) addressing while preserving 100% bit-for-bit container compatibility.

Verified Evolution Benchmarks (17/17 Stages Passed)

All experiments were executed on a 4-core / 8-thread Windows/MinGW64 machine (Intel i7-7700HQ) with full end-to-end SHA-256 verification.

1. Resurrection II — 4.05 Million Tiny Files (Original vs. Evolution)

• Source Tree: 4,059,089 files across 929 nested directories (1,327,988,113 payload bytes / 1.511 GB logical stream).
• Container Output: 585.27 MB (585,266,625 bytes — 61.27% logical storage reduction, bit-identical between Original and Evolution builds).
• Multicore Codec Speedup:
	• Packing (7 workers): 4m 48.57s (down from ~16m in serial baseline).
	• Unpacking (8 workers): 12.62 seconds (down from 2m 54s—a 13.8x speedup on 4.05M files).
• Integrity: 0 byte mismatches, 0 timestamp (mtime) mismatches, 0 file-mode mismatches, and 0 MAX_PATH errors (verified on physical Windows paths up to 1,299 characters).

2. Multicore Throughput & 5 GiB (2³²) Boundary Crossing

• 64 MiB Multicore Scaling: Reached 177.95 MiB/s unpacking throughput (8 workers) and 10.86 MiB/s packing throughput (7 workers) while producing bit-identical containers across all 1–8 worker configurations.
• 5.00 GiB (5,368,709,120-byte) Tribunal: Packed 5.00 GiB into 1.33 GiB (73.43% reduction) in 376.16s (13.61 MiB/s) and unpacked all 5.00 GiB in 29.90 seconds (171.22 MiB/s), crossing the 32-bit 4 GiB logical wall cleanly.

3. The 10,000,000-Character Virtual Filename Experiment

• Architecture Split: Separates the Filesystem Representation Law (up to 65,535 UTF-8 bytes for structured OS trees) from the Core C++ Codec (completely agnostic to filename length).
• Stress Test: Fed a synthetic record containing a 10,000,000-character filename (~1,800 pages of text inside the filename itself).
• Result: Packed in 13.02s, unpacked in 4.80s, compressed from 10,000,126 logical bytes to 8,210,584 container bytes (17.90% reduction on randomized ASCII), and verified bit-for-bit (SHA-256) with 0 bytes lost.

4. Bit Flip Sniper & Malformed Input Integrity (90/90 Caught)

• Single-Bit Corruption Test: Applied 90 independent single-bit flips across functional headers and randomized payload offsets of valid containers.
• Result: 90/90 detected and rejected (50 refused immediately during codec processing, 40 caught by integrity verification), resulting in 0 silent corruptions and 0 damaged files written to disk.
• Malformed Container Subtests: 10/10 truncated, corrupted, or misframed containers rejected cleanly.

5. The Tribunal of Chaos — Entropy & Reversibility (1 MiB Populations)


Population	Original Size	Container Bytes	Storage Change	Exact Byte Return
ORDER (Single repeated value)
	1,048,576 B	1,404 B	-99.87%	PASS
PATTERN (Recurring 256-byte sequence)
	1,048,576 B	15,356 B	-98.54%	PASS
HIDDEN ORDER (Random block × 16)
	1,048,576 B	1,093,660 B	+4.30%	PASS
MATHEMATICAL CHAOS (21-byte seed PRNG)
	1,048,576 B	1,093,658 B	+4.30%	PASS
UNKNOWN CHAOS (OS cryptographic RNG)
	1,048,576 B	1,093,660 B	+4.30%	PASS

5. The Tribunal of Chaos — Entropy & Reversibility (1 MiB Populations)In Google Tabellen exportieren

Licensing & Acquisition

Rhapsody Of Absurdity is proprietary software available for 100% exclusive Intellectual Property (IP) acquisition or commercial OEM licensing. Independent black-box verification runs on buyer-provided datasets are available upon request.
• Live Overview: https://gznymbrf1-cell.github.io/Rhapsody-Of-Absurdity/
• Contact: gznymbrf1@gmail.com
