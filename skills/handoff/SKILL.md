---
name: handoff
description: >-
  Write a cold-start handoff so a new agent or engineer can continue
  with no prior context. Use when the user asks for a handoff, is
  ending a session, switching agents or models, running low on
  context, or passing work to a teammate, or invokes /handoff.
disable-model-invocation: true
---

# Handoff

A handoff transfers the working state of a task to a reader who has none of your context. The reader cannot ask you questions. Anything they need has to be on the page, and anything on the page has to be true.

## Principles

1. Write for a cold start. The reader has the repository and this file. Name the thing. Do not say "the earlier discussion" or "the bug we found" without saying what it is.
2. Verify. Check the repository, the test result, and the task list. Do not summarize those from memory.
3. Mark each claim verified (you ran or read it), reported (someone told you), or assumed.
4. Lead with the next action.
5. Record why. The diff shows what changed. The handoff keeps decisions, rejected alternatives, and constraints the code does not.
6. Be as short as the work allows. A short accurate handoff beats a long one.

Point at a standing rule or an owning doc. Do not copy it into the handoff. Protocol numbers, formulas, and timeouts stay in the file that owns them.

## Where to write

Use the handoff location the repo already uses, including its filename pattern. If sessions replace a current-handoff file, replace that file and keep it short.

If the repo has no handoff location, write `.cursor/handoffs/YYYY-MM-DD-<short-task>.md`. Do not commit it unless asked. Do not put a handoff in a public doc tree when that tree is supposed to stay free of session notes.

## Process

### 1. Goal

State the objective in the user's terms, the definition of done, and what is out of scope. If the goal moved during the session, record the current goal and the shift in one line.

### 2. Ground truth

Collect these before writing. Skip a check that does not apply. If you cannot run a check, say so in the file.

- Branch, base, `git status`, uncommitted files, unpushed commits, stashes, open PR links.
- `git log` for commits made during this work.
- The build and test command the repo documents, the result, and when it ran. A failure includes the test name and the key error line. If that command does not exercise the component you changed, say what would.
- Environment the next reader must match: toolchain, device, data path, seed, feature flag. Skip anything this task did not use.
- Task list, TODO or FIXME added this session, issue links.
- Processes you started that are still running, and temporary files you left behind.

### 3. Reasoning

- Decisions, and why. Include the alternative you rejected.
- What you tried, what happened, and why you stopped.
- Constraints this session found. Name the owning doc.
- Questions that need a person, and what is blocked until they are answered.

When a number is in dispute, include the quantity, unit, convention, expected value, actual value, and the tolerance basis.

### 4. Write

Use the template. Include a section only when it has content.

### 5. Self-check

- Can a reader who never saw this session perform the next action from this file and the repo?
- Are paths, commands, branches, and identifiers copy-pasteable?
- Does each "done" claim have evidence?
- Are secrets absent? Name where they live instead.
- Does the file contradict the git and test state you just gathered?
- Did you paste a formula or a table that a living doc already owns?

## Template

```markdown
# Handoff: <short task title>

**Date:** <YYYY-MM-DD>
**Repo / branch:** <repo> @ <branch> (base: <base>)  **PR / issue:** <link or none>

## Next action
<The first thing to do, in one to three sentences. Name the file to open and, when the next edit changes a behavior, contract, command, test, or build step, the doc that owns that fact.>

## Goal and definition of done
<What this work is for, and the observable conditions that mean it is finished. Note what is out of scope.>

## Current state
**Done and verified**
- <item> — evidence: <command, output, or commit>

**In progress**
- <item> — where it stands and what is left

**Not started**
- <item>

**Working tree:** <clean | N uncommitted files: list> · **Unpushed commits:** <count or none>
**Checks:** <command> → <pass | fail: name and key error> (<when>) · <component the command does not exercise: not run | n/a>

## Decisions and rationale
- <Decision> — because <reason>. Rejected: <alternative> because <reason>.

## Constraints and gotchas
- <Quirk this session found. Name the owning doc. Do not copy its tables.>

## Dead ends
- <What was tried, what happened, why it was abandoned.>

## Open questions and risks
- <Question or risk> — <who or what can resolve it> — <impact if unresolved>

## Key files
- `path/to/file` — <why it matters, and what changed or needs changing>

## Environment
<Only what the next reader must match.>

## Verification
<The command that reaches the changed component, and the expected result.>
```

## Delivery

Save the file. Do not commit it unless asked. Uncommitted work is not protected by the handoff; say so. When the user wants it saved, follow the repo's commit skill. Do not push.

End the chat with two or three sentences and the file path. Do not paste the whole handoff unless asked.

## Depth

- Small task: next action, current state, and gotchas. Under a page.
- Long effort: add a dated progress log and point at the owning docs.
- Human reader: more on why the work matters, fewer tool steps.
- Another agent: exact commands and paths, plus standing instructions the user gave that still apply.
- Blocked work: put the blocker and the evidence under Next action. Include the error, what you tried, and the best hypothesis.

## Anti-patterns

- Narrating effort instead of outcomes and evidence.
- Calling something done because it was written.
- Pasting long logs. Quote the decisive lines and point at the rest.
- "Fix the remaining tests" with no names, commands, or error text.
- Omitting a dead end.
- Leaving a process, temp file, or debug edit unmentioned.
- Embedding a secret.
- Stating a guess as a fact.
- Treating a green suite as proof, when that suite never runs the component you changed.
