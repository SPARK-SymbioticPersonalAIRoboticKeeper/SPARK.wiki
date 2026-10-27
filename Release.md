# SPARK 0.0.2 — Public Release

**Release type:** Source and documentation baseline. A Private development repository retains full internal commit history. This Public repository's `main` branch is published as **one independent, parentless root commit** named `public release`.

## Release contents

- `README.md` — installation/overview
- `doc/ARCH.md` — normative architecture, including comprehensive [CII §29](https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK/blob/main/doc/ARCH.md)
- `doc/ARCH_QGate.md` — itemized test results, open risks, acceptance boundary
- `doc/TRANSPORT.md`, `UI.md`, `LOG.md`, `CII.md` — module manuals
- `mod/`, `out/` — approved implementation, launch scripts and tests
- GitHub Wiki — concise companion navigation published in a **separate Wiki Git repository**

Private development history, credential files, local paths, runtime logs, user transcripts, downloaded executables and discarded private artifacts are **not** part of the public root commit.

## Verification and limitations

0.0.2 is the product baseline version. The source regression, static source, documentation and publication gates are recorded in [Architecture QGate](Architecture-QGate).

CII has an observed local request-copy/interception path and visually masked user bubbles. These do **not** verify native IPC, TLS, remote service receipt or every alternate application submit path. Unverified paths are explicitly marked `NOT OBSERVED` or `NOT VERIFIED`.

## Reading Git history

Public Source: https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK

Public Main Commits: https://github.com/SPARK-SymbioticPersonalAIRoboticKeeper/SPARK/commits/main

A GitHub Wiki has a separate Git history and does not count toward the **one commit** in the source repository's `main` history.

An orphan-root replacement removes older commits from the visible `main` ancestry. It cannot revoke previously cloned/forked commits or guarantee that historical GitHub cached SHA URLs become inaccessible.
