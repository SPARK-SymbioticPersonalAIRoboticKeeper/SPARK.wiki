# Architecture QGate — SPARK 0.0.2

**Source baseline** and **functional acceptance** are separately gated. This page reports only verified evidence, not inferred results.

| Verification | Status | Evidence or limit |
|---|---|---|
| Runtime and package version | PASS | `0.0.2` aligned |
| Four module regression | **PASS 348/348** | 2026-10-27 local Node suite, failure 0 and skip 0; details in [source QGate](https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK/blob/main/doc/ARCH_QGate.md) |
| JavaScript / PowerShell / JSON syntax | **PASS** | JS source validation; PowerShell 22/22; JSON parsing and source integrity gates |
| Transport health / tunnel control plane | PASS (observed session) | Running Bearer-authenticated local endpoint, verified tunnel identity |
| UI theme compilation | PASS | `chatgpt-ui:validate`, CSS/schema |
| CII display mask in inspected user bubbles | PASS (observed session) | Exact-prefix visual projection; underlying message bytes preserved |
| CII CDP breakpoint attached | PASS (observed session) | Two eligible Windows ChatGPT renderer targets |
| CII local Prefix copy | PASS (observed session) | At least one window with call-frame `forwarded` observations |
| Native IPC / TLS / server received Prefix | **NOT OBSERVED** | Renderer CDP validation is not proof of delivery |
| All ChatGPT submit paths | **NOT VERIFIED** | Voice, edit/resend, native background paths and app upgrades |
| Clipboard / edit / export / accessibility Prefix hiding | **NOT VERIFIED** | CSS projection alone cannot establish behavior |
| Actual Windows reboot / manually interacting with Tray icon | **NOT VERIFIED** | Static/isolated Tray and lifecycle tests are distinct |
| Public root commit and Wiki publication | Verify remotely | GitHub links in [Release](Release) |

The [authoritative QGate](https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK/blob/main/doc/ARCH_QGate.md) records the immutable 0.0.2 baseline test count and explicit residual risks. A `PASS` from an earlier build is not silently carried forward to a changed build.
