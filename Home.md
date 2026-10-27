# SPARK — Symbiotic Personal AI Robotic Keeper

**Public release: 0.0.2** · Windows-first · MCP protocol `2026-07-28`

SPARK connects ChatGPT to approved Windows filesystem and non-elevated process operations through an authenticated MCP Transport and HTTPS tunnel. Four modules share a coherent versioned source baseline.

| Module | Purpose | Manual |
|---|---|---|
| Transport | Ten MCP tools, Bearer auth, allowed roots, lifecycle and tunnel diagnostics | [Transport](Transport) |
| UI | ChatGPT CDP theme, route/response observations, Tray and AutoStart | [UI](UI) |
| Log | Chat/Work JSONL backup and read-only offline viewer | [Log](Log) |
| CII | Attach configured instruction Prefix at the Electron request boundary, with fail-closed UI gate and display masking | [CII](CII) |

**[Getting Started](Getting-Started)** · **[Architecture](Architecture)** · **[Architecture QGate](Architecture-QGate)** · **[Release](Release)**

## What version 0.0.2 means

This is a **published source and test baseline**, not proof that every feature passed its final live end-to-end acceptance. The available Node regression suite and static checks are baselined independently of unobserved Electron-native IPC/TLS/server delivery and alternative CII submit paths. See the [QGate](Architecture-QGate).

The [Public Source](https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK) `main` branch has one independent root commit with message `public release`. It contains approved source, documentation and tests only. It does not include personal credentials, chat histories or runtime logs.

## Installation and operational ownership

Use the [Getting Started](Getting-Started) guide for installation and the [Transport](Transport) guide for app/tunnel connectivity. Local user settings, authorization and audit data remain outside the published source. Live Tray and watcher controls should be changed only with awareness of the active session.

## Known limitations

CII local request-object rewriting and visual masking are **not** evidence of message receipt by ChatGPT servers. Accessibility, clipboard, edit, export, voice and additional native dispatch paths have separate verification gates. The absence of proof must not be reported as proof of success.

## Windows startup and recovery

The Windows launchers support user-login AutoStart, Tray supervision, Transport/tunnel recovery and CDP UI/CII watcher checks. A healthy service does not imply the taskbar icon is visible; real reboot/login and manual icon interactions are separately scoped tests.
