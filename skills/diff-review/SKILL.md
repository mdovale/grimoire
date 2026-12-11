---
name: diff-review
description: >-
  Review a diff for correctness, contract, tests, and weakened checks.
  Use when the user asks for a code review, a PR review, or a look at
  the current changes. Read-only unless the user asks for edits.
  Invoked as /diff-review.
disable-model-invocation: true
---

# Diff review

Review the diff, not the story about it. Read-only unless the user asks you to edit.

## Look in this order

1. **Correctness.** What the changed code does on the inputs the tests name, and on the edge the tests skip (empty, zero, negative, wrong device, partial failure).
2. **Contract.** Exported signatures, CLI flags, printed lines, file formats, wire layouts, units, and numeric conventions. Both sides of a layout change move together. A second doc did not grow its own copy of a table that already has an owner.
3. **Tests.** The new test locks the behavior in the diff. A tolerance, fixture, reference file, or skip moved to make the suite green.
4. **Reach.** The command in CI or the README actually builds and runs this component. Say when it does not.
5. **Hidden patches.** A scale factor at one call site, a special case for one input, a second copy of an algorithm, a silenced error, a backend turned off.
6. **Secrets** in the diff, and debug code left behind.

Ignore formatting a formatter already owns. Ignore a rename that does not change behavior, unless the name is a public contract.

## Findings

Use three labels:

- **Critical** — wrong result, broken contract, or a check that was weakened.
- **Fix** — should change before merge.
- **Note** — optional.

Each finding names the file, what the code does, and what it should do. Quote the decisive line. If you did not run the tests, say so at the top.

Lead with the findings. If there are none, say what you checked and what you did not run.
