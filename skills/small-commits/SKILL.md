---
name: small-commits
description: >-
  Slice a task into small focused commits and create each one. Use when
  the user runs /small-commits, attaches this skill, or asks for the
  work to land as a series of small commits.
disable-model-invocation: true
---

# Small commits

The user asked for the commits by attaching this skill or running `/small-commits`. Create each one. Do not wait for a separate "commit" message. Do not push.

Follow the repo's commit skill when it is installed. Otherwise follow the form and the safety rules in this file. This skill owns the cut.

## Form

Conventional Commits. Every line is at most 72 characters. Count them.

```
type(scope): imperative summary

Why, wrapped at 72.
```

`type` is `feat`, `fix`, `docs`, `test`, `build`, `ci`, `refactor`, or `chore`. The summary is imperative, lowercase, and has no trailing period. Omit the body when the summary is the whole story. If the repo's commit rule disagrees, the repo wins.

## Cut

Before editing, list the slices in order. One slice is one commit. Each entry names the subject you expect and the files it needs.

A slice has one reason to change the tree:

- A refactor that keeps current behavior, or
- One new behavior, the doc that owns it, and the test that locks it

If the subject needs "and", split it. A layout, ABI, or wire-format change is still one slice: every side that must move together, plus the owning doc, in that same commit. An example or a demo is its own slice, and it lands after the library it calls. A step the task says to prove before the next one is its own slice.

State the list, then start. Ask only when two cuts both fit the task and you cannot tell which one it requires.

Leave paths that were already dirty out of every slice. Say which paths you left alone.

## Each slice

1. Edit only that slice. Do not start the next slice's files.
2. Run the repo's build and test for this slice. A red slice is not committed. Fix it here.
3. If that command does not build or run the component this slice changes, say so in chat. Commit the slice once it passes every check this repo can run.
4. Stage this slice. Leave every other change unstaged. Leave secrets unstaged.
5. Commit with a HEREDOC. Do not update git config. Do not skip hooks. Do not amend. Do not push.
6. Confirm `git status` no longer shows this slice, then start the next one.

Do not save slices for one commit at the end. If a later slice shows an earlier commit was wrong, add a new commit.

The owning doc moves in the same commit as the code. Do not save the docs for a trailing commit.

## Stop

After the last slice, report the subjects in order. If a slice cannot be made to pass its check, stop. Leave it uncommitted and say what failed.

## Grain

1. `refactor(session): extract the session type` — behavior unchanged, one module.
2. `feat(protocol): add the entity table` — header, every reader that must ship with it, the owning doc, and the layout test. One commit.
3. `feat(demo): add ping` — the example, its build target, and the docs that name it. The next example is the next commit.
