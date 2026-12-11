---
name: contract
description: >-
  Change a public contract and the doc, readers, and test that must
  move with it. Use when changing an exported signature, CLI flag,
  printed line, file format, wire layout, ABI, or other public API.
  Invoked as /contract.
disable-model-invocation: true
---

# Contract

A public contract is an exported signature, a CLI flag, a printed or log line callers match, a file format, a wire layout, or an ABI.

## Before editing

Open the doc that owns the contract. If you cannot tell which doc owns it, say so and stop. Do not pick a second home for the same numbers.

Read the producers and the consumers. A layout the other side compiles against has to move in the same change when the repo's rule is that there is no older reader.

## The change

Ship together, in one change:

- the contract itself
- every side that must agree (the other process, the other language, the plugin, the file reader)
- the owning doc
- a test that locks the new contract (size, offset, flag, string, or signature)

State in the summary whether an older reader still works. If it does, the version or the feature flag that selects it is part of the contract, and the owning doc says so. If it does not, do not add a compatibility shim the task did not ask for.

Do not copy the table into another doc. The other doc names the fact and points at the owner.

A string a caller or a test matches is part of the contract. Change the string and the doc in the same edit.

## Check

Run the test that locks the contract. If one side is not built by that command (a plugin, a GPU binary, a generated client), say that it was not run.
