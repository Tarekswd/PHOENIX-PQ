# Failed Hypotheses

## F1 (2026-11-03): "Generic three-way combiner security is an open theory problem"
- Result: False. GHP18, ePrint 2020/1364 (n-KEM CtKDF/CasKDF, Coq-checked) and ABK25 (multi-KEM, C2PRI) already cover it.
- Consequence: Direction 1 narrowed to concrete gaps G1.1-G1.3.

## F2 (2026-11-03): "AVX2 GCC -O2/-Os KAT failure in HQC is a new finding"
- Observation (reproduced here): HQC v5.1.0 and v5.0.0 avx256 built with GCC 13.3 at -O2 or -Os fail the official KATs; valid-ciphertext decaps failed 294/300 random runs. Bisected to `find_peaks` in `src/x86_64/avx256/reed_muller.c` (`uint16_t *ptr = (uint16_t *)&tmp;`, strict-aliasing UB). A one-line `memcpy` fix makes all 40 builds (2 versions x 20 configs) pass.
- Result: NOT new. Already tracked upstream as HQC issues #39 (2026-09-24) and #46 (2026-10-13, reported by Nicholas Clifford Maino with a patch, milestone v5.1.1). The same pattern was fixed in PQClean years earlier (PQClean #453 / PR #455).
- Value: independent reproduction; validates that the build matrix + KAT gate catches real defects.
- Lesson: search the upstream issue tracker (including closed items and mailing-list mirrors) BEFORE root-causing, not after.

## F3 (2026-11-05): "C2PRI of HQC's v5 transform is unanalysed in the literature"
- Claim made on 2026-11-04 in the paper draft and the outreach drafts: ABK25 models the 2024 HQC transform and KSW round-4 HQC, so the v5 transform was open; a classical-ROM sketch was written.
- Result: FALSE. Starfighters (Connolly et al., IEEE S&P 2026, ePrint 2025/1397), section 4.2, covers the 2025-08-22 transform. It gives classical and QROM bounds, (q+3)/2^256 and 8(2q+3)^2/2^256, and shows HQC is QSF-compatible.
- Caught before any outreach was sent. Paper Section 9, the HQC email and the C2PRI note were corrected; the review-request email to the ABK25 authors was withdrawn.
- Lesson: search by the *construction's* names (QSF, X-Wing, the combiner and transform names), not only by the scheme name plus property. Starfighters' title mentions neither HQC nor C2PRI.

## F4 (2026-11-15): "Quantifying the compiler-branch-to-key-recovery chain on HQC is an open end-to-end result"
- Idea considered: measure how much the E1 Clang branch leaks and feed it into information-set decoding for a key-recovery cost (theory + measurement "breakthrough").
- Result: FALSE / already done. Dong and Guo, "Breaking Optimized HQC" (ePrint 2026/693, Lund), mount the first cache-timing full key-recovery attack on HQC: same compiler-into-branch mechanism, a reliability-aware Soft-ISD decoder mapping noisy observations to full key recovery, measured on commodity hardware (HQC-1 in <10 s online, <30 min offline; 276 queries for 50% success in the PC-oracle model). They notified the HQC team and NIST in Feb 2026. Earlier, ISD-with-hints (Horlemann et al., ePrint 2021/279) already gives the "known block weights" hint model with worked HQC-128/256 cost curves.
- Important distinction (what remains ours): 2026/693 attacks the AVX2 `find_peaks` decoder branch; our E1/E2 are in the *reference* implementation (what liboqs ships), in the key/randomness sampler and `gf_mul`. Their attack does not treat these. Our dudect |t|=88 is an independent timing confirmation of the exact `find_peaks` branch they exploit.
- Consequence: paper reframed as the defender's companion to 2026/693 and CTGREP (2026/2653); both cited in paper and audit PDF. Do NOT write a standalone attack/ISD paper. The defensible new measurement is mitigation cost (does LLVM `__builtin_ct_select` remove these branches, and at what cost) -- see research/proposals/mitigation-ct-primitives.md.
- Lesson: for a hot target, search the current year's ePrint for the *attack* before proposing to quantify a leak; the strong teams (Guo, Barthe, Bernstein) move fast.
