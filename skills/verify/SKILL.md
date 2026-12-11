---
name: verify
description: >-
  Decide whether a change is actually finished by running the check that
  reaches the changed component. Use when the user asks if the work is
  done, before claiming a change is finished, or when a green test suite
  may not build or run the code that changed. Invoked as /verify.
disable-model-invocation: true
---

# Verify

A change is done when the check that reaches it has been run, and the docs that own the changed facts moved with it.

## Steps

1. Name the component that changed: the library, the tool, the kernel, the plugin, the notebook, the script.
2. Take the build and test command from the repo (README, CI, `AGENTS.md`). Run it from the directory it names. Record the command, the result, and when.
3. Say whether that command builds and executes the changed component.
   - A test target that does not launch the other process is not a pass for that process.
   - A host build is not a pass for a GPU kernel.
   - A linter is not a pass for a numeric result.
   If the reaching command was not run, write `not run` and the command that would reach it. Do not call that component done.
4. Treat these as changes to the check, and report them, even when the suite is green: a wider tolerance, a skipped test, an edited fixture or reference, a removed assertion.
5. If a behavior, flag, command, layout, or formula changed, name the doc that owns it and whether this change updated it. A stale owner means the change is not done.

## Report

```text
Component: <what changed>
Command: <exact command> → <pass | fail: name and key error> (<when>)
Reaches the change: <yes | no: what it does not run>
Check was weakened: <no | yes: what moved>
Owning doc: <path, updated | stale | none>
```

Lead with the failing line when the command failed. Do not paste the full log.
