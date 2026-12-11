---
name: doc-drift
description: >-
  Check living docs against the implementation they own and report
  mismatches. Use when the user runs /doc-drift or asks to check doc
  drift or whether the docs still match the code.
disable-model-invocation: true
---

# Check doc drift

Read-only. Report drift. Do not edit files.

## Find the pairs

Use the repo's ownership table: a docs-sync rule, `AGENTS.md`, or the docs index. Skip files the repo marks as a record, a milestone, or a talk. Those are not living docs.

If the repo has no ownership table, say that first. Then check only the docs touched by `git diff` and `git diff --cached`, against the symbols, flags, and commands those docs name. Do not invent owners for the rest of the tree.

If the diff is non-empty, check the changed facts first, then the rest of each pair those files belong to. On a clean tree, check every living pair the ownership table names.

## Compare

Compare claims, not wording. A paraphrase that states the same fact is in sync. A number, flag, default, formula, signature, printed string, test name, or command that disagrees with the source is drift.

The source of a claim is the code, the build file, or the CI workflow the owning doc points at. When two docs disagree, the implementation and the designated owner win. Report the other doc as drift.

## Report

Two groups:

- **In sync** — each pair with no mismatch, named once.
- **Drift** — doc path, the sentence or table row, the source path and symbol, and what the source says now.

Leave milestone and record files out of the report. Do not apply fixes in this command.
