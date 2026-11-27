# ADR-0004: S10 charter Amendment A1 — REA decompilation tooling

Date: 2026-11-27 · Status: ACCEPTED (owner directive; Gate 4 PASSED
with conditions — record: `harness/reviews/2026-11-27-gate-4-rea-amendment.md`;
conditions G4-1..G4-10 bound plan-05 and the findings gate)

## Context

The project owner directed on 2026-11-27:

> "Add to roadmap: use reverse engineer everything
> (https://github.com/morluto/rea) to decompile and reverse engineer the
> install files for teracopy 3.17 (https://codesector.com/files/teracopy.exe)
> and teracopy 4.0.5 (https://codesector.com/files/teracopy4.0.5.exe), to
> study if there are any methods for local file transfer and verification
> that can be incorporated in to this project to improve performance,
> stability, and resource use."

And for the session: "This session: Implement everything that does not
require my input in a single session. Backup after each stage is complete.
Parallelize the workflow across as many agents as possible."

S10 (TeraCopy reference study, ADR-0003 / Gate 3) is mid-flight: plan 1 of
≤ 2 is done — packaging mapped for both versions, 3.17 binaries in hand via
the vendor's own MSI channel, PE inventories + candidate map C1–C8 recorded
in `docs/research/`; plan 2 (findings gate) is pending. The new directive
names a specific RE tool — REA (morluto/rea; npm `rea-agents`) — an
agent-facing MCP/CLI orchestrator that drives native decompilers
(Ghidra/IDA/Hopper/Kuna). Tension to resolve: the Gate-3-hardened charter
bounds the repo record to functional interface facts ([A]/[B] provenance)
and bars decompiler output from the repository; the owner now explicitly
mandates decompilation tooling for the study.

## Decision

1. Adopt charter **Amendment A1** (authoritative text:
   `state/ROADMAP.md` §"Amendment A1"):
   - REA becomes the mandated RE tooling for the static track, executed in
     the sandbox (owner-directed private dev environment; vendor binaries
     stay outside the repo). Gate 3 RT-2 is unchanged — no vendor material
     in CI.
   - New provenance tag **[R]** for facts distilled from REA-assisted
     decompilation (sub-class of inventory-derived facts; the analysis run
     is recorded: REA version + engine + target + date). Guardrail-6
     exclusivity otherwise unchanged.
   - Repo record bounds unchanged: functional interface facts only; no
     decompiled code, pseudocode, decompiler output, vendor strings or
     resources in the repo; raw output stays outside the repo.
   - Targets: the in-hand 3.17 binaries (primary: TeraCopy.dll engine);
     4.0.5's payload stays behind protected container streams — **not**
     circumvented; the owner-rig export path (study §4.1) remains the only
     route to 4.0.5 payload binaries; REA on the 4.0.5 bootstrapper is
     allowed (installer-stub facts only).
   - Engine feasibility is honest and unproven: REA native decompilation
     needs Ghidra/IDA/Hopper/Kuna; the sandbox has node/npm + OpenJDK 21
     (present, though not recorded in the Gate-3 inventory) — rootless
     Ghidra headless is plausible but unproven. S10 plan 2 opens with a
     recorded REA setup probe and an explicit degradation path
     (objdump-level facts only) if it cannot run. Unrecorded
     degradation = Major finding.
   - `docs/CLEANROOM.md` gets a second amendment disclosing REA-assisted
     decompilation post-1.2.1 — the **first commit of S10 plan 2**, before
     any REA execution (RT-1 commit-order pattern).
   - Time-box preserved: S10 completes within 2 execution plans
     (plan-03 done + plan-05); this amendment (plan-04) is an amendment
     plan, not an execution plan.
2. Gate 4 (fresh adversarial panel: Red Team / Auditor / Strategist,
   independent, per WORKFLOW §2) must pass on this amendment before any
   REA execution. A BLOCK verdict sends it back for revision.
3. The session directive ("implement everything not requiring owner
   input… backup after each stage… parallelize agents") is operationalized
   as: S10 plan 2 (REA study + findings gate) → if candidates are adopted,
   S11 implementation → verification → release-readiness gate → release —
   each plan ending with `harness/scripts/backup.sh`, gates run as parallel
   independent agents. Stages that require owner input (Track-A owner-rig
   data, PAT decisions, Android SDK builds) are explicitly not blocked on.
   **Session-scope boundary (Gate 4, ST-2)**: this pipeline is the FULL
   extent of the session directive — the post-1.2.1 candidates (HTTPS LAN
   receiver, APK release wiring, Flatpak publish, i18n) stay unscheduled
   this session. **Record-bounds honesty (Gate 4, ST-6)**: A1 extends the
   admissible source set — decompiler-distilled internal functional facts
   become admissible under [R] with analysis-run provenance, beyond
   Gate-3's Track-B API-boundary scope; raw output stays barred, and the
   CLEANROOM second amendment states the boundary in exactly those terms.
   **Blow-out rule (Gate 4, ST-1)**: if REA work cannot complete within
   plan-05, partial results are recorded, the findings gate still runs on
   the available [A]/[B]/[R] facts, and a third execution plan is
   FORBIDDEN absent a fresh owner-directed amendment at a fresh gate.

## Consequences

- The study gains a decompiler-grade static track (buffer sizes, queue
  depth, I/O structure, journal layout, throttle design, hash integration
  of the 3.17 engine) while the public repo's record stays
  functional-facts-only with auditable provenance.
- Legal exposure framing unchanged from ADR-0003: minimized, not
  eliminated; owner-directed study; residual risk accepted by the owner;
  nothing here is legal advice.
- If REA/engine cannot run in the sandbox, the charter's degradation path
  keeps S10 exit criteria satisfiable (findings gate still issues
  per-candidate verdicts on [B]-grade facts alone).
- S11 remains unscheduled until the findings gate adopts candidates.

## Gate 4 outcome (2026-11-27)

The amendment gate **PASSED**: zero BLOCK — Red Team
PROCEED-WITH-CONDITIONS (high), Auditor PROCEED (high), Strategist
PROCEED-WITH-CONDITIONS (high). Consolidated as conditions **G4-1..G4-10**
(binding text: `harness/state/ROADMAP.md` §"Gate 4 conditions"). Applied
at gate time: G4-1 (mechanical guard extension — `.gitignore` + `backup.sh`
pre-flight, tested both ways: 8/8 artifact classes ignored at layer 1;
force-staged artifacts FATAL at layer 2), G4-6 (session-scope boundary),
record-bounds honesty + venue scope-note + blow-out rule wording
(ST-6/RT-6/ST-1), G4-10 (rustup restart note; extraction-tree citation
rule). Plan-05 entry criteria: G4-2 [R] schema (audited at the findings
gate), G4-3 tool trust (pinned versions, Ghidra SHA-256 verified,
credentials-scrubbed environment, provenance record), G4-4 circumvention
bans (packed TeraCopy.exe; bootstrapper protection mechanism), G4-5
adoption discipline (benchmark-named adopt verdicts or defer), G4-7
concurrency bound (one native engine, ≤2 GB heap, footprint + REA
prerequisites recorded), G4-8 yield ranking + admissibility rule, G4-9
CLEANROOM second-amendment content spec (first commit of plan-05).
