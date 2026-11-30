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
3. [x] **G4-3 — REA setup probe**: `rea-agents@6.10.1` installed pinned
       (`--save-exact`, `--ignore-scripts`) under
       `/home/z/my-project/research/rea-work/` — CLI works without an LLM
       API key (agent-independent commands; no owner-input dependency);
       provenance recorded in the study doc §3; invoked via scrubbed env.
4. [x] **G4-3 — engine acquisition probe**: Ghidra 12.2 official GitHub
       release downloaded (569,712,708 bytes; SHA-256 recorded — upstream
       publishes no separate checksum asset) + Temurin JDK 25.0.5.1
       (Adoptium, checksum-verified; Ghidra 12.2 requires JDK 25+).
       Both installed rootless under `research/rea-work/`.
5. [x] **G4-7/G4-8 — analysis**: `TeraCopy.dll` engine-region pass
       (0x4a0000-0x56d000: 4,863 functions) then whole-DLL pass
       (7,917 of 8,138 functions, 0 failures, 221 external thunks); one
       engine process at a time, heap 2 GB, REA_GHIDRA_CHECKPOINT_DIR
       enabled; vtable/xref/trace-guided discovery + pseudocode grep for
       hash constants, flush/async APIs, buffer sizes, Sleep callers;
       delay-import table decoded. Central finding [R-3]: the transfer
       driver loop is NOT in the engine DLL (packed GUI). Near-zero
       targets skipped per G4-8 with recorded reasoning; packed GUI not
       unpacked (G4-4).
6. [x] **G4-2 — distillation**: [R]-schema facts [R-1]..[R-5] written to
       `docs/research/teracopy-findings.md` §3a (provenance run record
       included); candidate map rows C1/C3/C4 updated, new row C9 added;
       study doc §3 (tooling + provenance) and §5 (status) updated; raw
       output stays in `research/rea-work/` (decomp-tc317-full/,
       checkpoints/, evidence/).
7. [x] **Findings gate (Gate 5)**: three parallel adversarial agents ran
       stateless and independently. Outcome: **PASSED — zero BLOCK**
       (RT: PROCEED-WITH-CONDITIONS high; AU: PROCEED-WITH-CONDITIONS
       high; ST: PROCEED high). Verdicts C1–C9 issued (C2/C3/C7/C9
       ADOPT record-only; C1 DEFER with profile-first precondition; C4
       DEFER explicit; C5/C6/C8 DEFER to candidates list); **S11 buried**;
       S10 exits done; session pipeline short-circuits (no S11, no
       release — zero product-code delta since v1.2.1). Record:
       `../reviews/2026-11-27-gate-5-s10-findings.md` (conditions
       G5-R1..G5-S2 recorded there).
8. [x] Apply verdicts: ROADMAP S10 → done (exit wording per Strategist);
       candidates list extended with C1/C4/C5/C6 preconditions +
       reactivation triggers; C2/C3/C7/C9 closed as record-only
       validations; MEMORY.md updated (S10 done; toolchain-absent note);
       Gate-5 conditions applied to the findings/study docs (probe-tool
       docstrings rewritten; §2 reconciled to ext-3.17/payload-msi;
       [R-5] reworded; full target hash + tree recorded).
9. [x] Final step (mandatory): `bash harness/scripts/backup.sh "<desc>"`
       — run 2026-11-27T11:49:52Z as backup `a5c7d1f` (+ log-row commit
       `dcc7b04`, push ok; see `../backups/LOG.md`). Checkbox ticked
       post-hoc at the 2026-11-30 recovery — the backup ran after the
       plan file was last written, before this box could be updated.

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
