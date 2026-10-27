# Architecture — SPARK 0.0.2 Public Baseline

This Wiki summarizes the authoritative [ARCH.md](https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK/blob/main/doc/ARCH.md). **Section 29** is the detailed CII component, sequence, data, recovery, security and test contract.

```mermaid
flowchart LR
    ChatGPT["ChatGPT Web / Windows App"] <-->|"Normal Chat"| Service["ChatGPT Service"]
    ChatGPT <-->|"CDP UI observations"| UI["SPARK UI"]
    CII["SPARK CII"] -->|"Request-boundary Prefix"| ChatGPT
    Log["SPARK Log"] -->|"User-approved backup"| ChatGPT
    Service <--> Tunnel["HTTPS MCP Tunnel"]
    Tunnel <--> Transport["SPARK Transport"]
    Transport --> Root["Allowed Windows Roots"]
    Transport --> Process["Non-elevated Commands"]
    Transport --> Bin["Windows Recycle Bin"]
```

## Four modules and ownership

| Module | Code | Boundary |
|---|---|---|
| Transport | `mod/spark_transport` | Loopback MCP, Bearer, tunnel, path policy, ten tools, process/PAL |
| UI | `mod/spark_ui` | CDP theme, Route Monitor, model/effort evidence, independent Tray/UI watcher |
| Log | `mod/spark_log` | User-approved backup and offline viewer |
| CII | `mod/spark_cii` | CDP interception at `startCompletionStream`; Send gate; visual Prefix mask |

## CII request-boundary design

```mermaid
flowchart TB
    User["Original user text"] --> Submit["ChatGPT Submit"]
    Submit --> Gate{"CII gate + fresh CDP breakpoint + display mask?"}
    Gate -->|"No"| Block["Block supported Send event; keep draft"]
    Gate -->|"Yes"| CallFrame["startCompletionStream call frame"]
    CallFrame --> Copy["Copy user request and add Prefix once"]
    Copy --> Verify{"Local Prefix readback?"}
    Verify -->|"No"| Fail["Throw / block supported intercepted request"]
    Verify -->|"Yes"| Resume["Resume normal app transmission"]
    Resume --> Unknown["Native IPC / TLS / server receipt NOT OBSERVED"]
    Resume --> Bubble["User bubble: mask injected Prefix visually"]
```

CII does **not** mutate ProseMirror in its current operating path. A CDP breakpoint and positive local readback are distinct from final network delivery. Visual masking does not delete the stored message or guarantee copy/edit/export behavior.

## Security and recovery

- Use private user settings for instruction text and authorization. No credentials or logs in Public source or Wiki.
- Source and lifecycle artifacts are tracked in Git. Runtime logs/PIDs are not a substitute for a source backup.
- Process restart requires fresh target/heartbeat checks. A missing CII breakpoint must not be silently reported as a successful injection.
- Only the actual user may authorize a release or destructive update. Product status and evidence remain in [Architecture QGate](Architecture-QGate).

Further reading: [CII](CII), [Transport](Transport), [UI](UI), [Log](Log).
