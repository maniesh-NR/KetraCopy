# Plan 05 — 2026-11-27: S10 execution plan 2 of ≤2 — REA study + findings gate

**Trigger**: owner session directive 2026-11-27 ("implement everything that
does not require my input… backup after each stage… parallelize…") +
Gate 4 PASSED (`../reviews/2026-11-27-gate-4-rea-amendment.md`) on charter
Amendment A1 (REA tooling; `state/ROADMAP.md` §A1 + Gate-4 conditions).

**State on entry**: S10 plan 1 done (`bd8056f`); 3.17 binaries in hand via
the vendor MSI channel (outside the repo); 4.0.5 payload still behind
protected streams (not circumvented); Gate-4 record written BEFORE this
plan began (RT-8). Time-box: this is execution plan **2 of 2** — the
findings gate must run before this plan closes, on whatever [A]/[B]/[R]
facts are available (blow-out rule, ST-1).

## Steps (Gate-4 condition mapping)

1. [x] Bootstrap: gate record verified written first; repo clean at
       `60040cd`; outer repo originless.
2. [x] **G4-9 — first commit of this plan**: CLEANROOM.md second amendment
       (Track B bullet amended itself: REA/Ghidra decompilation of the
       3.17 binaries in the project's private development sandbox
       post-1.2.1; [A]/[B]/[R] as the disclosed boundary; packed GUI exe
       and content-stream protection not circumvented) + this plan file.
       No REA execution precedes this commit (verified by commit order at
       the findings gate).
3. [ ] **G4-3 — REA setup probe**: pinned `rea-agents@6.10.1` installed
       under the outside-repo workdir `/home/z/my-project/research/rea-work/`
       (`npm init -y` + `npm install --save-exact rea-agents@6.10.1`,
       `--ignore-scripts` first, relaxed only if REA cannot function —
       recorded either way); REA invoked with GitHub credential material
       absent from its environment; REA provenance (repo morluto/rea,
       version, commit) recorded in the study doc §3; record REA's own
       runtime prerequisites (an LLM-API-key requirement = owner-input
       dependency → G4-7 degradation path triggers).
4. [ ] **G4-3 — engine acquisition probe**: Ghidra from the official
       GitHub release only, SHA-256 verified + recorded, installed rootless
       under `research/rea-work/`. If the download is infeasible (network),
       record honestly and degrade (objdump-level facts only, Gate-3
       pattern) — degradation recorded = Minor note; unrecorded = Major.
5. [ ] **G4-7/G4-8 — analysis**: `TeraCopy.dll` (engine) FIRST — I/O call
       structure, buffer sizes, queue depth, verification timing structure,
       resume/journal on-disk layout, throttle parameters, memory profile;
       `TeraCopyService.exe` low priority; hash DLLs / `Context.dll` /
       4.0.5 bootstrapper near-zero — only if the engine work completes
       early. Max ONE native engine process at a time; Ghidra heap cap
       ≤ 2 GB; heavy native analysis sequenced before any S11 cargo
       builds. `TeraCopy.exe` (packed): recorded as "packed, low yield"
       only — no unpacking/deobfuscation (G4-4).
6. [ ] **G4-2 — distillation**: [R]-tagged functional facts enter
       `docs/research/teracopy-findings.md` ONLY where they speak to C1–C8
       or the §4 open questions, within the [R] schema (allowed: numeric
       constants with units, OS API names, algorithm-class names,
       timing/size measurements; barred: control-flow sequences,
       field-by-field layouts, identifier names, magic constants beyond
       stated sizes). Study doc §3 (tooling + provenance) and §5 (status)
       updated. Raw REA/Ghidra output stays in `research/rea-work/`.
7. [ ] **Findings gate (Gate 5)**: three parallel adversarial agents
       (Red Team / Auditor / Strategist, stateless, independent).
       Checklist: per-candidate verdicts C1–C8 (G4-5: any ADOPT with a
       performance expected-effect must name a sandbox-reproducible
       in-S11 benchmark, else DEFER; C4 defers explicitly — Track-A
       dependent); [R] schema audit (Auditor spot-checks ≥2 [R] entries
       against raw output in `research/rea-work/`); tree contamination
       check (no vendor binaries/assets/raw traces/decompiler output in
       any S10 commit; G4-4 bans included); commit-order check (CLEANROOM
       first commit); time-box audit (plan-03 + plan-05 = 2 of 2).
8. [ ] Apply verdicts: ROADMAP S10 → done (or blocked-on-owner), S11 row
       added only for ADOPTed candidates (expected effect + benchmark +
       effort); MEMORY.md updated.
9. [ ] Final step (mandatory): `bash harness/scripts/backup.sh "<desc>"`.

## Scope guard (binding for this plan)

Study execution per the amended charter ONLY — no KetraCopy product-code
changes (S11, if scheduled by the findings gate, is a separate plan with
its own verification and gate). No Track-A owner-rig work (owner input).
Circumvention bans (G4-4) absolute. If REA/engine cannot run or complete:
record the degradation + partial results, the findings gate STILL runs
(blow-out rule), and a third execution plan is FORBIDDEN absent a fresh
owner-directed amendment at a fresh gate.

## Parallelization (session directive)

Gate-5 reviewers run stateless and in parallel (one message, three
agents). REA/Ghidra analysis runs are bounded to ONE concurrent native
engine process (G4-7) — sequential where the tooling requires, parallel
only for independent non-engine steps.
