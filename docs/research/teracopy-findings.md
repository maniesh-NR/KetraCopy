# TeraCopy reference study — findings & optimization-candidate mapping

> **Scope header — what this is / is not.** Functional findings from the
> S10 TeraCopy reference study (charter: `harness/state/ROADMAP.md` §S10;
> ADR-0003; Gate 3 record
> `harness/reviews/2026-11-13-gate-3-s10-charter.md`). Only functional
> interface facts and behavioral observations appear here, each with a
> provenance tag (**[A]** behavioral trace / **[B]** static inventory —
> see `teracopy-reference-study.md` for methodology, acquisition and the
> Track-A kit). No vendor code, strings, resources or binaries are
> reproduced. Candidate rows become adoptable ONLY after the findings
> gate issues per-candidate verdicts (S10 plan 2).

## 1. Version identification [B]

- TeraCopy 3.17: acquired from the vendor CDN; embedded manifest
  `ProductVersion=3.17`; payload built 2023-11/12-2023.
- TeraCopy 4.0.5: byte-identical to the vendor's current release
  (`teracopy.exe`); embedded manifest `ProductVersion=4.0.5`; payload
  built 2026-10-01. The 3.17↔4.0.5 pair spans the vendor's 4.x rewrite.

## 2. Payload inventories (names / sizes / dates) [B]

**3.17** (FILES.7z: 122 files, 50 folders, 19,111,918 bytes unpacked,
dated 2023-12-03; on-disk sizes below from the `ext-3.17/payload-msi/`
extraction tree — the two same-era trees differ by ~8 bytes per file,
MSI-embedding variance; the decompiled engine DLL of §3a is pinned by
full SHA-256) — root = 64-bit binaries plus a `32-bit/` mirror:

| File | Bytes (x64) | Notes [B] |
|---|---|---|
| TeraCopy.exe | 4,825,824 | GUI main; packed (see §3) |
| TeraCopy.dll | 1,869,536 | engine/COM server (see §3) |
| Context.dll | 1,755,880 | shell context-menu COM server |
| TeraCopyService.exe | 317,672 | elevation service (VSS + overlapped I/O imports) |
| updater.exe | 1,213,664 | auto-updater |
| Blake3.dll | 162,816 | streaming BLAKE3 (Blake3Init/Update/Reset/Finalize/Free) |
| xxHashAVX2.dll | 287,464 | XXH32_* + XXH3_128bits_* exports |
| xxHashSSE2.dll | 299,744 | XXH32_* + XXH3_128bits_* exports |
| App/Locale/*.po | 135 locale rows | Gettext-based localization |
| AppDataFolder/TeraCopy/Scripts | 3 files | PowerShell user scripts (IFTTT/Ntfy notifications, eject) |

**4.0.5** (FILES.7z: 126 files, 53 folders, 26,444,636 bytes unpacked,
dated 2026-10-01) — reorganized into `x86/`, `x64/`, `ARM64X/` trees
plus a legacy `32-bit/` alias tree:

| File | Bytes (x64) | Delta vs 3.17 [B] |
|---|---|---|
| TeraCopy.exe | 6,115,648 | grew +27% (4.83 MB → 6.12 MB) |
| TeraCopy.dll | 261,440 | **shrank −86%** (1.87 MB → 0.26 MB); also built for x86 (1,197,376) and ARM64X (451,392) |
| Context.dll | 205,120 | **shrank −88%** (1.76 MB → 0.21 MB); x86 1,098,560; ARM64X 381,248 |
| TeraCopyService.exe | — | **removed** (no service in 4.0.5) |
| updater.exe | 2,057,024 | grew +69% |
| Blake3.dll | 174,400 | still shipped (x86 build 102,208) |
| xxHashAVX2.dll / xxHashSSE2.dll | 287,552 / 299,840 | still shipped (rebuilt ~88 bytes apart from 3.17's) |
| TeraCopy.appx | 429,534 | **new** — packaged-companion artifact (Win11 context-menu packaging support) |
| ARM64X tree | — | **new** — ARM64/ARM64X support |

## 3. PE inventory — 3.17 (via the vendor's MSI channel) [B]

- **TeraCopy.exe** (x64, GUI, 2023-12-03): **packed** — unnamed sections,
  one-symbol-per-DLL import stubs (shell32, kernel32, advapi32, user32),
  real imports resolved at runtime. Exported symbols include
  `__dbk_fcall_wrapper`/`dbkFCallWrapperAddr` — markers of an
  Embarcadero **Delphi** toolchain. Consequence: the main GUI binary
  resists static import analysis (functional fact about the vendor's
  packaging, not a study target).
- **TeraCopy.dll** (x64, 2023-11-13): Delphi-style section set
  (.text 1452K, .idata, .didata delay-imports, .edata). kernel32 imports
  (98 symbols) include `ReadFile`, `WriteFile`, `SetFilePointer`,
  `SetEndOfFile`, `CreateFileW` — and **no** `CopyFileEx*`/`MoveFileEx*`,
  **no** `CreateIoCompletionPort`/`GetQueuedCompletionStatus`, **no**
  `ReadFileEx`/`WriteFileEx`. The 3.17 engine therefore runs **manual,
  synchronous read/write loops with explicit seeking** — the same design
  class as KetraCopy's pipeline, not an OS-copy shortcut.
- **Context.dll** (x64, 2023-09-04): shell COM server
  (DllCanUnloadNow/DllGetClassObject/DllRegisterServer/
  DllUnregisterServer); kernel32 imports include ReadFile/WriteFile/
  MoveFileW — the shell hook itself performs I/O.
- **TeraCopyService.exe** (x64, 2023-06-29): kernel32 imports include
  `GetOverlappedResult`, `CancelIo`, `GetFileSizeEx`; imports
  `vssapi.dll` — **VSS shadow-copy + overlapped I/O** in the elevation
  service (locked-file copying in 3.17 ran through this service).
- **Blake3.dll / xxHashAVX2.dll / xxHashSSE2.dll**: clean streaming
  hash-library APIs (`Blake3Init/Update/Finalize`; `XXH32_*`;
  `XXH3_128bits_*`).
- **No CNG/BCrypt/Crypt* imports** in any shipped 3.17 binary — hashing
  is entirely in the vendor's own SIMD libraries / in-process code.

**4.0.5 PE inventory: pending** — its payload binaries sit behind the
bootstrapper's content-stream protection (not circumvented — see
`teracopy-reference-study.md` §2); obtainable via the charter's
degradation path (owner-rig export, study §4.1) or already covered by
Track A behavior runs. The [B] size deltas (§2) already evidence a
significant engine/UI re-architecture in 4.x.

## 3a. REA decompilation facts — 3.17 engine DLL [R]

Analysis runs (provenance): REA 6.10.1 (npm `rea-agents`, tarball
sha1 d3420a6c…, `--ignore-scripts` install, credentials-scrubbed
environment) driving **Ghidra 12.2** (official GitHub release
`ghidra_12.2_PUBLIC_20261016.zip`, size 569,712,708 bytes, SHA-256
`2c2cd776db3c1f6a097ba418922378ac3649cadd5e844a6f5f088ae628a7be67`;
upstream publishes no separate checksum asset — source URL + size +
recorded hash), on **TeraCopy.dll 3.17 x64** (SHA-256 `ecf59324…`,
from the vendor MSI channel; engine-region pseudocode dump first,
then a whole-DLL pass: 7,917 of 8,138 functions decompiled, 0
failures, 221 external thunks), executed 2026-11-27 in the project's
private development sandbox under Gate-4 conditions G4-1..G4-10.
Analyzed target: `ext-3.17/payload-msi/TeraCopy.dll` (full SHA-256
`ecf59324cad39489c610b3c9923032e6a9a2e097e6f7109dde6683809d9072b8`).
Raw output stays outside the repo (`research/rea-work/`); all facts
below are within the G4-2 [R] schema (numeric constants with units,
OS API names, algorithm-class names, absence facts, architecture
attribution).

- **[R-1] Synchronous I/O wrapper layer.** The engine DLL's file
  read and write paths are thin wrapper functions in which the Win32
  `ReadFile`/`WriteFile` calls pass a NULL overlapped pointer —
  synchronous mode, one outstanding request per call. The wrappers are
  class-vtable-dispatched (interface-style indirection), and return
  byte counts with a −1 sentinel on failure. No `CopyFile*`-family
  shortcut is called anywhere in the DLL.
- **[R-2] Absence facts (whole-DLL decompiled inventory).** The engine
  DLL contains: **no hash-algorithm code at all** (no MD5, SHA-1,
  SHA-256, CRC32, BLAKE or xxHash constants anywhere in 7,917
  decompiled functions); **no `FlushFileBuffers` call** (no explicit
  per-file flush); **no I/O-completion-port APIs**; no
  `ReadFileEx`/`WriteFileEx`; no `DeviceIoControl` (no sparse/zero-data
  or trim control path); no `CopyFile*`.
- **[R-3] Architecture attribution (the study's central [R] finding).**
  The 3.17 engine DLL (COM server + stream classes) contains the I/O
  wrapper layer only — **the transfer driver loop (copy buffering,
  hash verification, throttle pacing) is not present in the DLL**. It
  executes in the packed GUI process, which this study does not unpack
  (Gate-4 G4-4 ban). Consequently the 3.17 copy-buffer size, queue
  depth, verification timing and throttle mechanism are not observable
  in the analyzable static surface.
- **[R-4] Delay-import table.** The engine DLL's delay imports are
  OS/RTL only (kernel32, user32, advapi32, shell32, DWMAPI, WinRT,
  shcore) — the shipped hash DLLs (`Blake3.dll`, `xxHashAVX2.dll`,
  `xxHashSSE2.dll`) are neither imported nor delay-imported by the
  engine DLL, consistent with R-3 (hash execution in the GUI process,
  where the SIMD DLLs' clean streaming APIs are consumed).
- **[R-5] Throttle absence in the DLL.** Every *direct* `Sleep` call
  site in the DLL lies in the low-address Delphi RTL region or its thin
  wrapper range; the only engine-region use of that wrapper is a
  lock-backoff helper (sleep/yield pacing for a contended critical
  section) — not transfer pacing. No transfer-throttle mechanism is
  implemented in the DLL (consistent with R-3).

Per G4-8 yield ranking, the near-zero targets were skipped after the
engine conclusion: `Context.dll` (shell glue), the hash DLLs (public
algorithms; consumption site is the packed GUI), the 4.0.5
bootstrapper (installer stub — zero bearing on transfer/verification),
and `TeraCopyService.exe` (its role is already characterized by [B]
import facts: VSS + overlapped I/O; C2 leans against adopting its
approach). The packed 3.17 GUI exe was not unpacked (G4-4).

## 4. Optimization-candidate mapping

Per-candidate verdicts are issued by the **S10 findings gate (plan 2)**
— adopt (→ S11 row: expected effect + benchmark + effort) / defer / reject.
"Measured delta" columns fill from Track-A data (or stay N/A if the owner
provides none).

| # | Observation (provenance) | KetraCopy v1.2.1 today | Candidate change | Measured delta (Track A) | Expected effect | Risk / effort | Gate verdict |
|---|---|---|---|---|---|---|---|
| C1 | Vendor ships CPU-dispatched SIMD hash libraries (XXH3-128 AVX2 + SSE2, BLAKE3) [B]; [R-2]+[R-4]: the engine DLL itself contains NO hash code and no hash-DLL imports — hash execution lives in the GUI process | Portable std-only SHA-256/XXH64/CRC32C; no CPU-feature specialization | Optional SIMD fast paths for the inline-verify hash (core::arch intrinsics, no new deps, runtime CPU dispatch; keep portable fallback) | TBD — scenario 1/9 hash-throughput share | Lower verify CPU overhead on fast NVMe where disk speed ≥ hash speed; small-file storms benefit most | Unsafe-code review burden; MSRV discipline; medium effort | **DEFER** (Gate 5): profile-first — extend `ketra bench` with a SHA-256 read pass; adopt only if the hash path measurably caps the pipeline (hash-path MiB/s < write-path MiB/s, or hash CPU share > ~25-30% of copy wall-time) |
| C2 | 3.17 used a VSS+overlapped elevation service for locked files; **4.0.5 removed it** [B] | `--wait-lock` sharing-violation retries | None (keep retry approach); record vendor's own 4.x removal as evidence against the complexity | TBD — scenario 8 | — | — | **ADOPT record-only** (Gate 5): validates our simpler retry approach; no code change |
| C3 | 3.17 engine = manual synchronous ReadFile/WriteFile loops; no CopyFileEx shortcut [B]; [R-1] strengthens: the decompiled DLL I/O wrappers are explicitly synchronous-mode (NULL overlapped pointer), vtable-dispatched | 3-phase pipeline, manual chunked I/O — same class | Confirmation only (no change) | TBD — scenario 1 | validates current design | — | **ADOPT record-only** (Gate 5): design-class confirmation; no code change |
| C4 | 4.x async/queue-depth structure unknown; service removal implies engine I/O rework [B→A]; [R-3]: in 3.17 the driver loop is NOT in the engine DLL (it is in the packed GUI) — driver-side queue depth unobservable statically, DLL layer is synchronous | Windows path uses the same chunked engine as Linux | IF Track A shows 4.0.5 with deeper queue depth at equal throughput: deepen the Windows overlapped pipeline in `platform/windows.rs` | TBD — scenarios 1/2/6 | Possible large-file throughput ↑ on NVMe; risks Win7 regression | High effort; needs A/B evidence first | **DEFER** (Gate 5, explicit per G4-5): Track-A/owner-rig dependent; re-adjudicate when owner data arrives |
| C5 | 4.0.5 slimmed Context.dll to 205 KB (x64) + ships a packaged-companion `.appx` [B] | Registry-based menus + Inno Setup scripts (`integrations/`, `packaging/`) | Note for a future integration stage (Win11 packaged menus); not a perf item | n/a | — | — | **DEFER** (Gate 5): to the post-1.2.1 candidates list |
| C6 | 4.0.5 adds ARM64/ARM64X trees [B] | Win x86/x64 only (Win7+) | Portability roadmap note: aarch64-pc-windows-msvc CI target | n/a | — | — | **DEFER** (Gate 5): to the post-1.2.1 candidates list |
| C7 | Vendor packs its GUI exe (anti-tamper) [B] | Unpacked release binaries + all-asset SHA-256 table | None (our hash-published, CI-built distribution is the release policy) | n/a | — | — | **ADOPT record-only** (Gate 5): our counter-policy stands |
| C8 | Gettext `.po` localization, 135 locale rows in both versions [B] | English-only UI/CLI | Confirms the existing i18n roadmap candidate; no new action | n/a | — | — | **DEFER** (Gate 5): corroborates the existing i18n candidate |
| C9 | 3.17 engine DLL issues NO explicit per-file flush (no `FlushFileBuffers` call anywhere in the decompiled DLL) [R-2] | Journal batching (32 MiB) + tunable sync policy; no per-file fsync on the hot data path | Record-only: validates our no-per-file-fsync default (flush discipline left to the OS write-back and explicit sync points) | n/a (Track A scenario 2 optional) | — | — | **ADOPT record-only** (Gate 5): consistent with our 1.2.1 durability invariant (sync before journal records) |

**Highest-yield open questions for Track A** (in priority order):

1. 4.0.5 I/O structure vs 3.17 — overlapped/queue depth (scenarios 1, 2, 6):
   the 4.x rewrite is publicly undocumented; C4 hinges on it.
2. Many-small-files scheduling — TeraCopy's historical headline strength
   vs our pipeline (scenario 2).
3. Per-media chunk/request-size adaptation — ours is fixed 1 MiB
   default; detect whether the vendor adapts to slow media (scenario 6).
4. Verification timing — inline single-pass (our design) vs post-copy
   second pass (scenario 3); likely confirms our approach is superior as
   documented justification.

## 5. Study boundaries observed

- No circumvention occurred at any point: the bootstrapper content-stream
  protection was mapped at the container level only (§2 of the study doc)
  and NOT circumvented; the committed probe tooling (`scripts/research/`
  `ai_content_deobf.py`, `ai_head_deobf.py`) records the model hypotheses
  and their failed outcome, and their docstrings state the verified result;
  the packed 3.17 GUI exe was NOT unpacked or de-obfuscated (Gate-4 G4-4);
  3.17's payload binaries were obtained only through the vendor's own
  public MSI channel; 4.0.5's payload binaries remain unobtained
  (owner-rig export path, study §4.1).
- The REA/Ghidra decompilation runs (§3a) executed in the project's private
  development sandbox on the vendor MSI-channel binaries; raw pseudocode
  and all engine output live outside the repo (`research/rea-work/`);
  only schema-compliant functional facts ([R-1]..[R-5]) entered this
  document. No decompiled code, pseudocode listings, identifier names,
  control-flow sequences, or field-by-field layouts are recorded here.
- Per G4-8 yield ranking, the near-zero targets (Context.dll, hash DLLs,
  4.0.5 bootstrapper, TeraCopyService.exe decompilation) were skipped
  with reasoning recorded in §3a; the engine conclusion (R-3) made them
  immaterial to the transfer/verification questions.
- No vendor code, strings (beyond functional version/manifest numbers),
  resources, or binaries entered this repository.
- Vendor artifacts live outside the repo; their SHA-256 hashes are
  denylisted in the backup guard.
