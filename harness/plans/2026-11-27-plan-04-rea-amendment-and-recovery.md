# Plan 04 — 2026-11-27: S10 charter Amendment A1 (REA tooling) + session recovery

**Trigger**: owner directive (2026-11-27, verbatim): "Add to roadmap: use
reverse engineer everything (https://github.com/morluto/rea) to decompile
and reverse engineer the install files for teracopy 3.17
(https://codesector.com/files/teracopy.exe) and teracopy 4.0.5
(https://codesector.com/files/teracopy4.0.5.exe), to study if there are any
methods for local file transfer and verification that can be incorporated
in to this project to improve performance, stability, and resource use."
Session directive: "This session: Implement everything that does not
require my input in a single session. Backup after each stage is complete.
Parallelize the workflow across as many agents as possible."

**State on entry**: S10 plan 1 of ≤2 done (`bd8056f`/`c2b84cc`, pushed);
v1.2.1 live. The sandbox snapshot automation had deleted the project
`.git` a **3rd** time (after backup #11) — recovered per MEMORY.md before
any amendment work.

## Steps

1. [x] Recovery: outer-repo origin check (none — still safe), workspace
       repo re-init onto `origin/main`, identity + credential store
       restored, tree verified clean (`HEAD == origin/main == c2b84cc`).
       MEMORY.md 3rd-occurrence note. **Recovery backup `419e0d5`**
       (push: ok). Rust toolchain reinstall: first background attempt
       failed silently (0-byte log, Gate-4 AU finding); re-issued detached
       — status to be verified before any Rust-consuming stage (Rust is
       needed for S11, not plan-05).
2. [x] Author the amendment: this plan, `decisions/ADR-0004-rea-re-tooling-amendment.md`,
       and `state/ROADMAP.md` §"Amendment A1" (REA tooling, [R] tag,
       venue, targets, honest engine feasibility + degradation path,
       CLEANROOM second amendment as plan-2's first commit, time-box
       preserved). Also part of this plan (harness infra, not study
       execution — Gate-3 RT-4 precedent, ordered by Gate 4 condition
       G4-1): the mechanical guard extension (`.gitignore` + `backup.sh`
       pre-flight denylist for node_modules/, .ghidra/, .rea/, rea-work/,
       *.gpr, *.rep, *.java, and any *.rep/ path), tested both ways
       (8/8 ignored at layer 1; force-staged artifacts FATAL at layer 2).
3. [x] **Gate 4** — adversarial panel (Red Team / Auditor / Strategist;
       independent, stateless, no cross-reading) on Amendment A1.
       Outcome: **PASSED — zero BLOCK** (RT: PROCEED-WITH-CONDITIONS
       high, incl. 1 Critical; AU: PROCEED high; ST: PROCEED-WITH-
       CONDITIONS high).
4. [x] Record all verdicts in `reviews/2026-11-27-gate-4-rea-amendment.md`;
       apply amendment-scope conditions immediately (G4-1 guard extension
       + tests, G4-6 session-scope boundary, G4-10 environmental notes,
       RT-6/RT-7/RT-8/ST-1/ST-6/AU-2 wording); stage-scope conditions
       (G4-2..G4-5, G4-7..G4-9) recorded as plan-05 entry criteria in
       `state/ROADMAP.md` §"Gate 4 conditions".
5. [ ] Final step (mandatory): `bash harness/scripts/backup.sh "<desc>"`.

## Scope guard (binding for this plan)

Amendment only — this plan performs **no study execution**: no REA/npm
install, no Ghidra download, no decompilation, no code changes. Execution
starts in plan 05 and only if Gate 4 reaches consensus.

## Parallelization (session directive)

Gate 4 reviewers ran stateless and in parallel (one message, three
agents). Plan 05 parallelizes independent REA analysis runs where the
tooling allows, bounded by Gate 4 condition G4-7 (max ONE concurrent
native engine process; Ghidra heap ≤ 2 GB).
