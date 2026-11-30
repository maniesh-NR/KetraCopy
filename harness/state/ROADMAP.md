# KetraCopy — Roadmap & Gate Status

> Single source of truth for stage progress. Every stage transition
> requires a PASSED adversarial gate (`WORKFLOW.md` §2); gate records live
> in `../reviews/`.

| # | Stage | Status | Gate |
|---|---|---|---|
| S0 | 1.0.0 — core engine, CLI, MD3 GUI, packaging assets | done 2026-11-02 | pre-workflow |
| S1 | 1.1.0 — LAN transfer, clipboard engine, OS shell integration, Android track, GUI rebuild | done 2026-11-05 | pre-workflow |
| S2 | 1.1.1 — interop test campaign (106 checks) + fix sweep | done 2026-11-05 | pre-workflow |
| S3 | 1.2.0 — performance / stability / memory optimization pass | done 2026-11-05 | pre-workflow |
| S4 | Harness workflow + GitHub backup infrastructure (owner mandate 2026-11-13) | done 2026-11-13 | n/a (this stage IS the workflow) |
| S5 | Full re-verification of 1.2.0 — evidence pack (unit / integration / interop / bench / cross-checks) | done 2026-11-13 — findings handed to Gate 1: macOS-GUI objc2 break on modern rustc + packaging nits (`../evidence/2026-11-13-S5/README.md`) | — |
| S6 | **Gate 1** — adversarial consensus: work-so-far + roadmap | round 1 FAILED (Red Team BLOCK); **round 2 PASSED 2026-11-13** (`../reviews/2026-11-13-gate-1-round-2-and-gate-2.md`) | done |
| S7 | Address Gate-1 findings; rebuild release artifacts + hash baseline | done 2026-11-13 — all findings fixed with evidence; **new latent bug found + fixed** (`--conflict overwrite`/GUI overwrite-all EEXIST); version **1.2.1**; Windows+macOS binaries moved to native CI builds (single-producer rule) | done |
| S8 | **Gate 2** — release-readiness consensus | **PASSED 2026-11-13** (combined panel; all conditions applied pre-tag — see the round-2 record) | done |
| S9 | **Release v1.2.1** — tag, GitHub release page with packages for all targets (sandbox Linux/src assets + `release.yml` native Windows/macOS builds), release notes + known limitations + all-asset SHA-256 table, topics | **done 2026-11-13** — release LIVE: 9 assets verified (5 sandbox + 4 CI, all hashed), both CI runs green on the release commit; https://github.com/maniesh-NR/KetraCopy/releases/tag/v1.2.1 | — |
| S10 | **TeraCopy reference study** — owner-directed (2026-11-13) study of the reference product's installers (3.17 + 4.0.5) for local-transfer / verification techniques that can inform a future optimization pass (performance, transfer stability, resource use); amended 2026-11-27 (owner directive: REA tooling) | **done 2026-11-27** — Gate 5 findings (`../reviews/2026-11-27-gate-5-s10-findings.md`): verdicts C1–C9 (C2/C3/C7/C9 record-only validations; C1/C4/C5/C6/C8 deferred to the candidates list with preconditions); **S11 NOT scheduled** (parked — no implementation-grade adopt; reactivation triggers recorded in the candidates list); REA 6.10.1 + Ghidra 12.2 whole-DLL study of the 3.17 engine DLL ([R-1]..[R-5]; central: the transfer driver loop is NOT in the engine DLL — it is in the packed GUI process; hashing, throttle and copy buffering unobservable statically); Track-A owner kit standing — owner-rig data still welcome and would re-open C4/C1; 4.0.5 PE facts still pending the owner-rig export (study §4.1 degradation path, not circumvented) | done — Gate 5 PASSED zero BLOCK (plan-03 + plan-05 = 2 of ≤2 execution plans; time-box met) |

## Scheduled: S10 — TeraCopy reference study (charter)

**Owner directive (2026-11-13, verbatim)**: "Add to roadmap: decompile and
reverse engineer the install files for teracopy 3.17
(https://codesector.com/files/teracopy.exe) and teracopy 4.0.5
(https://codesector.com/files/teracopy4.0.5.exe), to study if there are
any methods for local file transfer and verification that can be
incorporated in to this project to improve performance, stability, and
resource use." Full decision record: `../decisions/ADR-0003`.

**Goal**: extract functional knowledge of the reference product's local
transfer and verification machinery — I/O strategy and request sizes,
buffering, async pipeline, verification timing (inline streaming hash vs
second pass), resume/journal layout, throttle adaptation, memory profile —
and map it to concrete optimization candidates for a **future** stage
(S11, deliberately NOT scheduled; exists only if S10 yields adoptable
findings).

**Method — two tracks**:

- **Track A — dynamic black-box behavioral analysis (primary)**. Install
  each version on the owner's Windows machine (owner-controlled hardware
  ONLY — Gate 3 removed the CI-runner option: no vendor downloads,
  installs or instrumentation in any `.github/workflows` change, no vendor
  material in CI logs/artifacts) and observe via
  OS instrumentation only (Process Monitor / ETW / xperf / API traces):
  I/O request sizes and queue depth, sync vs async I/O, `CopyFileEx`-style
  OS calls vs manual read/write loops, buffer sizes, verification timing,
  resume behavior after interruption, adaptive throttle behavior, working
  set under 1×10 GB and 10 k×1 MB loads, sparse-file handling; compare
  3.17 vs 4.0.5 (the 4.x rewrite is the interesting delta). **Every
  scenario co-instruments KetraCopy v1.2.1 on the same rig** — findings
  carry side-by-side columns and candidates must cite measured deltas,
  not absolute observations (Gate 3: without our own baseline the study
  is unadjudicable).
- **Track B — static inventory (secondary; feasibility pre-flight
  required)**. Unpack the two installers and record **functional
  interface facts only**: payload file inventory (names/sizes/versions),
  PE machine/subsystem/section summary, DLL import lists (API names),
  version resources — no verbatim vendor copyright/trademark strings, no
  UI screenshots or captured imagery, no disassembly, no decompiler
  output, no vendor resources in the repo. Feasibility (Auditor-verified
  2026-11-13): the sandbox has objdump-with-PE + strings but NO
  innoextract/7z/7za/wine and no sudo, so S10's first step is a recorded
  pre-flight — rootless unpacking-tool acquisition (`apt-get download` +
  `dpkg -x`, the documented xkblibs pattern) or explicit degradation to
  objdump PE-header/import facts on binaries exported from the owner's
  Windows rig.

**Clean-room guardrails (binding)**:

1. Vendor installers/binaries live OUTSIDE the repo
   (`/home/z/my-project/research/` in the sandbox), never committed.
2. The repo records functional observations only — behavior notes, API
   names, sizes, timings. No decompiled code, disassembly listings,
   extracted vendor assets, or vendor binaries.
3. Any resulting KetraCopy implementation is written from scratch against
   the functional notes (no translation/adaptation of vendor code).
4. `docs/CLEANROOM.md` is S10's **first deliverable and first commit** —
   before any download, unpacking or trace capture. It time-scopes the
   current absolute claims to ≤ v1.2.1, discloses the two-track
   methodology (incl. Track B installer unpacking / PE / import analysis),
   and states the boundary for any deeper private analysis (per guardrail
   6). Verified by commit order at the findings gate.
5. Trademark hygiene preserved (no affiliation; no vendor text).
6. **Provenance labels**: every findings entry is tagged [A] (trace-
   derived, citing the observing instrumentation) or [B]
   (inventory-derived); facts not attributable to A or B are excluded
   from the repo AND from informing any KetraCopy implementation. If the
   owner performs deeper private analysis, the CLEANROOM amendment
   discloses it and its output is barred from implementation.
7. **Mechanical backstop** (implemented 2026-11-13 at Gate 3): raw trace
   formats and research dirs are gitignored (layer 1); the backup
   pre-flight aborts on staged files with executable/OLE magic bytes or
   denylisted extensions (layer 2, tested both ways); the two installer
   SHA-256 hashes join the denylist at first acquisition. Pure-discipline
   control is not enough — this repo's own history proves it.

**Deliverables**: `docs/research/teracopy-reference-study.md` (methodology,
acquisition hashes, Track-A instrumentation checklist),
`docs/research/teracopy-findings.md` (side-by-side observations: TeraCopy
vs co-instrumented KetraCopy v1.2.1; findings → candidate → measured
delta → expected effect → risk), the CLEANROOM.md amendment, and a fresh
gate record on the findings. Every `docs/research/*` file opens with a
scope-and-disclaimer header (what this is / is not: no circumvention, no
vendor assets).

**Entry**: Gate 3 PASSED 2026-11-13 (zero BLOCK; record:
`../reviews/2026-11-13-gate-3-s10-charter.md`) — the conditions table
there is binding; items marked "at S10 start" must be resolved before
the first research commit. **Exit**: the findings gate issues explicit
per-candidate verdicts — adopt (→ an S11 row is added to the stage table
with expected effect + benchmark + effort), defer (→ candidates list), or
reject (→ with reason) — and verifies by tree inspection that no vendor
binaries, assets, raw traces or decompiler output exist in any S10
commit. **Time-box**: S10 completes within ≤ 2 execution plans.

### Amendment A1 (2026-11-27) — REA decompilation tooling

**Owner directive (2026-11-27, verbatim)**: "Add to roadmap: use reverse
engineer everything (https://github.com/morluto/rea) to decompile and
reverse engineer the install files for teracopy 3.17
(https://codesector.com/files/teracopy.exe) and teracopy 4.0.5
(https://codesector.com/files/teracopy4.0.5.exe), to study if there are
any methods for local file transfer and verification that can be
incorporated in to this project to improve performance, stability, and
resource use." Session directive (same message, verbatim): "This session:
Implement everything that does not require my input in a single session.
Backup after each stage is complete. Parallelize the workflow across as
many agents as possible."

- **REA** (morluto/rea — "Reverse engineer anything with agents"; npm
  package `rea-agents`) becomes the mandated RE tooling for the static
  track. REA is an agent-facing MCP/CLI orchestrator that drives native
  decompilers (Ghidra / IDA / Hopper / Kuna) behind a uniform interface.
- **Venue**: the sandbox — the owner-directed private dev environment
  (same venue as all S10 static work; vendor binaries stay OUTSIDE the
  repo under `/home/z/my-project/research/`). Gate 3 RT-2 is unchanged:
  no vendor material in any `.github/workflows` change, CI log or
  artifact — CI remains barred from any vendor analysis. **Scope note
  (Gate 4, RT-6)**: decompilation EXCEEDS the Track B scope Gate 3
  disclosed and is authorized only by this amendment (A1) + Gate 4 —
  no future reading may claim Gate 3 pre-approved decompilation.
  Static-analysis venue (sandbox) remains distinct from Track A's
  dynamic-analysis venue (owner's Windows rig).
- **Provenance tag [R]**: facts distilled from REA-assisted decompilation
  carry **[R]** (a sub-class of inventory-derived facts; replaces [B]
  where the decompiler is the source), with the analysis run recorded
  (REA version + engine + target binary + date). The [A]/[B]/[R]
  exclusivity rule of guardrail 6 is otherwise unchanged: facts not
  attributable to a tagged source stay out of the repo AND out of any
  KetraCopy implementation.
- **Repo record bounds (restated for the decompiler path — an honest
  extension, not "unchanged")**: A1 EXTENDS the admissible source set —
  decompiler-distilled internal functional facts become admissible
  under [R] with analysis-run provenance, beyond Gate-3's Track-B
  API-boundary scope (and superseding RT-3's private-analysis bar for
  this channel only). Raw output stays barred. The repo still holds
  functional interface facts only — I/O call structure, buffer sizes,
  queue depth, algorithm choices, verification timing structure,
  resume/journal layout, throttle structure, memory profile. No
  decompiled code, pseudocode listings, decompiler output, vendor
  strings or resources in the repo; raw REA/decompiler output stays
  outside the repo (mechanically enforced: outside-repo location +
  backup pre-flight denylist).
- **Targets (as acquired)**: 3.17 in-hand binaries obtained via the
  vendor's MSI channel — primary: `TeraCopy.dll` (the engine); plus
  `Context.dll`, `TeraCopyService.exe`, `Blake3.dll`, `xxHashAVX2.dll`,
  `xxHashSSE2.dll`; `TeraCopy.exe` is packed (anti-tamper) — low
  expected yield, recorded as such if attempted. 4.0.5: only the
  bootstrapper is in hand — its payload content streams remain
  protected and are **not** circumvented (study doc §2); the owner-rig
  export path (study doc §4.1) remains the only route to 4.0.5 payload
  binaries. REA may analyze the 4.0.5 bootstrapper itself (installer-
  stub functional facts only).
- **Engine feasibility (honest, unproven)**: REA native decompilation
  requires an engine (Ghidra/IDA/Hopper/Kuna). Sandbox has node/npm
  (v24/v11) and — present, though not recorded in the Gate-3 inventory —
  OpenJDK 21; Ghidra headless rootless install is therefore plausible but
  **unproven**. S10 plan 2's first technical step is a recorded REA setup
  probe; if REA (or its engine) cannot run in the sandbox, the plan
  degrades explicitly and records the degradation (objdump-level facts
  only, per the Gate-3 pattern). Degradation is a Minor note (WORKFLOW
  §2), not a gate blocker — but an unrecorded one is a Major finding.
- **CLEANROOM.md second amendment**: discloses REA-assisted decompilation
  in the project's private development sandbox post-1.2.1 (extends the
  §"Post-1.2.1 reference study" disclosure). It must be the **first commit of S10
  plan 2**, before any REA execution — same commit-order discipline as
  Gate 3 RT-1. Verified by commit order at the findings gate.
- **Time-box preserved**: S10 still completes within 2 execution plans —
  plan-03 (done) + plan-05 (REA study + findings gate). This amendment
  (plan-04) is an amendment plan (plan-02 pattern: no study execution),
  not an execution plan. **Blow-out rule (Gate 4, ST-1)**: if REA work
  cannot complete within plan-05, partial results are recorded, the
  findings gate STILL runs on the available [A]/[B]/[R] facts, and a
  third execution plan is FORBIDDEN absent a fresh owner-directed
  amendment at a fresh gate. The time-box counts execution plans, not
  wall-clock — the findings gate may run in a later session without
  breach.

### Gate 4 conditions (binding — full record:
`../reviews/2026-11-27-gate-4-rea-amendment.md`)

Gate 4 PASSED 2026-11-27 (zero BLOCK: RT PROCEED-WITH-CONDITIONS/high,
AU PROCEED/high, ST PROCEED-WITH-CONDITIONS/high). Amendment-scope
conditions applied at gate time; plan-05 entry conditions are binding
before its first REA/npm/Ghidra action:

1. **[G4-1, from RT — applied]** Mechanical guard extended and tested
   both ways: `.gitignore` + `backup.sh` pre-flight now abort on
   `node_modules/`, `.ghidra/`, `.rea/`, `rea-work/`, `*.gpr`,
   `*.rep`, `*.java` (and any path under a `*.rep/` Ghidra project
   dir). REA + engine + transcripts + decompile exports are pinned to
   the outside-repo workdir `/home/z/my-project/research/rea-work/`,
   recorded in plan-05; REA is invoked only with cwd there.
2. **[G4-2, from RT — applies at findings gate]** [R] entry schema:
   allowed = numeric constants with units, OS API names, algorithm-class
   names, timing/size measurements; barred = control-flow sequences,
   field-by-field data-structure layouts, identifier names, magic
   constants beyond stated sizes. The findings gate issues a verdict per
   [R] entry; the Auditor spot-checks ≥2 [R] entries against the
   outside-repo raw decompiler output. Schema-failing facts are excluded
   from the repo AND from implementation (guardrail-6 pattern).
3. **[G4-3, from RT — plan-05 entry]** Tool trust: REA installed at an
   exact pinned version (lockfile or `--ignore-scripts` if tolerated);
   Ghidra only from the official GitHub release with its SHA-256
   verified and recorded; REA executes with GitHub credential material
   absent from its environment; REA provenance (repo, version, commit)
   recorded alongside the analysis-run record. Residual risk (same OS
   user) accepted and documented.
4. **[G4-4, from RT — plan-05 entry]** Circumvention bans: NO
   unpacking/deobfuscation attempt on the packed 3.17 `TeraCopy.exe`
   beyond recording "packed, low yield"; bootstrapper [R] analysis is
   limited to installer-stub setup/I/O behavior and explicitly EXCLUDES
   any description of the content-stream protection mechanism. Both
   join the findings-gate contamination check (RT-6 extension).
5. **[G4-5, from ST — applies at findings gate]** Adoption discipline:
   any ADOPT verdict with a performance expected-effect must name a
   sandbox-reproducible in-S11 benchmark; otherwise the verdict is
   DEFER. C4 defers explicitly (hinges on Track A / owner-rig export).
6. **[G4-6, from ST — applied]** Session-scope boundary: the session
   directive is operationalized as the pipeline S10 plan-05 → findings
   gate → S11-if-adopted → release-readiness gate → release ONLY; the
   post-1.2.1 candidates (HTTPS LAN, APK wiring, Flatpak, i18n) stay
   unscheduled this session.
7. **[G4-7, from ST — plan-05 entry]** Concurrency: max ONE concurrent
   native engine process; Ghidra heap cap ≤ 2 GB; the setup probe
   records the engine's measured footprint AND REA's own runtime
   prerequisites (if REA needs an owner-provided LLM API key, the REA
   track is owner-input-dependent → degradation path triggers).
   Heavy native analysis is sequenced before any S11 cargo builds.
8. **[G4-8, from ST — plan-05 entry]** Yield ranking: `TeraCopy.dll`
   first (only plausible novel [R] yield: buffer-size constants, journal
   on-disk layout, retry/backoff structure, throttle parameters);
   `TeraCopyService.exe` low; hash DLLs / `Context.dll` / bootstrapper
   near-zero (public hash algorithms, shell glue, installer stub) —
   attempted only if the engine work completes early. [R] facts enter
   `docs/research/teracopy-findings.md` ONLY where they speak to C1–C8
   or the §4 open questions — no wholesale decompile-log transcription.
9. **[G4-9, from AU — applied]** CLEANROOM second amendment content
   spec: it must amend the Track B bullet itself (not merely append),
   name REA/Ghidra decompilation of the 3.17 binaries executed in the
   project's private development sandbox post-1.2.1, replace the
   deeper-private-analysis sentence so [A]/[B]/[R] is the disclosed
   boundary, avoid "owner-directed hardware" phrasing for the sandbox,
   and land as plan-05's FIRST commit (commit-order verified at the
   findings gate).
10. **[G4-10, from AU — applied]** Environmental notes recorded: the
    rustup background install failed (0-byte log) and was re-issued
    detached; Rust is needed only for S11, not plan-05 — status to be
    re-verified before any Rust-consuming stage. Findings-doc rows cite
    one extraction tree consistently (`ext-3.17/payload-msi/`) per the
    AU two-tree observation. **Status update (Gate 5, 2026-11-27)**: the
    detached re-issue also died (the sandbox kills background processes
    between calls); the Rust toolchain is currently ABSENT — reinstall
    in the foreground (MEMORY.md bootstrap) before any Rust-consuming
    stage. §2 rows reconciled to the `ext-3.17/payload-msi/` tree at
    Gate 5 (Auditor condition).

## Post-1.2.1 roadmap (candidates, not yet scheduled)

- HTTPS LAN receiver (self-signed certs, strict LocalSend v2 compat) —
  rustls design preserved in `attic/ketra-net`; engine stays std-only via a
  separate `ketra-tls` crate (needs its own adversarial gate).
- Android APK distribution — CI (`.github/workflows/build-apk.yml`) already
  builds it on every push; wire the APK into release assets.
- Flatpak publish (`packaging/flatpak/`).
- Live interop testing against the real LocalSend application.
- GUI/CLI i18n (corroborated by the S10 study: the vendor ships 135
  Gettext locale rows in both 3.17 and 4.0.5 — C8).

### From the S10 findings gate (2026-11-27; `docs/research/teracopy-findings.md` §4)

- **C1 — SIMD hash fast paths** (DEFER, profile-first precondition): with
  a working Rust toolchain, extend `ketra bench` with a SHA-256 read pass;
  adopt only if the hash path measurably caps the pipeline (hash-path
  MiB/s < write-path MiB/s, or hash CPU share > ~25–30% of copy
  wall-time). If adopted: benchmark = `ketra bench --size 1G` A/B
  (portable vs SIMD read-through-hash MiB/s) + digest-equivalence unit
  vectors; expected effect 2–5× hash-path throughput on SHA-NI/AVX2
  CPUs; effort medium (unsafe intrinsics, runtime dispatch, portable
  fallback, per-target cfg, MSRV 1.75 check).
- **C4 — Windows overlapped pipeline deepening** (DEFER, Track-A
  dependent): re-adjudicate only when owner-rig Track-A data or the 4.0.5
  owner-rig export (study §4.1) shows 4.0.5 queue depth at equal
  throughput; benchmark = Windows-rig A/B overlapped vs chunked engine;
  effort high.
- **C5 — Win11 packaged context menus** (DEFER): 4.0.5 ships a
  packaged-companion `.appx` (205 KB Context.dll) — note for a future
  integration stage.
- **C6 — aarch64-pc-windows-msvc CI target** (DEFER): 4.0.5 ships
  ARM64/ARM64X trees; also a cost input for any future C1 SIMD work.

S11 reactivation triggers (recorded at Gate 5): (a) owner delivers
Track-A owner-rig data → re-adjudicate C4 + hash-share + the §4 open
questions at a fresh review; (b) Rust toolchain restored AND the C1
profile-first gate met → C1 becomes a small, well-benchmarked adopt for
a future stage; (c) 4.0.5 owner-rig export → 4.0.5 PE facts may reopen
C4. C2/C3/C7/C9 are record-only validations (closed in the findings
doc; no stage).

## Stage/gate history

- 2026-11-13 — S4 done: harness bootstrapped, clean history (ADR-0002),
  first backup pushed to GitHub. Security: the pre-clean remote history
  (which contained the owner's PAT file) was force-pushed away; remote
  `v1.1.0` tag + release deleted; **PAT rotation advised** (MEMORY.md
  "Security incident").
- 2026-11-13 — S5 done (evidence pack); S6 Gate 1 round 1 FAILED (Red Team
  BLOCK: LAN filename-collision data loss); S7 fixed all findings + a new
  latent bug (`--conflict overwrite` EEXIST); S6/S8 Gate round 2 + Gate 2
  PASSED (zero BLOCK, conditions applied); S9 released v1.2.1 (9 assets,
  all hashed; both CI runs green).
- **2026-11-13 — KetraCopy v1.2.1 is LIVE.** All owner directives through
  this date are complete; the workflow (backups + adversarial gates) is
  standing infrastructure.
- 2026-11-13 — snapshot automation deleted the project `.git` a **2nd**
  time (after backup #6); recovered per MEMORY.md (`b3ef0ed`), including
  the never-pushed ROADMAP S9→done edit. Owner directive received: add the
  TeraCopy reference study to the roadmap → drafted as **S10** (ADR-0003,
  plan 02) and submitted to **Gate 3** for adversarial consensus before
  any execution. **Gate 3 PASSED** (zero BLOCK) → charter hardened.
- 2026-11-13 — **S10 plan 1 executed** (plan 03): CLEANROOM.md disclosure
  amendment landed as S10's first commit (`c138d82`); both target versions
  acquired from the vendor (3.17 via its CDN artifact, 4.0.5 confirmed =
  current release) and verified by embedded manifests; the Advanced
  Installer container mapped head-only XOR obfuscation + protected content
  streams (NOT circumvented — 3.17 binaries obtained via the vendor's own
  MSI channel, 4.0.5 deferred to the owner-rig export); Track B inventories
  + 3.17 PE facts + candidate map C1–C8 in `docs/research/`; six research
  tools in `scripts/research/`; vendor hashes denylisted in backup.sh.
  Awaiting: owner-rig Track-A data (kit in the study doc §4) → S10 plan 2
  (findings gate) schedules or buries S11.
- 2026-11-27 — snapshot automation deleted the project `.git` a **3rd**
  time (after backup #11); recovered identically, tree verified clean ==
  origin/main `c2b84cc` (recovery backup `419e0d5`). Owner directive
  received: use REA (morluto/rea) for the S10 decompilation work →
  drafted as charter **Amendment A1** (ADR-0004, plan-04) and submitted to
  **Gate 4** for adversarial consensus before any REA execution.
  Session directive: implement everything not requiring owner input this
  session, backup after each stage, parallelize agents.
- 2026-11-27 — **Gate 4 PASSED** (zero BLOCK; conditions G4-1..G4-10 —
  mechanical guard extension tested both ways, session-scope pinned to the
  S10→S11-if-adopted→release pipeline, REA tool trust, circumvention
  bans, [R] schema, concurrency bound, yield ranking). **S10 plan 2
  (plan-05) executed**: CLEANROOM second amendment = first commit
  (`ea2e4f3`); REA 6.10.1 + Ghidra 12.2 (official release, hash
  recorded) + Temurin JDK 25 acquired rootless; whole-DLL decompilation
  of the 3.17 engine DLL (7,917 functions, 0 failures); findings
  [R-1]..[R-5] distilled; **Gate 5 (findings) PASSED zero BLOCK** —
  verdicts C1–C9: C2/C3/C7/C9 record-only validations, C1/C4/C5/C6/C8
  deferred with preconditions, **S11 buried** (no implementation-grade
  adopt; reactivation triggers recorded); S10 DONE (2 of ≤2 execution
  plans). Session pipeline short-circuits per G4-6: no S11, no release
  (zero product-code delta since v1.2.1 — v1.2.1 remains current).
  Environment: the Rust toolchain install failed twice (background
  processes are killed between calls) — reinstall in the foreground
  before any Rust-consuming stage. Remaining owner-input-dependent:
  Track-A owner-rig data + the 4.0.5 owner-rig export; PAT rotation
  still advised.
- 2026-11-30 — snapshot automation deleted the project `.git` a **4th**
  time (after backup #14, `a5c7d1f`/`dcc7b04`) — this time WITH TREE
  DAMAGE: the working tree had also been stripped of the S10 governance
  files (ADR-0003/0004, plans 02/03/04, gate-3/4 records, 4 of 6
  research scripts) and of the Gate-3/4 vendor-material guard sections
  in `.gitignore`/`backup.sh`, and held a pre-S10 `docs/CLEANROOM.md`.
  Tree carried ZERO unique content (its only "insertions" were the
  superseded pre-S10 CLEANROOM absolute claims), so recovery = full
  restore from origin/main `dcc7b04` — nothing lost, no product-code
  delta, v1.2.1 remains current. Recovery backup #15 documents it;
  MEMORY.md now mandates tree verification BEFORE `git add -A` in any
  future recovery (a blind add would have committed the damage). The
  remaining owner-input items are unchanged (Track-A rig data, 4.0.5
  owner-rig export, PAT rotation).
