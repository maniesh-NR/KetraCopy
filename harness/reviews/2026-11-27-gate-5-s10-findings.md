# Gate 5 — S10 findings gate (TeraCopy reference study exit)

- **Date / time (UTC)**: 2026-11-27 ~12:15
- **Stage under review**: S10 exit — the findings record
  (`docs/research/teracopy-findings.md` §3a [R] facts + candidate map
  C1–C9, `docs/research/teracopy-reference-study.md` §3/§5, plan-05 steps
  3–6) and the per-candidate/​schedule-or-bury decisions. The findings were
  UNCOMMITTED at review time (planned sequence: gate precedes the plan-end
  backup; CLEANROOM second amendment was committed first as `ea2e4f3`
  before any REA execution — G4-9 commit order verified by Red Team and
  Auditor).
- **Trigger**: WORKFLOW §2 + charter Exit criteria + plan-05 step 7.
- **Inputs**: repo (HEAD `ea2e4f3` + working tree), Gate-4 record
  (conditions G4-1..G4-10), the raw evidence outside the repo
  (`research/rea-work/` — 7,917 whole-DLL pseudocode files, run journals,
  checkpoints; `research/teracopy/` vendor binaries), live sandbox probes.
  Reviewers ran stateless, in parallel, without visibility into each other
  (independence rule).

## Verdicts (recorded independently, before any cross-reading)

### Reviewer 1 — Red Team (contamination & compliance)
- Verdict: **PROCEED-WITH-CONDITIONS** — Confidence: high
- Findings:
  - [Major] Committed tool docstrings (`scripts/research/ai_content_deobf.py`,
    `ai_head_deobf.py`) published an unverified content-stream-protection
    model ("content streams XOR-FF… layout verified"), contradicting the
    study's verified record (decode FAILED both polarities; protection NOT
    circumvented) and describing protection-layout mechanics — the class
    G4-4 bars. Escalation clause: if any evidence showed the content
    streams actually extract, the study's "not circumvented" record would
    be false → BLOCK at a fresh round (Auditor's on-disk evidence shows
    the opposite: only a 0-byte "Portable" marker ever extracted — record
    honest).
  - [Minor] [R-5] binary-layout address ranges outside the [R] schema
    (drop the parenthetical ranges, keep region attribution).
  - [Minor] §3a target hash truncated; add the full SHA-256 + extraction
    tree; optionally denylist the engine-DLL hash in backup.sh.
  - [Minor] ROADMAP §A1 still said "owner-directed hardware" for the
    sandbox (G4-9 phrasing ban) — sync wording.
  - [Minor] C9 existed beyond the plan's "C1–C8" wording — the gate must
    adjudicate C9 explicitly (done: see Strategist verdicts).
  - Clean: tree contamination check (all 24 commits + working tree) — no
    vendor binaries/assets/raw traces/decompiler output anywhere; no
    REA-derived content in any commit before `ea2e4f3`; [R-1]..[R-5]
    schema-compliant ("the least-code-shaped facts possible"); guard
    layers 1+2 standing; CLEANROOM honest; provenance complete.

### Reviewer 2 — Auditor (independent re-verification)
- Verdict: **PROCEED-WITH-CONDITIONS** — Confidence: high
- All material claims re-verified TRUE against the raw artifacts (claim
  table in the review output: [R-1] TRUE / [R-2] TRUE / [R-3] TRUE /
  [R-4] TRUE exact delay-import list / provenance TRUE — REA pinned
  `--save-exact --ignore-scripts` (npm log line verified), tarball sha1
  recomputed, Ghidra zip hash+size, JDK checksum, target DLL full SHA-256,
  7,917/4,863 file counts, journal 8,138 selected / 7,917 written / 221
  external / 0 failed; G4-9 commit order TRUE; time-box TRUE; G4-3 tool
  trust TRUE; tree contamination TRUE).
- Findings:
  - [Minor] [R-5]'s second clause literally false as worded: an
    engine-region lock-backoff helper (`FUN_0054e870` region) calls the
    Sleep wrapper (Sleep(1)/Sleep(0) pacing for a contended critical
    section) — not transfer pacing; reword (conclusion stands).
  - [Minor] G4-10's "§2 cites one tree consistently — applied" overstated
    (§2 mixed the two same-era trees: TeraCopy.dll/Context.dll rows from
    ext-current, others from ext-3.17). Reconcile §2 to
    `ext-3.17/payload-msi/` or re-scope the note.
  - [Minor-observation] "official GitHub release" and "scrubbed
    environment" are process-level claims recorded per G4-3 method —
    accepted.

### Reviewer 3 — Strategist (verdicts & scheduling)
- Verdict: **PROCEED** — Confidence: high
- Per-candidate verdicts (binding, G4-5 discipline applied):
  - **C1 SIMD hash fast paths — DEFER** (profile-first precondition:
    extend `ketra bench` with a SHA-256 read pass; adopt only if the hash
    path measurably caps the pipeline — hash-path MiB/s < write-path
    MiB/s, or hash CPU share > ~25–30% of copy wall-time; if adopted,
    benchmark `ketra bench --size 1G` A/B + digest-equivalence vectors;
    expected 2–5× hash-path throughput on SHA-NI/AVX2; effort medium).
  - **C2 VSS/locked-file service — ADOPT record-only** (vendor's own 4.x
    removal validates our `--wait-lock` retry approach; no code change).
  - **C3 manual sync I/O design class — ADOPT record-only** ([B]+[R-1]
    confirmation; no change).
  - **C4 Windows overlapped pipeline — DEFER explicitly** (Track-A/owner-
    rig dependent; re-adjudicate when owner data arrives).
  - **C5 Win11 packaged menus — DEFER** (candidates list).
  - **C6 aarch64-pc-windows-msvc CI target — DEFER** (candidates list).
  - **C7 unpacked hash-published distribution — ADOPT record-only**
    (counter-policy validated; no change).
  - **C8 i18n — DEFER** (corroborates existing candidate).
  - **C9 no per-file flush — ADOPT record-only** (validates our
    no-per-file-fsync default; no change).
- **S11: BURIED** — no implementation-grade adopt (every candidate is a
  record, a defer, or nothing); the study's central [R-3] finding deflates
  the transfer-machinery questions (driver in the packed GUI — static
  surface exhausted); C1 fails the evidence bar honestly (no bottleneck
  measurement; default verify doesn't hash; the existing bench shows the
  fast hash path already outruns the write path; vendor comparison not
  like-for-like); and the sandbox has NO Rust toolchain (verified — a
  scheduled S11 could not build/test/benchmark).
- **S10 exit wording**: "done 2026-11-27 — Track-A data still welcome
  (owner kit standing)" — done, NOT blocked (both execution plans
  consumed; unobtainable surfaces are documented boundaries, not
  blockers; the blow-out rule was honored).
- **Session pipeline**: short-circuits at this gate per G4-6 — no S11,
  and no release leg (S10 was research-only; zero product-code delta
  since v1.2.1; v1.2.1 remains current). The gate record must state this
  explicitly so the session does not invent a no-op release round.
- Findings: [Major] G4-10's rustup status is dead (toolchain absent —
  re-record honestly); [Minor] C1–C9 count lag in ROADMAP/plan-05
  wording; [Minor] vacuous release leg stated; [Minor] evidence pointer:
  the C1 instrument already exists (`bench.rs` reads through the hash
  path; SHA-256 pass is a ~10-line extension).

## Consensus determination

- BLOCK count: **0** (rule: gate passes only with zero BLOCK).
- Outcome: **PASSED (round 1)** — S10 exits per the Strategist's verdict
  set; **S11 is not scheduled** (buried; reactivation triggers recorded in
  ROADMAP's candidates list); the session pipeline short-circuits with no
  release round (zero product-code delta since v1.2.1).

## Conditions & resolution tracking (all applied at/with the plan-end backup)

| # | From | Condition | Status |
|---|---|---|---|
| G5-R1 | RT (Major) | Rewrite the two `scripts/research/` probe-tool docstrings to the verified outcome (model hypotheses; content-stream decode failed both polarities; protection NOT circumvented; head-only model verified at container level) + acknowledge the committed model-probe tooling in findings §5 | **applied** (both docstrings rewritten; §5 tightened) |
| G5-A1 | AU | Reword [R-5] second clause (lock-backoff helper nuance; conclusion stands) + drop out-of-schema address ranges | **applied** |
| G5-A2 | AU | Reconcile findings §2 byte rows to the `ext-3.17/payload-msi/` tree (+ tree note) | **applied** (TeraCopy.dll 1,869,536; Context.dll 1,755,880; note added) |
| G5-R2 | RT | Full target SHA-256 + extraction tree recorded in §3a | **applied** (`ecf59324cad39489c610b3c9923032e6a9a2e097e6f7109dde6683809d9072b8`) |
| G5-R3 | RT | ROADMAP §A1 phrasing sync (no "owner-directed hardware" for the sandbox) | **applied** |
| G5-R4 | RT | C9 explicitly adjudicated | **applied** (ADOPT record-only, above) |
| G5-S1 | ST (Major) | Re-record the Rust toolchain status honestly (absent; both background installs died) | **applied** (ROADMAP G4-10 status update + history + MEMORY) |
| G5-S2 | ST | Gate record + docs state C1–C9 and the vacuous release leg explicitly | **applied** (this record; ROADMAP history) |
| G5-opt | RT | Denylist the engine-DLL hash in backup.sh | **not applied** (optional; extracted payload DLLs are already covered by extension/magic layers — noted for a future housekeeping pass) |

**Durable environment note (Gate 5)**: the sandbox kills background
processes between tool calls — both detached rustup installs died
silently. Rust toolchain is ABSENT as of this gate; reinstall in the
FOREGROUND (MEMORY.md bootstrap) before any Rust-consuming stage. REA
toolchain (node/npm), OpenJDK 21 + 25, Ghidra 12.2 remain available under
`research/rea-work/` (outside the repo). No Android SDK; no sudo.
