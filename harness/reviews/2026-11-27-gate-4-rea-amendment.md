# Gate 4 — S10 charter Amendment A1 (REA decompilation tooling)

- **Date / time (UTC)**: 2026-11-27 ~10:40
- **Stage under review**: ROADMAP §"Amendment A1 (2026-11-27) — REA
  decompilation tooling" + `decisions/ADR-0004` + `plans/2026-11-27-plan-04`
  — the owner's 2026-11-27 directive ("use reverse engineer everything
  (https://github.com/morluto/rea) to decompile and reverse engineer the
  install files for teracopy 3.17 … and teracopy 4.0.5 …") plus the session
  directive ("implement everything not requiring my input… backup after
  each stage… parallelize the workflow across as many agents as
  possible"). **No REA execution had occurred** (plan-04 scope guard:
  amendment only; Auditor verified: no REA/Ghidra artifacts in tree, only
  the 3 amendment files dirty, no plan-05 drafted).
- **Trigger**: WORKFLOW §2 — no stage executes before a passed adversarial
  gate; the owner's original workflow mandate also requires adversarial
  examination of roadmap changes.
- **Inputs**: repo HEAD after recovery backup `419e0d5` (parent `c2b84cc` ==
  origin/main; 3rd `.git`-deletion recovered, tree verified clean), the
  three amendment files, `docs/CLEANROOM.md`, `docs/research/*`,
  Gate-3 record (RT-1/RT-2/RT-4 conditions), `WORKFLOW.md`, `MEMORY.md`,
  `backup.sh`, `.gitignore`, live sandbox probes. Reviewers ran stateless,
  in parallel, without visibility into each other (independence rule).

## Verdicts (recorded independently, before any cross-reading)

### Reviewer 1 — Red Team (compliance & contamination)
- Verdict: **PROCEED-WITH-CONDITIONS** — Confidence: high
- Findings:
  - [Critical] "Mechanically enforced" was FALSE for the artifact classes
    REA/npm/Ghidra actually produce: `.gitignore` had no node_modules/
    .ghidra/ *.gpr/ *.rep/ *.java rules and `backup.sh`'s denylist covered
    only installer-class binaries + the 4 installer hashes — plain-text
    decompile exports and an npm tree staged by `git add -A` would
    auto-publish to the PUBLIC repo (the exact Gate-3 RT-4 class).
  - [Major] The [R] tag re-opens the laundering path Gate-3 RT-3 closed;
    "journal layout"/"I/O call structure" bounds are prose-checkable at
    best; nothing in the exit criteria adjudicates [R] prose.
  - [Major] REA is unaudited third-party agent tooling that would run with
    access to the sandbox user context incl. the GitHub PAT; the amendment
    had no trust/pinning/credential-hygiene requirements.
  - [Major] Circumvention-adjacency unbanned: packed 3.17 `TeraCopy.exe`
    ("low yield" invites an agent to defeat the packer) and the 4.0.5
    bootstrapper (the very component implementing the content-stream
    protection the study records as NOT circumvented).
  - [Major] CLEANROOM second amendment under-specified: the current
    deeper-private-analysis sentence would self-contradict once [R] facts
    inform implementation; the Track B bullet must be amended itself, not
    appended to; "owner-directed hardware" is slippery for the sandbox.
  - [Minor] Venue ruling NOT breached (static Track B was always
    sandbox-sanctioned); record explicitly that decompilation exceeds the
    Gate-3-disclosed Track B scope and is authorized only by A1 + Gate 4.
  - [Minor] Plan-05 load risk under the single-session directive; sequence
    steps explicitly and record that the time-box counts execution plans,
    not wall-clock.
  - [Minor] Record at gate time that plan-05 begins only after the gate
    record is written, so the session directive cannot be read as
    overriding WORKFLOW §2.

### Reviewer 2 — Auditor (independent re-verification)
- Verdict: **PROCEED** — Confidence: high
- Verified (highlights): recovery backup `419e0d5` real and pushed; HEAD ==
  origin/main; outer repo originless with a push-blocking hook; owner
  directive quoted verbatim (incl. "in to") in all three files; Gate-3
  record + RT conditions as cited; node v24.22.3 / npm 11.19.1 / OpenJDK
  21.0.13 present; Ghidra absent (path sweep); REA claims verified against
  npm registry (`rea-agents` v6.10.1, "Reverse engineer anything… CLI and
  MCP server") and the morluto/rea README (Ghidra/IDA/Hopper/Kuna engines
  real); the 7 claimed in-hand 3.17 binaries present outside the repo
  with sizes matching findings §2; the 4 denylisted vendor SHA-256 hashes
  match BOTH the study doc §1 AND recomputation of the on-disk artifacts;
  denylist/tree hygiene checks all green; time-box accounting consistent
  (plan-02 amendment precedent); no `.github/workflows` change proposed;
  the three amendment files mutually consistent.
- Findings:
  - [Minor] plan-04's "Rust toolchain reinstalled in the background" step
    rider was FALSE at audit time (0-byte log, no ~/.cargo, no process).
    Condition: re-run the rustup bootstrap and restate accurately before
    any Rust-consuming stage (Rust is needed for S11, not plan-05).
  - [Minor] "new since the Gate-3 audit" not falsifiable from records
    (Gate-3 inventory silent on Java) — reword to "present, not recorded in
    the Gate-3 inventory".
  - [Minor] Forward reference to this gate record must exist before
    plan-04's final backup.
  - [Minor] Findings §2 mixes rows from two same-era extraction trees
    (~8-byte size variance, `ext-3.17/payload-msi/` vs `ext-current/payload/`)
    — cite one tree consistently (optional).

### Reviewer 3 — Strategist (roadmap & value)
- Verdict: **PROCEED-WITH-CONDITIONS** — Confidence: high
- Findings:
  - [Major] Time-box blow-out path unhandled: degradation covered only
    "REA cannot run", not "runs but does not complete" — a partial run
    invites a silent third execution plan (violates ST-6) or a stalled
    findings gate. Fix: explicit partial-results rule + third-plan ban.
  - [Major] Session-scope boundary unpinned against "implement everything
    not requiring my input" (HTTPS LAN, APK wiring, i18n all qualify under
    a literal reading) — pin the pipeline explicitly.
  - [Major] Concurrency bound missing: 2 vCPU / 3.9 GiB RAM / zero swap;
    Ghidra headless on the Delphi DLL can demand 1.5–3 GB heap — bound
    to ONE native engine process, heap ≤ ~2 GB, record footprint + REA's
    own runtime prerequisites (an owner-provided LLM API key requirement
    would make the REA track owner-input-dependent → degradation).
  - [Major] Expected-yield per target unpinned (theater risk, repeat of
    the Gate-3 Strategist warning): only `TeraCopy.dll` has plausible
    novel [R] yield; hash DLLs are public algorithms; Context.dll is
    shell glue; the bootstrapper has zero bearing on transfer/verification.
  - [Major] Adoption discipline under session momentum: no Track-A data →
    all "measured delta" columns N/A; require benchmark-named ADOPT
    verdicts (sandbox-reproducible in-S11 A/B) or DEFER; C4 defers
    explicitly.
  - [Minor] "Record bounds unchanged" is imprecise — A1 extends the
    admissible source set; label the delta honestly in ADR-0004/A1 and
    the CLEANROOM second amendment.
  - [Minor] Environmental limit (rootless Ghidra on 2 vCPU / 3.9 GB,
    zero swap) documented and priced in — probe-first framing correct.

## Consensus determination

- BLOCK count: **0** (rule: gate passes only with zero BLOCK).
- Outcome: **PASSED (round 1)** — Red Team PROCEED-WITH-CONDITIONS (high),
  Auditor PROCEED (high), Strategist PROCEED-WITH-CONDITIONS (high).
  S10 plan 2 (REA study + findings gate) is authorized to execute under
  the consolidated conditions below.

## Conditions & resolution tracking

Binding text: `state/ROADMAP.md` §"Gate 4 conditions" (G4-1..G4-10).
Applied at gate time = amendment-scope; plan-05 entry = binding before the
first REA/npm/Ghidra action; findings-gate = audited at S10 exit.

| # | From | Condition | Applies | Status |
|---|---|---|---|---|
| G4-1 | RT (Critical) | Mechanical guard extension: `.gitignore` + `backup.sh` pre-flight abort on node_modules/, .ghidra/, .rea/, rea-work/, *.gpr, *.rep, *.java, any *.rep/ path; REA+engine+output pinned to outside-repo workdir `/home/z/my-project/research/rea-work/` (invoked with cwd there); re-test both ways | gate time + plan-05 entry | **applied + tested** (layer 1: 8/8 ignored; layer 2: force-staged artifacts FATAL, exit 1 before commit; workdir pin recorded in ROADMAP + plan-05) |
| G4-2 | RT | [R] entry schema (allowed: numeric constants w/ units, OS API names, algorithm-class names, timing/size measurements; barred: control-flow sequences, field-by-field layouts, identifier names, magic constants beyond stated sizes); per-[R]-entry verdicts at findings gate; Auditor spot-checks ≥2 [R] entries vs raw output; schema-failing facts excluded from repo AND implementation | findings gate | recorded (ROADMAP G4-2); audit at S10 exit |
| G4-3 | RT | Tool trust: pinned REA version (lockfile / `--ignore-scripts` if tolerated); Ghidra only from the official GitHub release, SHA-256 verified + recorded; REA runs with GitHub credential material absent from its environment; REA provenance (repo, version, commit) recorded with each analysis run; residual same-OS-user risk documented | plan-05 entry | recorded (ROADMAP G4-3); enforce at plan-05 |
| G4-4 | RT | Circumvention bans: NO unpacking/deobfuscation of packed 3.17 `TeraCopy.exe` beyond "packed, low yield"; bootstrapper analysis excludes any description of the content-stream protection mechanism; both join the findings-gate contamination check | plan-05 entry | recorded (ROADMAP G4-4); audit at S10 exit |
| G4-5 | ST | Adoption discipline: ADOPT verdicts with performance expected-effects must name a sandbox-reproducible in-S11 benchmark, else DEFER; C4 defers explicitly | findings gate | recorded (ROADMAP G4-5); enforce at findings gate |
| G4-6 | ST | Session-scope boundary: pipeline = S10 plan-05 → findings gate → S11-if-adopted → release-readiness gate → release ONLY; post-1.2.1 candidates stay unscheduled this session | gate time | **applied** (ROADMAP G4-6 + ADR-0004 §3) |
| G4-7 | ST | Concurrency: max ONE native engine process; Ghidra heap ≤ 2 GB; probe records engine footprint + REA runtime prerequisites (LLM-API-key need → owner-input dependency → degradation); native analysis before any S11 cargo builds | plan-05 entry | recorded (ROADMAP G4-7); enforce at plan-05 |
| G4-8 | ST | Yield ranking: TeraCopy.dll first; service low; hash DLLs / Context.dll / bootstrapper near-zero (attempt only if engine work completes early); [R] facts enter findings only where they speak to C1–C8 or §4 open questions | plan-05 entry | recorded (ROADMAP G4-8); enforce at plan-05 |
| G4-9 | AU + RT | CLEANROOM second-amendment content spec (amend the Track B bullet itself; name REA/Ghidra decompilation of the 3.17 binaries in the project's private dev sandbox post-1.2.1; replace the deeper-private-analysis sentence so [A]/[B]/[R] is the boundary; no "owner-directed hardware" phrasing; FIRST commit of plan-05) | plan-05 first commit | recorded (ROADMAP G4-9); verify by commit order at findings gate |
| G4-10 | AU | Environmental notes: rustup background install failed (0-byte log) — re-issued detached; Rust needed only for S11, re-verify before Rust-consuming stages; findings rows cite `ext-3.17/payload-msi/` consistently | gate time | **applied** (ROADMAP G4-10 + ADR-0004 Gate-4 outcome; rustup re-issued detached, status check before S11) |

Also applied at gate time per RT-6/RT-7/RT-8/ST-1/ST-6/AU-2 wording: venue
scope-note (decompilation exceeds Gate-3-disclosed Track B scope; authorized
only by A1 + Gate 4), blow-out rule (partial results + findings gate still
runs + third-execution-plan ban; time-box counts execution plans, not
wall-clock), honest [R] source-set labeling ("record bounds EXTENDED", not
"unchanged"), OpenJDK wording ("present, though not recorded in the Gate-3
inventory"), and this record itself establishes that plan-05 begins only
after the gate record was written (the session directive does not override
WORKFLOW §2).

**Auditor tool inventory delta (durable record, 2026-11-27)**: node v24.22.3
+ npm 11.19.1 present; OpenJDK 21.0.13 present (not in the Gate-3
inventory); Ghidra absent (rootless install unproven — plan-05 probes
first); objdump 2.44 present; no Android SDK; rustup minimal install
re-issued detached after a silent background failure (Rust required only
for S11). Environmental limits are documented-and-planned (WORKFLOW §2:
Minor notes, not blockers).
