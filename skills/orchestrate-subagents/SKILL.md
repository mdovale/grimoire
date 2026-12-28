---
name: orchestrate-subagents
description: >-
  Guides the parent agent, on any model, for long-running SpecKit-app work.
  Use when the user asks to delegate implementation, research, testing, or
  review to Grok 4.7 High sub-agents and have the parent verify and
  integrate their results.
disable-model-invocation: true
---

# Orchestrate sub-agents

Keep the decisions that affect several units in the parent. Delegate work
that one agent can finish and verify independently. Keep the parent’s
context for the user’s goal, shared constraints, evidence, and next decision.

## Define the finish line

1. State the requested outcome, exclusions, and observable checks in the
   working plan. A review stays read-only. A milestone ends at its own
   acceptance criteria. Apply a user correction before dispatching more work.
2. Read `AGENTS.md`, the relevant `BLUEPRINT.md` sections and rules, and
   the named handoff. Check the branch, revision, and existing edits in
   each affected checkout. Preserve the user’s changes.
3. Identify the decision that blocks the most work. Settle it first from
   source or a small experiment. If it needs user approval, ask one focused
   question. Do not let several workers guess the same interface.

## Schedule by dependency

- Give one worker a complete change with its focused checks. Keep quick
  lookups and small integration edits in the parent. Avoid a separate
  planner, writer, tester, and reviewer for every file.
- Launch independent units together in one message. Assign one writer per
  path, including generated files, lockfiles, and shared fixtures. Serialize
  work that changes the same environment or depends on an unfinished result.
- Start long independent checks early. While they run, advance another
  ready unit. Use completion notifications for background work. Do not
  poll workers, duplicate their investigation, or wait for unrelated units
  before starting a newly unblocked one.
- Example: for a replay investigation, one worker can locate the SpecKit
  digest contract while another inventories existing session fixtures.
  Agree on the input and expected digest before comparing backends.

## Dispatch a self-contained assignment

Use `Subagent` locally. Use `explore` for read-only discovery and
`generalPurpose` for implementation, testing, or review. Use cloud workers
only on explicit request.

- Set `model: grok-4.7-high` on every fresh worker. The parent may run on
  any model; workers stay on Grok 4.7 High. If the user names a different
  worker model, follow that request. If the requested model is unavailable,
  report it instead of substituting. Omit `model` only when resuming a
  finished worker, so the prior model is kept.
- Pass the ownership rules that matter for this unit. SpecKit computes
  spectral values, the Rust host handles replay, and views draw returned
  arrays. A missing quantity is a library gap, not permission to implement
  it in a view. Write private files only through the harness checkout.

Fresh workers do not know the conversation. Send the relevant decisions
and source locations, not the transcript or the entire blueprint. Fill in
this brief with concrete values:

```text
Outcome: <one result and the check that proves it>
Scope: <absolute checkout; writable paths or read-only; exclusions>
Inputs: <rules, symbols, sections, agreed interface, revision or fixture>
Verify: <existing command or inspection; expected behavior; platform>
Stop if: <missing prerequisite, ownership conflict, or approval needed>
Return: done/partial/blocked; paths or source lines; checks and outcomes;
        first unresolved issue and evidence location. Omit bulk logs.
Complete this unit yourself. Do not spawn agents, stage, commit, or push.
```

For review, request read-only findings by severity with file, line, impact,
and repro. For research, request the answer, primary evidence, and unknowns.

## Verify and continue

1. Inspect the actual diff, including new files, or the cited source and
   check output. Compare with the baseline and acceptance criteria. Resolve
   conflicting reports with the smallest check that distinguishes them.
2. For a focused correction, resume the finished worker by ID without
   `model`. Send only the failed check, expected result, and remaining scope.
   If the same failure recurs, inspect the cause before retrying. Use a
   fresh reviewer when an independent judgment matters.
3. Run the check that crosses unit boundaries on the integrated tree.
   Repeat worker checks only when inputs changed or evidence is missing.
   Never invent a runner. Keep **[verify]** on unmeasured targets. A local
   Python pass does not verify Web, and MAGI-PC is not a clean Windows host.
4. Continue through the agreed scope without asking for routine approvals.
   The parent owns stop-and-ask decisions, user updates, and any explicitly
   authorized commit or push. Report outcomes, failed or skipped checks
   with reasons, and remaining blockers.

## Resume without starting over

Record worker IDs and ownership at dispatch. Update one compact checkpoint
in the working plan as results arrive. Replace stale status rather than
appending a diary:

```text
Goal and exclusions | settled decisions and source references
Unit → status, worker ID, owned paths, dependency, check result and revision
Open blocker or failed approach → next concrete action and owner
```

After compaction or interruption, reconcile the checkpoint with the latest
user request, current diff, and worker completions. Reopen only evidence
invalidated by a change. Confirm ownership before reassigning a write.
For an unfinished investigation that needs a durable handoff, follow
`.cursor/rules/handoff-documents.mdc` and write under
`SpecKit-app-harness/handoffs/`. Keep routine progress out of the repository.
