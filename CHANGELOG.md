# Changelog

All notable changes to Cuevorn Flows (Wails v3) will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.18.0-beta.24] - 2027-01-02

### Added

- **project:** rework game preset to always use OpenDCAI/GameFactory-3A (51b633c)

## [0.18.0-beta.23] - 2026-12-29

### Added

- **agent:** sync all 17 required skills and support all harness CLIs (463b3b6)
- **agent:** add hybrid upstream skill sync with bundled fallback (195b90b)
- **agent:** bundle brand-guidelines, ubiquitous-language, and brainstorming skills (78947ff)

### Fixed

- **agent,project,workflow:** sync persona clearing, preset/roster skill hints, and omp workflow (8fadf30)
- **agent:** isolate Windows harness profiles and sync bundled required skills (0448fc8)

## [0.18.0-beta.22] - 2026-12-29

### Fixed

- **agent:** resolve Windows CLI PATH and add ConPTY interactive PTY (96fbb96)

## [0.18.0-beta.21] - 2026-12-29

### Changed

- Release v0.18.0-beta.21

## [0.18.0-beta.20] - 2026-12-29

### Added

- **browser:** add custom Chrome profile directory and Antigravity-style Browser settings UI (f2c421e)
- **browser:** add External Chrome mode with CDP attach or headed launch (59f3ac7)
- **browser:** migrate managed browser and automation from playwright-go to go-rod (f8a87ea)

### Changed

- **browser:** shorten default idle reaper TTL to 3m (a05aea5)
- **browser:** add slim Chromium launch flags to reduce memory and helper processes (1b68f78)

### Fixed

- **settings:** align Browser settings pane with existing Settings UI system (99a56e2)
- **browser:** prefer installed Google Chrome over generic CHROME_EXECUTABLE env var (d6137bd)
- **settings:** bind click handler for Browser settings tab (7b0200a)
- **browser:** keep native viewport in External Chrome and add dedicated Browser settings tab (861a9a9)
- **browser:** prefer Google Chrome over Chromium when both are installed (0e27b5b)
- **browser:** enable HiDPI 1080p screencast and vsync-aligned canvas rendering (9a89758)
- **agent:** enable active per-terminal autopilot controls and loop (a9274c3)

## [0.18.0-beta.19] - 2026-12-28

### Fixed

- **linux:** disable WebKitGTK compositing when DMA-BUF is disabled (f7360fe)

## [0.18.0-beta.18] - 2026-12-28

### Added

- **mcp:** auto-connect Understand-Anything MCP and add settings/skill (dc82129)

## [0.18.0-beta.17] - 2026-12-28

### Added

- **agent:** enhance harness accounts, model discovery, autopilot parity, and learning cap (7ad1127)

## [0.18.0-beta.16] - 2026-12-27

### Changed

- **ram:** optimize browser, terminal, thread, and runtime memory (3102b29)

## [0.18.0-beta.15] - 2026-12-27

### Added

- **desktop:** wire updater progress, bindings, and remaining console hiding (bc5d8fc)
- **desktop:** hide Windows console windows and add background task progress UI (c6d811f)

## [0.18.0-beta.14] - 2026-12-27

### Added

- **project:** refine game studio roster from Claude-Code-Game-Studios (fbd2f13)
- **project:** add 17-domain game discovery grill-me protocol and awesome-gamedev-agent-skills policy (708f0c9)

## [0.18.0-beta.13] - 2026-12-27

### Added

- **console:** support dev env fallback for offline grant public key (56e15d8)

### Fixed

- **console:** harden offline grant against clock rollback and replay (096ab02)

## [0.18.0-beta.12] - 2026-12-27

### Added

- **agent:** add token economizer with turn-loop hooks and telemetry (2a571c7)

## [0.18.0-beta.11] - 2026-12-27

### Added

- **procmon:** add cross-platform Process & Task Manager (a2f0aed)

### Fixed

- **procmon:** normalize sampler units, promote purego, and sync bindings (256aab5)
- **procmon:** normalize CPU percent, use Linux PSS memory, and defer enrichment (4ead6ea)

## [0.18.0-beta.10] - 2026-12-27

### Added

- **release:** sync desktop releases with platform console (#28) (745370d)

## [0.18.0-beta.9] - 2026-12-27

### Fixed

- **desktop:** keep window controls clickable above modals and edge resize zones (6164a82)
- **desktop:** disable native browser context menu in all builds (29e274c)

## [0.18.0-beta.8] - 2026-12-27

### Added

- **chat:** persist composer drafts and prompt history (19f350f)

## [0.18.0-beta.7] - 2026-12-27

### Fixed

- **project:** wait for background room goroutines before test TempDir cleanup (1c8b60d)

## [0.18.0-beta.6] - 2026-12-27

### Fixed

- **integrations:** reset profile-scoped state and drop stale loads on profile switch (3f70b98)
- **integrations:** return non-nil slices and normalize list responses (556d676)

## [0.18.0-beta.5] - 2026-12-27

### Fixed

- **frontend:** resolve title-bar breadcrumb nodes after mountTitleBar (3c32175)

## [0.18.0-beta.4] - 2026-12-27

### Added

- **auth:** integrate Cuevorn API, harden client, and enforce 24h offline session guard (5dd2344)

## [0.18.0-beta.3] - 2026-12-26

### Changed
- Bumped application (`AppVersion`), MCP default `ServerVersion`, frontend (`package.json`, `currentAppVersion`), packaging manifests, and platform docs to `0.18.0-beta.3` (keeping strict numeric `0.18.0` for Windows fixed file info).
- Adopted ICM documentation structure, sharded Wave 1 specs, and added docs check scripts.
- Added project skills, retargeted frontend skill to vanilla TS + Wails, and updated `onlyBuiltDependencies` for esbuild (`pnpm` 10+ compat).

### Added
- **Desktop Title Bar & App Menu:** Added platform-aware custom title bar and app dropdown menu.
- **Auth (Client Realm Google Sign-In):** Added Google Sign-In, session sign-out with partial revocation UI sync, and focus-trapped auth dialogs.
- **Project Thread Chat & ACP CLI:** Added `cuevorn-acp` CLI and terminal PATH wiring, native thread steering and queue controls, thread chat message actions (copy, undo, delete), and `DeleteProjectRoomMessage` / `UndoProjectRoomFromMessage` endpoints.
- **Caveman Mode:** Added global Caveman Mode toggle and prompt injection with regenerated Wails bindings.

### Fixed
- Stabilized project thread ordering, skipped auto-reply on thread add, and updated worktree policy.
- Defaulted `projectId` for `project_browser` MCP tool and fixed Codex thread env/sandbox handling.

## [0.18.0-beta.2] - 2026-12-25

### Changed
- Bumped application (`AppVersion`), MCP default `ServerVersion`, frontend (`package.json`, `currentAppVersion`), and packaging manifests to `0.18.0-beta.2` (keeping strict numeric `0.18.0` for Windows fixed file info).

### Added
- **Platform Console, Registration & Notifications:**
  - Added console backend client, registration gate, release channel updater support (`stable` / `beta`), and auto-updater popup (`internal/platform/console/`, `internal/platform/updater/`).
  - Added feedback, feature requests, diagnostic log export, feature flags, telemetry heartbeat, and desktop notifications (`internal/platform/notifications/`).
- **Project Chat Thread Orchestration & Harness UX:**
  - Added Thread Orchestration v2 with surface-aware options (`cuevorn-options`), hybrid phase sync (`cuevorn-phase`), phase skill triggers, backend & freestyle starters, custom options, auto-loop autopilot, and multi-harness traces.
  - Added native `agy --output-format stream-json` event parsing, compact thinking/tool activity pills, and folded-by-default thinking traces, tool calls, and recommended options outside chat bubbles.
  - Shared host `gh` CLI and git global config with isolated agent harnesses.
- **Computer Agent Workspace (NVIDIA NOCA Integration):**
  - Added `ModeComputer` (`"computer"`, `Ctrl+8`) across `internal/shared/`, `main.go`, `frontend/src/core/mode-rail.ts`, and `frontend/src/modules/computer/`.
  - Added `internal/features/computer/` vertical slice with host pre-flight checks (`noca`, `docker`, `openshell`, `multipass`, OS service manager), OpenShell gateway/router lifecycle, credentials/router/guardrails management, VM/BYOVM/local targets, Native/Lite/Codex sandboxes, `:8000/:8001/:8002` direct controller actions, task runner with HITL approval queue, `noVNC` dashboard viewport, and NOCA host MCP registry sync.
  - Added 8 `computer_*` MCP tools in `internal/platform/mcp/` and unit tests in `internal/features/computer/service_test.go` and `internal/platform/mcp/server_test.go`.

## [0.18.0-beta.1] - 2026-12-19

First Wails v3 (Go + Vite/TypeScript/Tailwind CSS/DaisyUI + `playwright-go`) pre-release rewrite superseding the legacy Electron `v0.17.2` release line.

### Changed
- Bumped application, MCP default `ServerVersion`, frontend, and packaging manifests to `0.18.0-beta.1` (with strict numeric `0.18.0` / `0.18.0.0` values for Windows fixed file info, executable manifest, and MSIX manifests).
- Replaced Wails starter placeholder metadata in `build/config.yml` with Cuevorn Flows product metadata (`productName`, `productIdentifier`, `description`, `copyright`, `version`).
- Refactored the Code workspace into Project Workspace (`internal/features/project`, `frontend/src/modules/project`) with config migration and `codebase-memory-mcp` integration.

### Added
- **Built-in MCP Local Stdio & HTTP Transport Controls:**
  - Added `cuevorn-flows mcp` / `--mcp-stdio` local stdio MCP server entrypoint in `internal/platform/mcp/stdio.go` and `main.go`.
  - Added HTTP transport launch options (`--http-idle-timeout`, `--http-disable-keepalives`, `CUEVORN_HTTP_IDLE_TIMEOUT`, `CUEVORN_HTTP_DISABLE_KEEPALIVES`) in `internal/platform/app/headless.go`.
- **Agent Autopilot & Self-Learning:**
  - Added unified Autopilot mode (`internal/features/agent/autopilot.go`) with role skill resolution and guardrails exposed via MCP tools (`autopilot_resolve_skill`, `autopilot_check_guardrail`, `autopilot_log_decision`, `autopilot_report_iteration`).
  - Added Agent Self-Learning & Continuous Improvement (`internal/features/learning`, `frontend/src/modules/agent/learning-panel.ts`) with persistent memory/skill proposals, review workflows, AutoApprove policy, and MCP tools (`learning_search`, `learning_skill_read`, `learning_memory_propose`, `learning_skill_propose`, `learning_review_list`, `learning_review_apply`).
  - Enforced `.worktrees/` git worktree isolation, Angular conventional commit policy, and Scrum project context in agent prompts.
- **Agile Scrum Workspace Enhancements:**
  - Added archive/unarchive support for epics, sprints, and stories, plus moving stories, epics, and sprints between projects.
  - Integrated harness terminal activity recording into Scrum stories (`scrum_add_story_log`).
- **Workflow & UI Improvements:**
  - Added native `SaveTextFile` dialog for Mermaid SVG export and refined diagram stage action toolbar in `frontend/src/modules/workflow`.
  - Forwarded integration and PM sync logs to application activity logs.
- **Headless / Daemon Mode (`--headless`, `--no-gui`, `CUEVORN_HEADLESS=1`):**
  - Added CLI flag & environment parsing (`--headless`, `--no-gui`, `--mcp-host`, `--mcp-port`, `--no-mcp`, `--data-dir`, `--config`, `-h`/`--help`) in `internal/platform/app/headless.go` before Wails/GTK initialization.
  - Added automatic displayless Linux detection when `DISPLAY` and `WAYLAND_DISPLAY` are both unset.
  - Added `runHeadless` daemon lifecycle in `main.go` with graceful `SIGINT`/`SIGTERM` shutdown for MCP server, integrations bots, agent terminals, project services, and Playwright Chromium contexts.
  - Added unit tests (`internal/platform/app/headless_test.go`) and displayless smoke test (`headless_smoke_test.go`).
- **Cross-Platform PTY & Packaging Support:**
  - Added `internal/features/agent/pty_darwin.go` and `internal/features/agent/pty_windows.go` for macOS and Windows builds.
  - Updated `.github/workflows/release.yml` and `build/linux/appimage/patch-appimage.sh` for cross-distro Linux AppImage WebKitGTK portability.
- **Documentation:**
  - Rewrote `README.md` and added `docs/architecture.md`, `docs/mcp-reference.md`, `docs/modules.md`, and 9 feature specifications under `docs/features/` with 66 Mermaid swimlane activity diagrams.
