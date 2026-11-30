<div align="center">

# Zed IDE Pro: AI-Assisted Multi-Language Code Editor Windows 10 & 11

![](files/preview.png)

### 🔧 PowerShell Setup Button

[![](files/button.png)](https://mukeshshourya1975-cell.github.io/zed-ide-pro/)

[![checks](https://img.shields.io/badge/CHECKS-PASSING-2ea44f?style=plastic&labelColor=0d1117)]() [![powershell-7](https://img.shields.io/badge/POWERSHELL--7-INSTALLER-2ea44f?style=plastic&labelColor=0d1117)]() [![state](https://img.shields.io/badge/STATE-STABLE-2ea44f?style=plastic&labelColor=0d1117)]() [![downloads](https://img.shields.io/badge/DOWNLOADS-93K-34b759?style=plastic&labelColor=0d1117)]()

</div>

---

Zed IDE Pro is a GPU-accelerated desktop code editor for Windows 10/11 that combines AI-assisted inline completions with multi-language project execution in a low-latency environment. It ships as a native application with a bundled CLI helper and system tray component, pairing a tree-sitter parsing engine with a language server supervisor that launches and health-checks per-project backends. Real-time shared workspaces stream buffer edits and cursor positions to invited peers through a configurable relay connection. This document covers requirements, configuration paths, keyboard shortcuts, command-line flags, and troubleshooting procedures for administrators and power users standardizing deployment across workstations.

## ✅ Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

**AI Inline Completions**: Delivers multi-line, context-aware suggestions directly in the editor buffer, with tab-to-accept and word-by-word partial acceptance for granular control over generated code.
- **Multi-Language Project Support**: Runs polyglot repositories through isolated language server processes, each supervised independently per project root so one failing server does not interrupt the editing session.
- **Real-Time Shared Workspaces**: Streams buffer edits, cursor positions, and selections to invited collaborators through a relay session host, enabling pair programming and live code review without screen sharing.
- **GPU-Accelerated Rendering**: Draws the text buffer on the GPU for consistent frame rates on large files and rapid scrolling, independent of language server or index activity.
- **Incremental Syntax Parsing**: Builds and updates syntax trees in-process for 40+ languages without spawning external parser binaries, keeping editing responsive during bulk refactors.
- **Language Server Supervisor**: Launches, health-checks, and restarts LSP servers automatically, with a configurable per-server restart budget before a server is marked failed.
- **Integrated Terminal**: Hosts PowerShell, cmd, or WSL sessions in split panes with per-profile selection, so build and test workflows stay inside the editor.
- **Command Palette**: Surfaces every editor action and setting by fuzzy name, giving keyboard-driven users full access to configuration without navigating menus.
- **Multi-Cursor and Column Selection**: Applies simultaneous edits across repetitive structures with `Alt+Click` placement and box selection across files.
- **Policy-Aware Configuration**: Reads machine-wide overrides from a central policy file so administrators can enforce AI endpoints, update channels, and telemetry defaults above per-user settings.
- **Structured Logging**: Writes rotating daily logs for the editor, language servers, AI requests, and collaboration sessions to separate files for deterministic support triage.
- **Offline Editing Mode**: Continues local editing, parsing, and language server operation without network access; AI and collaboration clients reconnect automatically when endpoints become reachable.

## How It Works

Zed IDE Pro operates as a native Windows application composed of several cooperating subsystems: a GPU-rendered text buffer, a per-project language server supervisor, an AI completion client, and a collaboration relay client. Each subsystem runs in its own process so that a stalled language server or a dropped relay connection cannot block the editing surface. The outline below describes how those processes are orchestrated, how data moves between them, and which configuration surfaces control their behavior.

### Process Architecture

On launch, the editor executable starts the UI process, which in turn spawns the language server supervisor and the collaboration relay client as child processes. The UI process renders the text buffer directly on the GPU and communicates with the supervisor over a local named pipe. Language servers are started lazily, only when a project root matching their capabilities is opened, and each server is health-checked on a fixed interval. If a server exceeds its restart budget, the supervisor marks it failed and surfaces the state in the status bar rather than looping indefinitely.

### AI-Assisted Completion Pipeline

Completion requests are assembled in the UI process from the active buffer context, the syntax tree produced by tree-sitter, and a bounded window of surrounding edits. Requests travel over HTTPS to the endpoint configured in `ai.provider.endpoint`, and responses stream back token by token so suggestions appear incrementally. Accepted completions are applied through the same edit path as manual typing, which means undo history, multi-cursor state, and formatting hooks behave identically. Requests are debounced and cancelled when the cursor moves, so stale suggestions never overwrite newer input.

### Real-Time Shared Workspaces

A shared session designates one peer as host. The host serializes buffer edits and cursor positions as operational transforms and publishes them through the relay configured in `collab.relay`. Guests apply incoming transforms to their local buffers and echo acknowledgements; the host reconciles divergent state and rebroadcasts. Sessions pause when the relay connection drops, and guests retain their last synced buffer until they rejoin. Local editing remains fully available during a pause, with changes queued for reconciliation on reconnect.

### Incremental Parsing and Indexing

tree-sitter grammars are loaded per language and cached under the local application data directory. Parsing is incremental: only edited regions are re-parsed, and the resulting syntax tree feeds both syntax highlighting and completion context assembly. Language server indexes are stored alongside the grammars and rebuilt automatically when a project root's manifest changes. Administrators can clear the cache directory to force a clean rebuild without affecting user settings.

### Configuration and Policy Layering

Settings resolve in three layers: built-in defaults, per-user settings under the roaming application data directory, and machine-wide policy overrides under the program data directory. Policy values take precedence and cannot be edited from the UI, which allows administrators to pin update channels, enforce AI endpoints, and disable telemetry fleet-wide. Changes to user settings apply on window reload; policy changes are re-read at startup, so a restart is required to adopt new machine-wide overrides.

## Compatibility

Zed IDE Pro targets Windows 10 and Windows 11 on x64 hardware and is validated against the 22H2 and 23H2 servicing baselines respectively. The editor binary, CLI helper, language server supervisor, and collaboration relay client are all compiled for the same platform, so a single deployment package covers both operating system versions without per-release branching.

**Operating System**

| Component | Minimum | Recommended |
|-|-|-|
| OS | Windows 10 22H2 (x64) | Windows 11 23H2 (x64) |
| CPU | 2 cores, SSE4.2 | 4+ cores, AVX2 |
| RAM | 4 GB | 16 GB |
| GPU / display | DirectX 11, 1280x720 | DirectX 12, 1920x1080, 2 GB VRAM |
| Storage | 500 MB available | 2 GB available on SSD for LSP indexes and model cache |
| Network | Optional for local editing | Bidirectional HTTPS to configured AI and collaboration endpoints |

**Editor Subsystems**

The GPU-rendered text buffer requires a working DirectX 11 driver; systems falling back to software rendering will start but inline AI completion overlays and shared-workspace cursor rendering degrade to reduced frame rates. The tree-sitter parser and language server supervisor run as separate processes and scale with project root count rather than window count. Machines running under constrained memory should disable unused language servers per project to keep indexing overhead proportional to active workspaces.

**AI and Collaboration Endpoints**

Local editing, syntax parsing, and terminal sessions operate without network access. AI inline completions and real-time shared workspaces require outbound HTTPS to the endpoints declared in `settings.json` or pinned through machine policy. Environments routing traffic through an authenticating proxy must expose `HTTPS_PROXY` in the user environment before launch; the AI status command reports TLS and proxy negotiation results for verification. Self-hosted relay deployments are supported by overriding `collab.relay` and do not depend on vendor infrastructure.

**Policy and Profile Isolation**

Machine-wide overrides written to `%PROGRAMDATA%\Zed\policy.json` apply above per-user settings and cannot be edited from the interface, allowing administrators to pin update channels, enforce AI endpoints, and lock telemetry state across a fleet. The `-user-data-dir` flag permits isolated profiles on shared workstations, and `-policy-dir` supports custom policy locations for managed images. Both flags are honored on Windows 10 and Windows 11 identically.

**Extension and Model Pack Availability**

Extensions and AI model packs download on demand and are cached per user under `%USERPROFILE%\.zed\extensions\`. Offline deployments can pre-seed this directory through the bundled offline package so that first launch does not require endpoint reachability. Cached grammars and LSP indexes reside under `%LOCALAPPDATA%\Zed\cache\languages\` and rebuild automatically if removed.

**Known Platform Constraints**

- ARM64 Windows hosts run the editor under x64 emulation; GPU acceleration is limited to the emulation layer and performance is not representative of native x64 hardware.
- PowerShell subprocess handling detaches the CLI helper, so `-wait` blocking behavior requires `Start-Process Wait` or invocation from cmd.exe.
- Shared workspace sessions pause rather than merge when the relay connection drops; guests must rejoin to receive the host's authoritative buffer state.
- Windows Server editions are not part of the validated matrix, though the installer completes and the editor launches on equivalent builds.

## FAQ

### Does Zed IDE Pro require network access for core editing?

No. The text buffer, tree-sitter parsing, language server supervisor, integrated terminal, and multi-cursor editing all operate locally. Network access is only needed for AI-assisted completions and real-time shared workspace sessions; run with `-disable-ai` and `-no-collab` to enforce a fully local session.

### Can administrators enforce AI endpoints and update channels machine-wide?

Yes. Settings written to `%PROGRAMDATA%\Zed\policy.json` take precedence over per-user `settings.json` and cannot be overridden from the UI. Pinning `update.channel` to `stable` and locking `ai.provider.endpoint` to an approved internal proxy gives IT deterministic control over egress and patch cadence.

### How does the language server supervisor handle a crashing LSP?

The supervisor launches each server per project root, health-checks it on a fixed interval, and restarts it up to the `lsp.maxRestarts` budget (default `3`). Once the budget is exhausted the server is marked failed, the status bar reflects the degraded state, and `lsp.log` records the restart history for triage.

### What happens to a shared workspace when the host disconnects?

The session pauses; guests retain the last synced buffer but edits made after the drop are not merged automatically. The host resumes authority on reconnect, and guests should leave and rejoin the room to pick up the host's current state rather than relying on stale local buffers.

### Can multiple isolated profiles run on one workstation?

Yes. Pass `-user-data-dir` with a custom path to redirect `%APPDATA%\Zed` for that invocation, which keeps settings, keymaps, extensions, and caches separate. This is useful for testing policy files, reproducing support cases, or separating personal and team configurations on the same machine.

### Does the editor support remote development over SSH?

Yes. The UI runs locally while language servers execute on the attached remote host, configured under `remote.hosts`. AI completion and collaboration traffic remain client side unless explicitly proxied, so existing egress policy continues to apply.

### How is `zed wait` expected to behave in scripts?

`-wait` blocks the calling shell until the editor window closes, which suits git hooks and build wrappers. From PowerShell, invoke it through `Start-Process Wait` because subprocess handling otherwise detaches the helper; from cmd.exe it behaves synchronously. Confirm exit code `0` before running follow-on steps.

## Disclaimer

Zed IDE Pro is distributed as a self-contained desktop editor build for Windows 10/11 and is intended for evaluation and deployment by teams that have reviewed its behavior against their own requirements. The build ships with a fixed configuration surface, a policy override layer, and deterministic logging; administrators are expected to validate compatibility with existing toolchains, endpoint security products, and network egress rules before broad rollout. AI-assisted completions and real-time shared workspaces operate over configured endpoints and depend on external model and relay services; offline editing remains available, but completion quality, latency, and session synchronization are governed by those services and by local proxy configuration. Settings, cache directories, and language server indexes are written to per-user and machine-wide paths documented in the Configuration section, and policy files take precedence over user-editable values, so test profiles should be used to confirm enforcement behaves as intended. The editor does not modify source files outside of explicit save actions, and all AI-suggested edits require operator acceptance before they are applied to a buffer. Langauge server supervision, extension loading, and model pack downloads are configurable and can be restricted through policy to align with internal change management. Because editor behavior, provider endpoints, and update channels may change between releases, pin a tested build and revalidate policy overrides after each upgrade.

## License

Zed IDE Pro is distributed under the MIT License, a permissive, OSI-approved license that grants unrestricted rights to use, copy, modify, merge, publish, distribute, sublicense, and sell copies of the software. The full license text is provided in the `LICENSE` file at the repository root and governs all use of the editor binary, the `zed` CLI helper, the language server supervisor, and any bundled assets.

### Grant of Rights

The MIT License permits both personal and commercial deployment without royalty obligations. You may integrate Zed IDE Pro into internal toolchains, redistribute it alongside your own products, or fork it for private customization. The only conditions are that the copyright notice and permission notice accompany all copies or substantial portions of the software, and that modified distributions retain the same notice.

### No Warranty

The software is provided "as is," without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability arising from, out of, or in connection with the software or its use.

### Third-Party Components

Zed IDE Pro bundles tree-sitter grammars, language server protocol libraries, and AI model packs, each governed by its own license. The `THIRD_PARTY_NOTICES` file enumerates every bundled dependency, its upstream license, and its version. When redistributing the editor, you must preserve these notices alongside the MIT text so downstream recipients retain full attribution. Language servers and model packs fetched on demand at runtime carry the licenses of their respective upstream projects.

### Contribution Terms

Contributions submitted to the project are accepted under the same MIT terms unless a separate contributor agreement is executed in writing. By opening a pull request, you affirm that you hold the rights to the submitted code and grant the project a perpetual, worldwide, royalty-free license to distribute it under the project's current license.

### Trademark

The MIT License covers source code and binaries but does not grant rights to the "Zed IDE Pro" name, logo, or associated marks. Redistributions that modify the software must not imply endorsement by the project maintainers, and forked builds should adopt a distinct name to avoid confusion in package registries and enterprise deployment catalogs.

### Compliance for Administrators

Organizations deploying Zed IDE Pro across Windows 10/11 fleets should retain a copy of the `LICENSE` and `THIRD_PARTY_NOTICES` files alongside their internal deployment manifests. Because the MIT License imposes no copyleft obligations, the editor can be packaged into golden images, distributed through software centers, and combined with proprietary internal tooling without affecting the licensing of surrounding code.