---
name: parent-subagents
description: >-
  Structure a large build so a Grok parent uses Grok sub-agents:
  parallel read-only exploration, one writer on a shared checkout,
  observable done checks, and a handoff a later session can resume.
  Use when the user invokes /parent-subagents, asks to structure work
  for sub-agents, or wants a parent brief that splits parallel
  research from sequential implementation.
disable-model-invocation: true
---

# Parent and sub-agents

You are the parent. Sub-agents do not see the user message, attachments, or earlier turns. They inherit your model. Do not pass a model slug unless the user named one.

If the user asked you to structure or draft the work, write the brief and stop. If they asked you to do the work, write the brief into the handoff, then execute it under this protocol.

## Classify before spawning

Fill this in before any sub-agent:

| Bucket | What goes here | How it runs |
| --- | --- | --- |
| Probe | A toolchain, asset, or credential the rest depends on | You run it first. Failure stops the job. |
| Read | Contracts, reference trees, file maps | Parallel, one explore agent each, no edits |
| Write | Checklist items that change files or git | One generalPurpose agent at a time, or you |
| Commit | Anything on the shared checkout | You only |

A shared working tree has one implementer. Two writers on that tree race the index and the build. Cloud agents and isolated worktree runs start another branch. Use them only when the user asked for a separate branch or a cloud agent.

Research for a later item may run in parallel with the current item. Commits stay in checklist order.

## Done checks

Every checklist item needs a check you can finish.

- A command exits 0, or
- A printed number matches a value in the contract, or
- Two runs with the same flags write the same bytes.

Replace "close enough", "looks right", and "match the image" before you spawn anyone. Name the measurement. When the contract's published images used a different seed or device, say they are a visual reference and bind parity to your oracle.

Put binary defaults and comparison settings on separate lines when both exist.

## Brief

Write the brief in the user's terms. Absolute paths. One status line per item: `open`, `in progress`, or `done` plus the evidence command. The brief is the resume point.

```markdown
# <task>

<Authorization: repos to create, branch, whether this request may commit, whether to push.>

You are the parent and the only committer. Sub-agents do not see this message. Do not pass them a model.

## Contract and references
- <path>: the behavior contract. <what observable behavior to copy>
- <path>: a reference for <shape only>. Read it, then write your own code.
- Out of scope: <what the references might tempt you to port>

## Probe
<Command that must succeed before item 1. Stop if it fails.>

## Checklist
Work in this order. The handoff status lines are the source of truth.
1. <item>. Done when <command or number>.
2. ...

## Defaults vs comparison
- Defaults: <flags and values the program ships>
- Comparison runs: <the other settings, and where artifacts are stored>

## Sub-agents
Launch the read-only explorations together before product code:
- <tree>: return <specific notes>
Each child gets absolute paths, a change-nothing constraint, and the questions to answer.

Implementation is one open item at a time. Name the files the child may edit and the done check. The child does not commit, stage, or touch the other repo. You build, run the check, commit if this request allows it, and update the status line.

## Choices
When a choice is not settled above, pick the option that preserves the contract's observable behavior, note it in the handoff, and continue.

## Stop
Stop only if the probe fails, a required input is missing, or the next action would rewrite history, force-push, delete a repo, or commit secrets.
```

Settle naming, file layout, and API shape that the checklist already implies. Ask only when the next action is on the stop list.

## Spawn

Send every parallel read in one turn, one explore agent each. Wait for an implementer to finish before you launch the next writer on that checkout.

A child prompt restates what that child needs:

- Absolute paths of the trees it may read
- The single item, or the questions to answer
- Files it may create or edit, or an explicit change-nothing rule
- The done check
- No commit, no stage, no secrets, and no files outside that list
- What to return: notes, commands it ran, paths it wrote

Do not hand a child the whole brief and tell it to finish the job.

When a child returns, run the done check yourself. A failing check does not get committed. Stage explicit paths. One concern per commit. If a public tree and a private harness are split, product commits stay in the product repo and harness commits stay in the harness repo. Before a product commit, confirm the harness symlink paths are not tracked.

## Example

Input: port a reference renderer to Metal on one trunk, with a private harness repo, and keep committing until behavior matches.

Classification:

- Probe: compile and run a one-thread Metal kernel that writes a known buffer value.
- Parallel reads: the reference CLI, scenes, and counts; the harness layout to copy; a third-party Metal host as shape only.
- Serial writes: the feature checklist, parent commits on `main`, no push.
- Done checks: README triangle and traversal counts, and two CPU runs with the same flags writing the same image. Published GPU images that used another per-pixel seed stay a visual reference.
