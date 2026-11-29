# Local-first desktop architecture and roadmap

_Last updated: 2026-11-29. The live work board is [Dozu Project #6](https://github.com/orgs/Do-Zu/projects/6); issue bodies are the acceptance criteria source._

## Product and data boundary

- **Windows x64 is v1.** macOS and Linux are later expansion targets.
- Keep the complete existing website and its deployment behavior. Share source and business logic where practical; select explicit website and desktop runtime profiles.
- The desktop is a personal, self-hosted thick client. The installer manages the UI and local services on the user's machine; there is no required central Do-Zu application backend, cloud database, or synchronization service.
- Desktop data, files, progress, settings, and durable jobs live on the user's computer. Use local PostgreSQL and loopback-only service communication. Internet access is optional for real third-party features that need it.
- Create one local owner automatically and unlock built-in features. Desktop sign-in, payment processing/subscriptions, and classroom flows are excluded; applicable local owner/admin tools remain. Website account, billing, and classroom behavior is unchanged.
- Full-app backup/restore is **not a v1 requirement**. Safe upgrades and uninstall Keep/Delete remain required; block an update before changing local data if its preflight or data-preserving migration recovery path is unverified.

## Recommended stack

- **Desktop shell and supervisor:** Electron + TypeScript. It can host the retained web UI and manage Node, PostgreSQL, and Python processes without requiring users to install runtimes. It is the lower-risk fit for the existing Next.js/Express stack; Tauri would add a Rust host rewrite.
- **UI:** existing Next.js application, packaged for Electron and also served to a local browser.
- **API:** existing Express application using explicit local-desktop and website profiles; desktop binds to localhost and owns its service lifecycle.
- **Database and durable jobs:** per-user PostgreSQL plus a PostgreSQL-backed BullMQ provider for desktop. Keep the website's current Redis provider and startup path unchanged.
- **Embedding:** existing FastAPI service and pinned CPU model, bundled and supervised locally.
- **Monorepo tooling:** pnpm workspaces and Turborepo for JavaScript; uv for Python tooling. Keep release resources, checksums, and license records in the repository.

## Runtime flow

The desktop shell starts local services, waits for health checks, then opens the retained UI. A localhost browser uses that same local API. Website hosting remains a separate deployment profile.

```mermaid
flowchart LR
  E[Electron shell and supervisor] --> N[Packaged Next.js UI]
  B[Local browser] --> N
  N -->|localhost| X[Local Express API]
  X --> P[(Per-user PostgreSQL)]
  X --> Q[PostgreSQL-backed BullMQ jobs]
  Q --> P
  X --> F[Local FastAPI embedding service]
  X -. optional internet .-> T[Real third-party APIs]
  W[Website deployment] --> WR[Existing website API, DB and Redis profile]
```

## Delivery sequence

1. **Requirements and baseline:** #2 requirements are recorded; #3 UI/backend/integration audit is complete.
2. **Monorepo foundation:** #5 source import, #6 workspace/build graph, and #7 portable toolchains are complete. Keep the website build/deployment path working.
3. **Local services:** complete the #34 data-path contract and service guards while #38 assembles Windows runtime evidence; then provision per-user PostgreSQL (#29), integrate the Electron data root (#12), and supervise local services/ACLs (#28). Use the ownership split below; all native path, ACL, lifecycle and uninstall requirements remain release gates.
4. **Queue migration:** complete #51 first, then its five consumer tasks. Do not mark them In Progress until their listed prerequisites are ready.
5. **Full app and release:** preserve the page inventory and validate real retained workflows, native Windows installation, upgrades, restart/shutdown and uninstall Keep/Delete. macOS/Linux follow after Windows evidence.

## Data ownership ticket sequence — 2026-11-29

The ownership work is split by the artifact each ticket produces or consumes; no Windows v1 requirement is removed.

- [#34](https://github.com/Do-Zu/dozu/issues/34) produces the root/ownership contract, machine-readable cleanup manifest, and Express/FastAPI path-boundary enforcement.
- [#12](https://github.com/Do-Zu/dozu/issues/12) resolves current-user Local AppData before Electron readiness, sets userData/sessionData, preserves website browser storage, and displays the real data location and usage.
- [#28](https://github.com/Do-Zu/dozu/issues/28) creates the canonical data root, applies/verifies its Windows DACL before child startup, and passes the same root to PostgreSQL, API, embedding, logs, cache, and temp paths.
- [#36](https://github.com/Do-Zu/dozu/issues/36) implements uninstall Keep/Delete by consuming #34's manifest after owned processes stop; v1 has no app-owned backup/restore flow (#35 is deferred).
- [#22](https://github.com/Do-Zu/dozu/issues/22) verifies integrated Windows path, ACL, ownership, upgrade, and uninstall behavior; [#23](https://github.com/Do-Zu/dozu/issues/23) supplies the installer hooks and packaged runtime.


The sequence has separate contract, host, supervisor, cleanup, and packaged-acceptance gates:



```mermaid
flowchart TD
  C["#34: path contract, ownership manifest, API/FastAPI guards"] --> H["#12: resolve Local AppData; set userData/sessionData; show location/size"]
  H --> S["#28: create root and verify Windows DACL before startup; pass one root to services"]
  C --> D["#29: per-user PostgreSQL under the contract root; waits on #34 and #38"]
  D --> S
  C --> U["#36: Keep/Delete consumes manifest; backup/restore deferred"]
  S --> U
  I["#23: Windows installer lifecycle"] --> U
  I --> V["#22: verify native packaged path, ACL, ownership and uninstall gates"]
  U --> V
```

## Windows data-path verification sequence — 2026-11-29

#34 remains In Progress with its acceptance criteria unchecked. The Express change in [draft PR #60](https://github.com/Do-Zu/dozu/pull/60) now checks generated Multer filenames and destinations under the configured desktop data directory before writing. The write is a separate operation, so the path can still change after the check. [Commit `d86292b`](https://github.com/Do-Zu/dozu/commit/d86292b) and the [Windows data ownership plan](https://github.com/Do-Zu/dozu/blob/codex/desktop-implementation-plans/docs/plan/windows-data-ownership.md) record the change. The shared FastAPI upload root is in [draft PR #59](https://github.com/Do-Zu/dozu/pull/59).

The original API guides are present at `apps/api/.github/skills/implement-guideline/SKILL.md` and `apps/api/.github/skills/implement-workflow/SKILL.md`; `apps/api/AGENTS.md` refers to those paths relative to `apps/api`. The earlier 404 came from checking those paths at the repository root, so no guide restoration was needed.

Remaining checks:

1. On real Windows volumes, check ordinary directories, Unicode and space paths, junction/reparse rejection, native query failures, and long paths.
2. Exercise retained Express and FastAPI file operations against owned and outside-root fixtures, and characterize path replacement races.
3. Verify website path/upload regression and run typecheck after the API changes.
4. In packaged Windows 10/11 runs, verify Electron Local AppData, per-user ACL isolation, immutable resources, restart/upgrade preservation, and uninstall Keep/Delete.

Real packaged path, ACL, user-isolation, lifecycle, and race evidence remains with #22/#23 and the implementation owners (#12/#28/#34/#36). Stubbed native responses are helper-branch evidence only. Full-app backup/restore remains deferred beyond v1 in #35.

```mermaid
flowchart LR
  A[Desktop profile and website regression] --> B[Real Windows path and reparse checks]
  B --> C[Express and FastAPI file-operation evidence]
  C --> D[Electron Local AppData and ACL integration]
  D --> E[Packaged upgrade and Keep/Delete evidence]
```

## Issue #30 queue work packages

All six are GitHub **Task** issues with the `task` label, and are in Project #6. They currently wait in Todo for their prerequisites; none is marked active or complete.

| Issue | Work | Priority | Complexity | Depends on |
| --- | --- | --- | --- | --- |
| [#51](https://github.com/Do-Zu/dozu/issues/51) | PostgreSQL BullMQ for desktop; preserve website Redis | P0 | L | #29; #3 complete |
| [#52](https://github.com/Do-Zu/dozu/issues/52) | Generation jobs, results/events, restart recovery | P0 | L | #51; #29; #14 |
| [#53](https://github.com/Do-Zu/dozu/issues/53) | Durable schedule edits; disposable read cache | P1 | M | #51; #29; #14 |
| [#54](https://github.com/Do-Zu/dozu/issues/54) | Atomic, restart-safe feature usage counters | P1 | M | #51; #29; #14 |
| [#55](https://github.com/Do-Zu/dozu/issues/55) | Provider quota windows and cooldowns | P1 | M | #51; #29; #31 |
| [#56](https://github.com/Do-Zu/dozu/issues/56) | Single-host notification presence | P1 | M | #51; #14 |

#30 is the P0/XL aggregate acceptance gate. It closes after all six tasks and website Redis non-regression evidence pass. Current critical blocker: #29 local PostgreSQL; #3 baseline audit is complete.

## How to read the board

- **Task / Ticket:** the GitHub issue type and matching `task` or `ticket` label identify executable work versus a delivery outcome/decision.
- **Status:** `status:waiting` means a planned prerequisite remains; `status:blocked` is for a specific unresolved impediment. Both sit in Todo/Block as configured on Project #6.
- **Priority:** P0 is foundation work that unblocks implementation; P1 is required work after foundations; P2 is required supporting work later; P3 is future or optional scope.
- **Complexity:** S is contained; M is bounded work across several modules; L crosses systems or requires broad/security/native verification; XL is an umbrella that must be split before execution.
- Board fields include Phase, Depends on, and Blocker; assignees are only set when a real person owns the work.

## Windows CRT redistribution gate — 2026-11-29

Issue [#38](https://github.com/Do-Zu/dozu/issues/38) still has an open Windows CRT/loader gate. The candidate inventory in [PR #58](https://github.com/Do-Zu/dozu/blob/ec9f59bda0e9ced986ed73c9c5a3b4471fa58ded/resources/manifests/microsoft-crt-candidate.json) identifies ten x64 DLLs from `Visual Studio 18 Community/VC/Redist/MSVC/14.44.35112/x64/Microsoft.VC143.CRT`. The files report product version `14.44.35211.0`, per-file hashes, and valid Microsoft Authenticode signatures. The manifest is explicitly candidate-only and not redistributed; the target manifest has no release resource manifest or clean-machine results, and the candidate branch has no CRT license-evidence row.

[Microsoft's Visual Studio 2026 distributable-code list](https://learn.microsoft.com/en-us/visualstudio/releases/2026/redistribution) allows users with a validly licensed Visual Studio edition to redistribute unmodified files from `VC\redist`, subject to the applicable license terms, and excludes `debug_nonredist`. [Microsoft's runtime redistribution guidance](https://learn.microsoft.com/en-us/cpp/windows/redistributing-visual-cpp-files?view=msvc-170) limits distribution to licensed Visual Studio users. The candidate directory looks like an eligible source location, but its installed edition's license and file-by-file REDIST basis are not recorded. The manifest is not a legal clearance.

### Selected deployment: central `vc_redist`

The user selected the central Microsoft `vc_redist` installer for Windows x64 and accepts that installation may require UAC/elevation. Bundle the pinned `14.50.35719.0` candidate in NSIS and install it locally during setup when no compatible equal or newer x64 runtime is present. Do not downgrade an equal/newer runtime, silently switch to app-local DLLs if setup is denied, or remove the shared runtime during Do-Zu uninstall.

This is the selected implementation direction, not release clearance. Keep #38 open until the exact licensed Visual Studio REDIST source and file mapping are recorded, production imports are mapped, NSIS version/UAC/error/reboot behavior is verified, and loader resolution is proven on clean Windows 10 22H2 and Windows 11 x64 machines.

```mermaid
flowchart TD
  I[Map staged native imports] --> L{Licensed REDIST source and file mapping verified?}
  L -->|no| H[Hold #38 release gate]
  L -->|yes| D[Detect installed x64 CRT version]
  D -->|equal or newer| P[Continue without downgrade]
  D -->|missing or older| U[Run bundled vc_redist; UAC may be required]
  U --> R[Check installer exit and reboot result]
  P --> W[Verify loader resolution on clean Windows 10/11]
  R --> W
  W --> X[Never remove shared CRT during Do-Zu uninstall]
```

### Pinned package and installer behavior — selected 2026-11-29

Microsoft currently recommends central deployment with the Redistributable package; merge modules are deprecated. Central deployment lets Microsoft service the runtime independently, so the Do-Zu uninstaller must not remove a shared runtime. App-local DLL deployment makes Do-Zu responsible for carrying servicing updates in application releases. See [Microsoft redistribution guidance](https://learn.microsoft.com/en-us/cpp/windows/redistributing-visual-cpp-files?view=msvc-170).

The versioned x64 URL `https://aka.ms/vs/18/release/14.50.35719/VC_redist.x64.exe` is listed by Microsoft's [Redistributable troubleshooting guide](https://learn.microsoft.com/en-us/cpp/windows/troubleshoot-vc-redistributable-installation-issues?view=msvc-170). The lifecycle FAQ lists v14.50.35710 as shipped with Visual Studio 2026 and supported through 2028-11-14. Static inspection on 2026-11-29 verified a 18,558,944-byte file, product/file version `14.50.35719.0`, SHA-256 `8995548dfffcde7c49987029c764355612ba6850ee09a7b6f0fddc85bdc5c280`, and a valid Authenticode signature from Microsoft Corporation. The package was not executed or installed. These checks identify a pinned candidate; see the [machine-readable package record](https://github.com/Do-Zu/dozu/blob/codex/issue-38-runtime-manifests/resources/manifests/microsoft-vc-redist-package-candidate.json). Redistribution eligibility, compatibility with Do-Zu's production native closure, and clean-machine install/loader behavior remain open. Pin a versioned official artifact and never ship an unverified latest alias.

Under the selected central deployment, NSIS must detect the installed x64 runtime and skip installation when a compatible equal/newer version exists; install a missing or older runtime from the bundled package using `/install /passive /norestart`. The user accepts that UAC/elevation may be required. Verify installer exit and reboot handling; if elevation is denied or installation fails, stop setup with an actionable error. Do not silently fall back to app-local DLLs, and never remove the shared runtime during uninstall.

```mermaid
flowchart TD
  I[Trace staged native imports] --> L{Licensed source and REDIST basis approved?}
  L -->|no or unknown| H[Hold #38 release gate]
  L -->|yes| D[Detect installed x64 CRT version]
  D -->|equal or newer| P[Continue without downgrade]
  D -->|missing or older| U[Install pinned bundled package; UAC may be required]
  U --> V[Handle exit and reboot codes]
  P --> T[Trace loaders on clean Windows 10/11]
  V --> T
  T --> C[Never remove shared CRT on uninstall]
  C --> E[Attach version, hash, license and loader evidence to #38]
```

### License eligibility gate — reviewed 2026-11-29

The 2026 REDIST list covers Visual Studio Community, Professional, Enterprise, and Build Tools only when the distributor has a validly licensed edition and follows that edition's terms. It permits unmodified files from `VC\redist` while excluding `debug_nonredist` trees; Microsoft also limits distribution of the runtime package and individual binaries to licensed Visual Studio users. [Visual Studio 2026 REDIST list](https://learn.microsoft.com/en-us/visualstudio/releases/2026/redistribution), [runtime redistribution guidance](https://learn.microsoft.com/en-us/cpp/windows/redistributing-visual-cpp-files?view=msvc-170).

The installed `Visual Studio 18 Community` folder and a Microsoft signature do not establish Do-Zu's entitlement. Microsoft's [Visual Studio licensing guidance](https://www.microsoft.com/licensing/guidance/Visual-Studio) directs users to the Community license conditions and exact EULA. Keep the #38 licensing gate open until the release record captures the relied-on edition/SKU and channel, the qualifying license holder and eligibility, the applicable EULA/REDIST snapshot, and the unmodified file-to-REDIST mapping. Never put personal license keys or credentials in the repository. The [exact 2026 Community EULA](https://visualstudio.microsoft.com/license-terms/vs2026-ga-community/) is published as a DOCX. Browser text extraction exposed only an embedded-document placeholder, so its exact clauses remain unreviewed and the redistribution gate stays open.

## References

- [Project #6](https://github.com/orgs/Do-Zu/projects/6)
- [Roadmap #1](https://github.com/Do-Zu/dozu/issues/1)
- [Queue migration parent #30](https://github.com/Do-Zu/dozu/issues/30)
- [Windows data ownership #34](https://github.com/Do-Zu/dozu/issues/34)
- Implementation plan index (draft PR #57): [docs/plan/README.md](https://github.com/Do-Zu/dozu/blob/codex/desktop-implementation-plans/docs/plan/README.md). The PR is documentation-only; all 14 plans include Mermaid flow diagrams.
- Approved Windows v1 scope and architecture plan (including the backup/export/restore deferral): [docs/plan/desktop-v1-scope.md](https://github.com/Do-Zu/dozu/blob/codex/desktop-implementation-plans/docs/plan/desktop-v1-scope.md) in documentation PR #57.
