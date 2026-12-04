# HQC Implementation Security: Work Summary

**Author:** Tarek Ahmadieh
**Email:** tarek.ahmadieh2006@gmail.com
**Date:** 18 November 2026
**Repository:** https://github.com/Tarekswd/PHOENIX-PQ
**Prepared for:** discussion of potential collaboration

This note summarises my work on the implementation security of HQC, the code-based KEM
selected by NIST in March 2025 as a backup to ML-KEM. It covers three strands: a
constant-time and correctness audit of the official implementation; two upstream
contributions to liboqs; and a prototype hybrid KEM. The audit and the hybrid-KEM prototype
(strands 1 and 3) are in the repository above; the two liboqs contributions (strand 2) were made
directly to the liboqs project and are referenced below by their issue and pull-request numbers.
This document is a self-contained overview with the main results and their limitations.

Positioning: this is deliberately the *defender's* side of HQC implementation security. It
complements the recent attack and scanning work of Dong & Guo (ePrint 2026/693, the first
cache-timing full key-recovery attack on HQC) and the CTGREP compiler-scanning study
(ePrint 2026/2653), with independent reproduction, a measured failure-rate impact, and a
tested source-level fix.

---

## 1. Constant-time and correctness audit of HQC

**Scope.** The official implementation (gitlab.com/pqc-hqc/hqc) at tags v5.0.0 (f46e542) and
v5.1.0 (06567cc), parameter sets HQC-1/3/5. Build matrix: {reference, AVX2} x {GCC 13.3.0,
Clang 18.1.3} x {-O0, -O1, -O2, -O3, -Os} = 40 builds per parameter set per version. Every
build is checked against the official KAT files. Secrets are marked undefined for Valgrind
memcheck (the ctgrind technique), so any branch or memory access that depends on them is
reported. Platform: Ubuntu 24.04, x86-64 (AMD Zen 2).

### 1.1 Build correctness
36 of 40 builds per version pass the KATs. The four failures are the AVX2 code built with GCC
at -O2 and -Os, in both versions and all three parameter sets; with random keys, valid
ciphertexts fail to decapsulate in 294 of 300 runs. The cause is a strict-aliasing violation in
`find_peaks` (`src/x86_64/avx256/reed_muller.c`), which reads an `__m256i` through a
`uint16_t*`. A one-line `memcpy` fix, or `-fno-strict-aliasing`, makes all builds pass. This
defect is already tracked upstream (HQC #39, #46); I reproduce it independently. Builds at the
documented default (-O3) are unaffected.

### 1.2 Secret-dependent control flow
Valgrind produces 59 distinct reports for HQC-1 (HQC-3/5 add no new locations), which triage
into: rejection sampling (variable-time by design), the known AVX2 `find_peaks` peak-search
branch at -O3 (HQC #11), and two compiler-introduced branches in the **reference** code under
Clang that are not a secret-dependent branch in the source:
- `vect_write_support_to_vector` (key/randomness sampling): Clang turns the constant-time mask
  `1 ^ ((t|-t)>>31)` into `cmp; je` on (loop word == secret support word), at -O1..-O3 and -Os.
  Because HQC re-derives the secret support in every decapsulation, this branch runs on the
  long-term key each time.
- `gf_carryless_mul` (Reed-Solomon multiply): a similar branch on field-element bits, at -O1.

These are in the reference implementation that liboqs ships, and in different functions from the
AVX2 decoder branch that Dong & Guo exploit; the two are distinct. A source-level fix exists and
is being coordinated with the relevant maintainers; I can share it once that process allows.

### 1.3 Timing of the known decoder branch
A dudect fixed-vs-random Welch test on HQC-1 Reed-Muller decoding (block noise weight 132,
2x10^6 interleaved measurements on a pinned core, inputs prepared before timing) measures the
AVX2 `find_peaks` branch at |t| up to 88.4; the branch-free reference decoder, used as a
control, stays at |t| <= 1.5. This turns the known tool report into a measured timing
dependence. (Caveat: measured under WSL2, where CPU boost cannot be disabled; this resolves
large effects only. A bare-metal campaign is planned.)

### 1.4 Decryption-failure impact of the #46 peak-search defect (main original result)
The #46 issue and the pq-verify audit both note that the effect of the AVX2 peak-search defect
on the decryption failure rate (DFR) had not been estimated. I estimated it, combining
simulation with an exact per-weight model.

- Simulation builds the decoder input exactly as `hqc_pke_decrypt` does, and decodes each block
  with three decoders side by side: reference (exact ML), official AVX2, and AVX2 with the #46
  width fix.
- The exact model is hypergeometric per block weight with a union bound over the 127 RM
  competitors; it matches simulation where probabilities are small.

| | HQC-1 | HQC-3 | HQC-5 |
|---|---|---|---|
| Real-noise blocks simulated | 8.84e8 | 4.03e8 | 3.92e8 |
| Reference block error rate p | 9.43e-4 | 6.97e-5 | 5.20e-4 |
| Defect-only errors observed | 0 | 0 | 0 |
| Model defect rate q | 7.8e-12 | 7.6e-33 | 7.3e-34 |

For HQC-1, q/p ~ 8e-9; for HQC-3/5 the effect is essentially zero. About 1.68x10^9 blocks of
simulated real decryption noise were used in total. Conclusion: the defect's DFR impact is
negligible. Intuition: the defect needs a *light* block plus a second codeword above the
peak-search cap, a ~7-sigma event, whereas decryption failures come from heavy blocks.

### 1.5 Crafted ciphertexts
Using knowledge of the secret, I built ciphertexts that force the reference and AVX2 decoders to
disagree on up to all 46 of HQC-1's blocks. Over 5,000 crafted plus 500 honest and 500 random
ciphertexts (6,000 total), the decapsulation shared secrets were identical between a reference
build and an AVX2-decoder build in every case. This is what the FO transform with implicit
rejection predicts: the rejection key does not depend on the decoded message, so the decoder
difference does not reach the output. The defect therefore affects only the honest DFR of 1.4.

---

## 2. Upstream contributions to liboqs

These were made directly to the liboqs project (github.com/open-quantum-safe/liboqs) and are
not part of the PHOENIX-PQ repository; each is linked by its issue or pull-request number.

### 2.1 Alignment / undefined-behaviour issue in the imported HQC code (#2684)
liboqs imports HQC from the reference implementation. The imported code passes `uint8_t`
message buffers as `uint64_t*` (the problem of upstream HQC #31). I traced the pointer:
`hqc_pke_encrypt` -> `code_encode` -> `reed_solomon_encode`, and the matching decrypt path; the
buffer is only ever read through `memcpy`, so on the current path there is no actual misaligned
64-bit load. The remaining issue is the pointer conversion itself, which is undefined behaviour
whenever the buffer is not 8-byte aligned (a `uint8_t` array gives no such guarantee) and would
become a real fault on strict-alignment targets if the code later dereferenced it directly. I
ran the HQC-1/3/5 `test_kem` and `kat_kem` tests under `-fsanitize=address,undefined,alignment`
(GCC 13.3, Clang 18.1.3, x86-64) with no sanitizer reports, and proposed declaring the buffers
as `uint64_t` arrays. The maintainers prefer to wait for the upstream fix and re-import it
rather than patch liboqs separately; the issue is open.
Link: https://github.com/open-quantum-safe/liboqs/issues/2684

### 2.2 Fuzzing KEM encapsulation with mutated public keys (#2687, PR #2710)
A libFuzzer harness (`tests/fuzz_test_kem_encaps.c`) that passes attacker-controlled /
mutated public keys to `OQS_KEM_encaps` and `OQS_KEM_encaps_derand`, and checks that
deterministic encapsulation stays consistent. It is KEM-generic, so it covers all liboqs KEMs
including HQC. Run under AddressSanitizer for over 186,000 executions (the sum of the
documented runs) with no findings. Awaiting
maintainer review.
Links: https://github.com/open-quantum-safe/liboqs/issues/2687 ,
https://github.com/open-quantum-safe/liboqs/pull/2710

---

## 3. PHX-Tri: a hybrid KEM prototype

A prototype KEM combining X25519 (classical), ML-KEM-768 (lattice) and HQC-3 (code-based) with
a QSF-style combiner, so that it remains secure as long as any one component does. It has a
spec, test vectors, a constant-time check, benchmarks, and runs on x86-64, AArch64 and ARMv7
(the latter under QEMU). This is an engineering prototype; its security argument has not yet had
external review, and I would value feedback here in particular.

---

## 4. Relation to current literature
- Dong & Guo, "Breaking Optimized HQC" (ePrint 2026/693): first cache-timing full key-recovery
  attack on HQC, exploiting the Clang-introduced branch in the AVX2 `find_peaks` decoder. My
  dudect measurement (1.3) is an independent confirmation of that branch's timing signal; my
  reference-code findings (1.2) are a distinct code path their attack does not treat.
- CTGREP (ePrint 2026/2653): large-scale scanning for compiler-induced constant-time violations,
  including HQC under PQClean. My work is the per-defect defender's analysis (impact + fix).
- Starfighters (Connolly et al., IEEE S&P 2026): proves the C2PRI property of HQC's v5 transform,
  which is what makes HQC usable in QSF-style hybrid combiners such as PHX-Tri.

## 5. What is established vs open
- Established: the build/KAT behaviour, the Valgrind triage, the dudect measurement, the DFR
  estimate (simulation + exact model), the crafted-ciphertext result, and the two liboqs items.
- Open / caveats: the timing is from one x86-64 microarchitecture under WSL2 (large effects
  only); the DFR mapping assumes independent blocks and reports relative change; the
  crafted-ciphertext experiment covers HQC-1; PHX-Tri's security argument is unreviewed.

## 6. Reproduction
All tooling is in the repository, with per-experiment READMEs: `experiments/hqc-ct/` (build
matrix, Valgrind, parser), `experiments/hqc-dfr/` (DFR simulation and model), `phx-tri/`
(hybrid KEM), `paper/` (the write-up of strand 1). The audit requires Linux, GCC, Clang,
Valgrind and Python 3.
