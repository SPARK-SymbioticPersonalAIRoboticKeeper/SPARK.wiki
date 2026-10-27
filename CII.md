# 4. CII — Custom Instruction Injector, SPARK 0.0.2

**Status:** Windows Electron request-boundary injection installed; local invocation observed; final native/network/server delivery and full alternate-path coverage **NOT VERIFIED**.

The authoritative specification is [ARCH.md §29](https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK/blob/main/doc/ARCH.md). Older ProseMirror insertion implementations remain in the source for regression/historical study but are not the present install path.

## 4.1. Data flow

```mermaid
sequenceDiagram
  participant User
  participant Composer as ChatGPT Composer
  participant Gate as SPARK Send Gate
  participant CDP as CDP Breakpoint
  participant App as startCompletionStream
  participant Server as ChatGPT Server
  User->>Composer: Enter original message
  Composer->>Gate: Send intent
  alt Breakpoint or display mask unavailable
    Gate-->>Composer: Block recognized Send
  else Gate armed
    Gate->>App: App submit logic
    App->>CDP: Pause at startCompletionStream
    CDP->>CDP: Copy request / Prefix once / readback
    alt Verified user part
      CDP->>App: Resume with modified E request
      App-->>Server: App-controlled transmission (unverified)
    else Unsupported user part
      CDP-->>App: Block intercepted request
    end
  end
```

The supported text transform is **`Prefix + LF + LF + original user text`**. It targets the last user-role message in `request.messages`, preserving adjacent messages, content objects and attachment parts. A matching existing Prefix is not inserted twice.

## 4.2. Implementation map

| File | Responsibility |
|---|---|
| `src/config.mjs` | Private UTF-8 Prefix source and validation |
| `src/cli.mjs` | CDP targets, install/probe/audit/run/disable and runtime state |
| `src/breakpoint.mjs` | `Debugger.setBreakpoint`, `evaluateOnCallFrame`, request cloning and local verification |
| `src/guard-egress.mjs` | Capturing-phase Enter/Send/submit gate, version `EGRESS_SEND_GATE_V3` |
| `src/display-mask.mjs` | User-message visual projection, `CII_DISPLAY_MASK_V1`, rerender/DOM observer |
| `src/audit.mjs` | Metadata-only, bounded stage tracing |
| `script/spark-cii.ps1` | Windows persistent watcher lifecycle |

## 4.3. Readiness and observability

```powershell
node mod/spark_cii/src/cli.mjs validate
node mod/spark_cii/src/cli.mjs probe --json
node mod/spark_cii/src/cli.mjs audit --tail 100 --json
powershell.exe -NoProfile -ExecutionPolicy Bypass -File mod/spark_cii/script/spark-cii.ps1 -Action status
```

| Status | Exact meaning |
|---|---|
| `EGRESS_BOUNDARY_ARMED_UNVERIFIED` | The recognized breakpoint and gate are installed, but no matching user request has been verified |
| `PREFIX_VERIFIED` | A copied local request object passed exact Prefix readback |
| `MESSAGE_REPLAYED_UNCONFIRMED` | The local CDP call frame resumed; actual server delivery not proven |
| `DISPLAY_MASK_MISSING` | Visual protection absent; recognized send must be blocked |
| `EGRESS_FAIL_CLOSED` | Interceptor install or check failed; must not claim protected delivery |

`forwarded` counts verified local call frames, **not** successful server round-trips. An unexercised window can legitimately have `probe.healthy=false`.

## 4.4. Visual Prefix suppression

The renderer display masker hides only the **exact configured Prefix + double newline** in recognized user bubbles, painting the original text through a CSS pseudo-element. It also handles the older separate-Markdown-paragraph pattern. It does not mutate React message data or user compose text. It rescans after DOM changes and is installed at document start for new page loads.

**Important:** original DOM/text, stored conversation, copy, edit, export, accessibility and search paths may retain the Prefix. This is visual suppression, not permanent deletion.

## 4.5. Failure and security behavior

- Unsupported request shapes, missing controller/script signature, a stale breakpoint or absence of display masking are not a reason to silently forward an unprefixed user message.
- The gate only covers matching DOM events and eligible renderer pages. Hidden IPC, programmatic sends, new UI paths or app upgrades can bypass those selectors; therefore **universal injection is not proven**.
- Auth, OTP and account screens are excluded from chat interception.
- Real Prefix, messages, URL, credentials and original target IDs must not be persisted in diagnostic events.
- CII needs a persistent watcher. A one-shot process cannot retain a CDP breakpoint.

## 4.6. Test requirements and open work

The 0.0.2 source baseline includes full Node regression tests and PowerShell/static release gates. Actual Native IPC/TLS/server receipt, edit/resend, voice, all attachments and copy/export UI require independent live verification. See [Architecture QGate](Architecture-QGate); automated unit PASS is not a substitute.

**Source:** [CII manual](https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK/blob/main/doc/CII.md) · [Architecture §29](https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK/blob/main/doc/ARCH.md).
