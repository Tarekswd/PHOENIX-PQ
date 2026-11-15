# Proposal: Do compiler-level constant-time primitives fix HQC's branches, and at what cost?

Status: proposed (needs project-lead approval per IMPLEMENTATION.md before Phase 2/5 work).
Date: 2026-11-15. Author: Tarek Ahmadieh.

## The gap this owns

The attack side is now closed by strong teams:

- Dong & Guo (ePrint 2026/693) exploit the AVX2 `find_peaks` Clang branch for full HQC key recovery.
- CTGREP (ePrint 2026/2653) scans whole libraries, HQC included, for compiler-induced CT violations.
- Both note source-level barriers *can* remove the branch, but neither measures a portable fix or its cost. Dong & Guo call barriers "engineering evidence ... rather than a portable guarantee" [proof: scrape of eprint.iacr.org/2026/693.pdf, this session].

What nobody has published: whether a **compiler-level** constant-time primitive removes these branches across compilers and optimization levels, and what it costs in cycles. Trail of Bits proposed exactly such a primitive, `__builtin_ct_select`, for LLVM (blog 2025-12-02, llvm/llvm-project PR 166702, under review at that date) [proof: firecrawl_search result, this session]. HQC is a concrete, high-value target to evaluate it on.

## Research question

For each HQC constant-time selection that a compiler currently turns into a secret-dependent branch
(`find_peaks`, `vect_write_support_to_vector`, `gf_carryless_mul`):

1. Does the source-level value-barrier patch (ours) remove the branch across {GCC, Clang 14/16/18/20} x {-O0..-Oz} x {x86-64, AArch64, RISC-V}? Where does it fail?
2. Does `__builtin_ct_select` (patched LLVM) remove it where the barrier fails, e.g. on targets without cmov such as RISC-V, which CTGREP flags as worst?
3. What is the cycle cost of each mitigation, measured, versus the unhardened -O3 baseline?

(1) and (3) are the honest, self-contained core; (2) is the stretch that depends on building the LLVM branch.

## Why it is defensible (not another F-series dead end)

- It is a **measurement** paper, not a theory claim, so it cannot be scooped by a proof.
- The three attack/scan papers above set up the problem and explicitly leave the portable-fix question open.
- We already have the build matrix, the value-barrier patch, the KAT gate and the dudect harness; this reuses them rather than building new machinery.

## Method (reuses existing tooling)

- Branch presence: existing `experiments/hqc-ct/` (Valgrind ctgrind + objdump branch scan), extended to AArch64/RISC-V via cross-compile + QEMU (ARM path already works).
- Cost: existing dudect harness and `bench/`, on quiet bare metal (the pending bare-metal item) so the `key` positive control is first detectable; cycle deltas per mitigation.
- Correctness: existing KAT gate on every build.
- `__builtin_ct_select`: build the Trail of Bits LLVM branch; apply to the three sites; repeat. Gated behind (1)/(3) landing first.

## Deliverable

A short measurement paper: "Fixing HQC's compiler-induced branches: source barriers vs. compiler primitives, across compilers, targets and optimization levels, with cost." Companion to 2026/693 and CTGREP.

## Bare-metal timing setup (status: APPROVED 2026-11-15)

The timing half is invalid until the dudect `key` positive control is detectable; under WSL2 it was not
(CPU boost could not be disabled), so measurements resolved only large effects. On bare-metal Linux:

0. Quiet the machine each session (exact knobs depend on the CPU; the validation box is AMD Ryzen):
   - turbo/boost off: AMD `/sys/devices/system/cpu/cpufreq/boost`=0, Intel `intel_pstate/no_turbo`=1;
   - `cpupower frequency-set -g performance`;
   - pin to one isolated core (`isolcpus=` / `taskset -c`), disable the SMT sibling;
   - no desktop session; stop background services.
1. GATE: run the existing dudect harness and require the `key` positive control to show a clear |t|.
   Nothing downstream counts until this passes.
2. Experiment (reuses existing tooling): build the three sites unpatched and with the value-barrier
   patch across {GCC, Clang 14/16/18} x {-O0..-Oz} via build_matrix.sh; branch presence via Valgrind
   ctgrind + objdump scan; cost via dudect/bench cycle deltas vs unpatched -O3; KAT gate every build.
3. Stretch: LLVM PR 166702 (`llvm.ct.select` intrinsic / `__builtin_ct_select`) is still OPEN, not
   merged, as of 2026-11-15 [checked github.com/llvm/llvm-project/pull/166702]. So this means building
   from the PR branch, with an API that may still change -- apply to the three sites, repeat 2. Gate
   behind 2 landing, and re-check whether the PR has merged into a release before committing to it.

## Hard prerequisites / risks

- Bare-metal Linux box with CPU boost disabled. Without it the timing half is as weak as the current WSL2 dudect (key control undetected). This is the critical-path dependency.
- RISC-V and the LLVM branch are real build effort; scope (1)+(3) as the paper, (2) as a section that may be cut.
- Before writing: re-check 2026 ePrint for a mitigation-cost paper on PQC compiler branches; if one appears, this narrows to an HQC-specific note. (Apply the F3/F4 lesson.)
