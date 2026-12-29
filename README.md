RHAPSODY OF ABSURDITY
Proprietary lossless archiving technology
Technical overview, comparative results and potential applications
29 December 2026 | Evaluation-stage technology
======================================================================

EXECUTIVE SUMMARY

Rhapsody of Absurdity is a privately developed archiver designed to
preserve and restore directory trees without losing information.
It was developed as its own archival technology, not as a renamed
copy or upgraded edition of an existing archiver.

In a comparative experiment on a real software project containing
5,140,303 files, Rhapsody achieved near-identical physical extraction
and combined workflow times to the fastest measured configuration,
TAR + Zstandard, among five tested configurations: ZIP, native solid
.7z, TAR + LZ4, TAR + Zstandard and Rhapsody.

It restored the project in 51 minutes and 7 seconds, compared with
1 hour 49 minutes for ZIP, 2 hours 6 minutes for native .7z and
59 minutes 42 seconds for TAR + LZ4. TAR + Zstandard restored the
same tree in 51 minutes 4 seconds -- just 2.24 seconds earlier.
Rhapsody's archive was substantially smaller than ZIP and smaller
than TAR + LZ4, but larger than both native .7z and TAR + Zstandard.

The result identifies a practical potential strength: rapid restoration
of very large populations of small files, with useful storage savings.

These are results from a specific workload and machine, not a claim
that Rhapsody is universally faster or more compact. All five methods
passed the independent filesystem check and complete captured-information
readback described below. The comparative experiment is complete.


1. WHAT RHAPSODY IS
----------------------------------------------------------------------

Rhapsody of Absurdity originated as a privately developed
information-preservation technology. The archival
implementation is written in native C++. Experimental native
executables have been built and tested on Windows computers.

The system transforms information into a reversible archival
representation, allowing files and directories to be reconstructed
later. The archiving workflow captures supported filesystem information,
packs it, and restores it from the resulting container.

The mathematical construction, internal representation, format
specification and source code remain proprietary and are not disclosed
in this overview. The purpose of this document is to describe measurable
behavior, not to expose the mechanism.

Rhapsody is a functioning experimental technology, rather than a
finished, independently audited commercial application.

TECHNOLOGICAL IDENTITY AND DEVELOPMENT ORIGIN

Rhapsody of Absurdity was developed as a distinct, privately owned
information-processing and archival technology. It is not a modified
release, upgraded copy or rebranding of ZIP, 7-Zip, the .7z format,
LZ4, Zstandard or their TAR-based workflows. Those technologies are
benchmark competitors, not
the products from which Rhapsody was developed.

Rhapsody has its own proprietary components, archival representation
and information-restoration architecture. Its experimental development
has been preserved across successive source generations and tested
against its own earlier implementations. Like other software, its
implementation can incorporate established supporting libraries;
this does not make the complete system a modified copy of a competing
archiver, nor imply that every underlying operation is newly invented.

The development history and preserved source generations can support
confidential technical verification, subject to the owner's approval.
No external originality audit is claimed. The comparative benchmarks
establish measured performance on the tested workload, not proof of
source-code originality or the novelty of every underlying algorithm.
The proprietary mechanism is deliberately not disclosed here.


2. WHAT PROBLEM IT ADDRESSES
----------------------------------------------------------------------

Many filesystems contain large numbers of very small files. Their
contents may occupy relatively little storage, but creating, opening,
enumerating, recording and restoring each file individually can take
considerable time.

For these workloads, the size of an archive alone does not determine
its practical usefulness. A compact archive is valuable, but so is
the time required to reconstruct a complete working directory tree.

Rhapsody's main demonstrated advantage is in this complete workflow:
on the five-million-file workload, it combined substantial compression
with comparatively fast physical extraction.

The intended use is not to sacrifice correctness for speed. Lossless
recovery is an acceptance requirement for every competitor, not an
exclusive feature of Rhapsody.


3. MAIN COMPARATIVE EXPERIMENT
----------------------------------------------------------------------

Test dataset:
  Files:                           5,140,303
  Directories (including root):          967
  Original file-content bytes:  1,331,430,636
  Original file-content size:      1,331.43 MB
  Average file size:                 259.02 bytes

The frozen dataset was an actual software project, not a synthetic
collection created solely to favor a particular archiver. It contained
a very large population of tiny files, along with larger project files.

Test environment:
  Windows PC (OMEN), Intel Core i7-7700HQ, 4 cores, 8 logical processors.
  Same C: drive for the archive and restoration experiments.
  Project processes stopped; Defender and real-time protection
  enabled as reported. Extraction runs followed separate restarts and
  short idle periods. Exact drive model was not recorded in this test.

Configurations:
  ZIP:          7-Zip 26.06, standard ZIP format (Zip64).
  Native .7z:   7-Zip 26.06, solid mode, LZMA2 with BCJ where selected.
  TAR + LZ4:    Windows BSD TAR 3.8.9, PAX, LZ4 1.10.0 level 1,
                with direct streaming for packing and extraction.
  TAR + Zstd:   Windows BSD TAR 3.8.9, PAX, Zstandard CLI 1.5.7
                level 3, -T0 (automatic multithreading) for packing;
                direct streaming for packing and extraction.
  Rhapsody:     Native experimental archiver and filesystem restoration.

All times below measure the complete corresponding packing or extraction
operation, including relevant filesystem processing. Archive integrity
tests and subsequent verification are not included in the timed operations.


               MAIN RESULTS (decimal MB; times rounded)
----------------------------------------------------------------------
Method         Archive       Packing      Extraction    Combined     Verified
------------------------------------------------------------------------------
ZIP           1,745.11 MB    29m 02s      1h 49m 22s    2h 18m 24s   PASS
Native .7z      168.63 MB    44m 07s      2h 06m 11s    2h 50m 18s   PASS
TAR + LZ4       750.60 MB    26m 39s         59m 42s    1h 26m 21s   PASS
TAR + Zstd      405.79 MB    26m 42s         51m 04s    1h 17m 46s   PASS
Rhapsody        595.78 MB    26m 59s         51m 07s    1h 18m 06s   PASS
------------------------------------------------------------------------------

Verified = independent filesystem enumeration and SHA-256 sample,
plus complete byte-for-byte captured-information comparison.

Exact archive sizes:
  ZIP:          1,745,114,188 bytes
  Native .7z:     168,633,110 bytes
  TAR + LZ4:      750,595,514 bytes
  TAR + Zstd:     405,787,568 bytes
  Rhapsody:       595,776,871 bytes

Exact elapsed seconds (packing / extraction / combined):
  ZIP:          1742.432674 / 6561.816535 / 8304.249209
  Native .7z:   2646.867613 / 7571.345389 / 10218.213002
  TAR + LZ4:    1598.945232 / 3581.598055 / 5180.543287
  TAR + Zstd:   1601.663668 / 3064.362325 / 4666.025993
  Rhapsody:     1619.340248 / 3066.604706 / 4685.944954

Storage reduction relative to original file-content bytes:
  ZIP:          -31.070605% (expansion)
  Native .7z:    87.334443%
  TAR + LZ4:     43.624888%
  TAR + Zstd:    69.522440%
  Rhapsody:      55.252880%

End-to-end physical extraction throughput (original payload basis):
  ZIP:           0.194 MiB/s;    783 files/s
  Native .7z:    0.168 MiB/s;    679 files/s
  TAR + LZ4:     0.355 MiB/s;  1,435 files/s
  TAR + Zstd:    0.414 MiB/s;  1,677 files/s
  Rhapsody:      0.414 MiB/s;  1,676 files/s

These rates include recreating millions of filesystem entries and
are not isolated decoder speeds. MB = 1,000,000 bytes;
MiB = 1,048,576 bytes.


4. WHERE RHAPSODY IS BETTER -- AND WHERE IT IS NOT
----------------------------------------------------------------------

A. Compared with standard ZIP

  Rhapsody archive size:   65.86% smaller than the ZIP archive.
  Physical extraction:     2.14x the restoration throughput
                            (53.27% less elapsed time).
  Time saved extracting:   58 minutes 15 seconds.
  Combined time:           43.57% less elapsed time.

ZIP's archive was 31.07% larger than the original file-content size.
This is possible when a dataset contains millions of tiny files:
ZIP records metadata and structural information for each file.
The accumulated per-file overhead can outweigh compression savings.

Rhapsody reduced the original file-content size by 55.25% and restored
the complete tested tree in substantially less time. Both methods
passed the stated information and metadata verification.

B. Compared with native solid .7z

  Rhapsody physical extraction: 2.47x restoration throughput
                                 (59.50% less elapsed time).
  Time saved extracting:        1 hour 15 minutes 5 seconds.
  Combined time:                54.14% less elapsed time.
  Rhapsody packing:              38.82% less elapsed time.

Native .7z won on storage: its archive was 168.63 MB, compared with
595.78 MB for Rhapsody. The Rhapsody archive was 3.53 times the size
of the native .7z archive. Solid compression can exploit repeated
information across many files and is especially effective for some
workloads.

This is a real trade-off, not a universal win: choose maximum storage
reduction when that is the priority, or consider Rhapsody where
restoration time matters more. Both passed full verification.

C. Compared with TAR + LZ4

  Rhapsody archive:              20.63% smaller.
  Rhapsody physical extraction:   1.17x restoration throughput
                                  (14.38% less elapsed time).
  Time saved extracting:          8 minutes 35 seconds.
  Combined time:                  9.55% less elapsed time.

TAR + LZ4 was the fastest measured packer, but only by 20.4 seconds
(about 1.3%). With a single run and imperfectly matched packing cache
conditions, this difference is too small to establish a reliable
packing-speed advantage.

LZ4 is designed for very fast stream compression and decompression.
However, the compressor is only one part of restoring a directory
tree: TAR must reconstruct every physical file on disk. The experiment
compares complete archival workflows, not isolated compression
algorithms. It does not show that the Rhapsody codec is inherently
faster than the LZ4 codec.

Rhapsody finished the complete measured restoration 515.0 seconds
earlier and with an archive 154,818,643 bytes smaller. Combined packing
and extraction saved 494.6 seconds (8 minutes 15 seconds). Both
workflows passed the independent and complete readback verification.

D. Compared with TAR + Zstandard

  Rhapsody packing:              17.676580 seconds longer.
  Rhapsody physical extraction:   2.242381 seconds longer.
  Rhapsody combined time:        19.918961 seconds longer.
  Extraction time difference:    0.073% (relative to TAR + Zstd).
  Combined time difference:       0.427% (relative to TAR + Zstd).
  Zstandard archive:             31.89% smaller than Rhapsody.

TAR + Zstandard had the shortest measured physical restoration and
combined workflow times, with Rhapsody a close second. These small
timing differences do not establish a reliable speed ranking from
single runs. Zstandard's measured archive-size advantage is substantial:
405,787,568 versus 595,776,871 bytes, a difference of 189,989,303 bytes.

Both workflows passed all stated restoration checks. This is a
complete archive-workflow comparison, not a pure codec benchmark.
Rhapsody's demonstrated competitiveness on this workload remains
meaningful, but it does not outperform TAR + Zstandard on the three
measured headline metrics in this run.

Zstandard configuration and instrumentation:
  Windows build: 26200. Defender and real-time protection enabled.
  Separate restarts before packing and extraction.
  TAR + Zstandard streamed without an intermediate TAR file.
  Decompressed TAR stream: 11,849,256,960 bytes (includes TAR records).
  Stream integrity test: PASS, 5.277052 seconds (not timed packing).

  Sampled peak combined working set of the TAR and Zstandard processes:
    Packing:     93.359 MiB;  6,397 successful samples, zero failures.
    Extraction:  15.133 MiB; 12,238 successful samples, zero failures.

  Sampling was approximately every 250 milliseconds. These values
  are observed peaks of the two processes' summed working sets,
  not exact instantaneous peaks or system-wide memory consumption.
  Equivalent memory measurements are not available for Rhapsody
  and the other configurations, so no memory ranking is claimed.

Measured rankings:
  Smallest archive: native solid .7z.
  Shortest packing: TAR + LZ4 (TAR + Zstd just 2.718436 seconds later).
  Shortest extraction and combined time: TAR + Zstd.
  Rhapsody ranks second in extraction and combined time, third in
  archive size, and third in packing time. All five methods passed.


5. INFORMATION PRESERVATION AND VERIFICATION
----------------------------------------------------------------------

An archiver is useful only if it can return the information it received.

For all five methods, the restored directory trees were
independently enumerated using a separate verification program. Results:

  Files:                             5,140,303
  Directories:                             967
  Total file-content bytes:      1,331,430,636
  Missing or unexpected files:               0
  Missing or unexpected directories:         0
  File-size mismatches:                      0
  Enumeration completed:                  PASS
  Sampled SHA-256 mismatches:        0 / 10,000
  File modification-time mismatches:         0
  Directory modification-time mismatches:    0
  File and directory mode mismatches:        0

A reproducibly selected 10,000-file sample was hashed and checked
against each restored tree. The first four configurations reused their
historical sample; Zstandard used a deterministic reservoir sample
with the same seed, not necessarily the same file names. A complete
logical readback using the capture implementation was also compared,
byte for byte, with the frozen original reference: 1,563,901,467
logical bytes, including captured filesystem information, matched
for all five methods.

This combination provides stronger evidence than an archive's own
integrity check or a sample alone. The readback uses the same capture
implementation, however, and the independent hash check is a sample,
not a separate hash of every physical file. No independent external
audit has been conducted.

The result establishes preservation of the captured file contents,
names, directory structure, modification times and supported file modes
in this workload. It does not establish preservation of every NTFS
feature, such as arbitrary access-control lists, alternate data streams,
hard-link identity or all possible special filesystem objects.

Final TAR + LZ4 verification (28 December 2026):
  Compressed-stream integrity test: PASS
  Physical extraction process:      PASS (both exit codes zero)
  Independent filesystem check:     PASS
  Same 10,000-file SHA-256 sample:    0 mismatches
  Complete logical readback:        PASS
  Original and returned reference: 1,563,901,467 bytes each
  Byte-for-byte comparison:         PASS
  Independent verification time:    382.100956 seconds
  Complete readback time:           1370.124198 seconds
  Total verification time:          1758.051889 seconds (29m 18s)

Final TAR + Zstandard verification (29 December 2026):
  Compressed-stream integrity test: PASS
  Physical extraction process:      PASS (both exit codes zero)
  Independent filesystem check:     PASS
  SHA-256 sample:                    0 mismatches / 10,000 files
  Complete logical readback:        PASS
  Original and returned reference: 1,563,901,467 bytes each
  Byte-for-byte comparison:         PASS
  Independent verification time:    411.507463 seconds
  Complete readback time:           1481.449301 seconds
  Total verification time:          1897.303304 seconds (31m 37s)

All five configurations met the specified acceptance criteria. The
Zstandard verification required correcting a verifier-side Windows
path representation error before any filesystem verification took
place; neither archival operation was repeated.

The independent verification and complete readback are distinct from
the measured extraction time. No verification time is included in
the packing/extraction comparison for any competitor.


6. ADDITIONAL EXPERIMENTAL EVIDENCE
----------------------------------------------------------------------

Earlier real-project recovery:
  4,059,089 files, 929 directories, 1,327,988,113 bytes of file
  contents; the archive was 585,266,625 bytes. The recovered filesystem
  passed complete captured-information comparisons, and application
  processing resumed from a restored project. This is not a claim that
  every device-specific application feature is portable between locations.
  An optimized follow-up restored the same frozen reference and verified
  a complete recapture in 6,245.253285 seconds (1h 44m 05s), including
  packing, decoding, physical restoration and verification, but excluding
  initial filesystem capture. Physical restoration itself took
  4,023.038927 seconds (1h 07m 03s); packing and decoding took
  288.567513 and 12.619180 seconds respectively. The archive was
  byte-identical to the earlier archive. The original full trial included
  initial capture, so the two total trial times are not equivalent.

A different workload and computer:
  On an i3 PC, a synthetic population of 250,000 files totaling
  125,604,088 bytes produced the following packing results:

  Method         Archive        Packing
  Native .7z      53.06 MB      27m 36s
  Rhapsody        91.80 MB      32m 08s

  Native .7z was better on both these measurements. Extraction results
  were not available. This is important evidence that the large-project
  results should not be generalized to all file populations.

Large-data processing and measured codec throughput:
  A 5 GiB (5,368,709,120-byte) logical-stream test exceeded the 32-bit
  size boundary and achieved exact byte-for-byte recovery.
  Archive size: 1,426,410,428 bytes; storage reduction: 73.431035%.
  Packing: 376.160799 seconds, 13.611 MiB/s.
  Decoding: 29.903653 seconds, 171.217 MiB/s.
  Full verified logical bytes: 5,368,709,120.
  Peak observed multicore decoding rate: 177.953 MiB/s on a 64 MiB
  synthetic workload. The best reported packing throughput among
  these stream trials was 13.611 MiB/s on the 5 GiB workload.
  These rates exclude the creation of physical directory trees. The
  5 GiB test establishes a logical input/output size beyond 4 GiB,
  not a physical archive file exceeding 4 GiB.

Extended paths:
  A separate Windows test created and restored a physical path of
  1,299 characters, including a 255-character filename. This does not
  remove the host filesystem's actual filename or path limits.

Virtual-name stress test:
  A simulated label of 10,000,000 ASCII characters was preserved
  byte for byte. The test processed 10,000,126 logical bytes and
  produced an 8,210,584-byte archive. Packing took 13.024347 seconds;
  decoding took 4.804632 seconds. Original and returned SHA-256
  fingerprints matched. This was a byte-stream experiment outside
  the current filesystem name acceptance rules, not a physically
  created Windows filename or proof of arbitrary-length filesystem
  support. A separate externally supplied random 10-million-character
  label also returned with the expected SHA-256 fingerprint, according
  to the recorded test report.

Deliberate corruption:
  In a test of 90 selected single-bit changes to a valid archive,
  50 were refused by the codec and 40 were refused by subsequent
  integrity checks. No corrupted restored tree was produced.
  In a separate malformed-container trial, all 10 of 10 deliberately
  malformed containers were rejected. These are observations of
  detection in the tested cases, not a guarantee against all corruption
  or a demonstration of data repair.

Incompressible data:
  Random-data tests expanded the output by approximately 4.30%;
  Rhapsody does not guarantee that all inputs become smaller.

Determinism:
  Optimized experimental generations produced byte-identical
  containers to the tested original implementation across verified
  datasets. This supports reproducibility of the tested optimization,
  not a claim about all conceivable inputs.


7. POTENTIAL APPLICATIONS AND CUSTOMERS
----------------------------------------------------------------------

The strongest candidate application suggested by these results is
rapid backup and recovery of file populations with millions of small
entries. Potential users include:

  - Backup and recovery software developers.
  - Operators of large file-based stores, logs and records.
  - Software development or deployment teams.
  - Operators of suitable blockchain and other directory-based systems.
  - Companies seeking a proprietary archival component for integration.

In these settings the cost of downtime, repeated deployments or waiting
for millions of files to return may outweigh the value of achieving the
smallest possible archive.

Conversely, systems dominated by bandwidth or storage constraints may
prefer stronger compression even if restoration takes longer. Other
workloads may favor another archiver entirely.

Rhapsody also has a tested message-compression use in its originating
software project. That use is distinct from the directory-archiving
benchmark reported here.

A separate historical experimental Rhapsody interface has been observed
to produce fixed 5,456-bit fingerprints (682 bytes). This is a separate
capability from reversible archiving. The observed output width is not
a claim of 5,456-bit security, standardized SHA status, proven
collision resistance, preimage resistance, encryption or password
security. The internal design and private dependencies are withheld.

These are potential applications, not independently established markets
or guaranteed business outcomes. Commercial licensing or exclusive
ownership discussions are possible by agreement with the rights holder.


8. SCOPE AND LIMITATIONS
----------------------------------------------------------------------

  - The main comparison is one frozen dataset, one computer and one
    run per configuration. It is not a universal performance ranking.
  - Packing cache conditions were not perfectly matched. Restoration
    was more consistently controlled by separate restarts.
  - This is a complete archiving-workflow comparison, incorporating
    filesystem overhead, not a pure codec comparison.
  - More workloads, repeated runs and different machines are needed
    before general-purpose performance claims can be established.
  - The archiving benchmark does not establish encryption,
    cryptographic confidentiality or resistance to attackers.
    A private format is not in itself proof of security. Any separate
    security functionality requires its own assessment.
  - Random access, selective extraction, incremental updates,
    recovery from damaged archives and comprehensive filesystem
    feature coverage remain outside the demonstrated scope.
  - A polished commercial distribution, usability and independent
    external technical review remain future work.

The main advantage should be stated precisely: Rhapsody delivered
substantially faster restoration than ZIP, native .7z and TAR + LZ4,
and was effectively level with TAR + Zstandard in this single-run
multi-million-file experiment, with comparatively compact archives.


9. IN ONE SENTENCE
----------------------------------------------------------------------

Rhapsody of Absurdity is a proprietary lossless archiving technology
that, on a tested five-million-file project, delivered substantially
faster restoration than ZIP, solid .7z and TAR + LZ4, smaller
archives than ZIP and TAR + LZ4, and practically equivalent workflow
times to TAR + Zstandard, which produced a smaller archive and the
shortest measured combined time. All five methods passed the stated
verification procedure.


Evidence basis: Creator-run experiments, 25-29 December 2026;
reported terminal outputs and complete logical comparisons. The
private source, project data, internal format and local identifiers
are intentionally omitted.

Contact: gznymbrf1@gmail.com


<img width="1672" height="940" alt="Rhapsody alone in a blue cyberpunk cosmos" src="https://github.com/user-attachments/assets/622c674d-702e-46a9-a67b-4609238647a6" />
