---
name: explain
description: >-
  Write docs, comments, and READMEs a reader can check on a first
  pass. Use when writing or editing explanatory prose, public docs,
  comments, notebooks, or READMEs. Invoked as /explain.
disable-model-invocation: true
---

# Explain

Lead with the question or the result. Then add the detail that makes it precise. One idea per sentence.

Use a plain word for the idea, then the technical name. The first time a symbol or a term appears, say what it is. Keep the formula, the identifier, and the number. A vaguer phrase does not replace them.

Say what happens, in an order the reader can check. Name the input, the function, and the outcome. If a comparison has a tolerance, a length, or a frequency, write those.

State the fact. When a sentence says what something is not, the next sentence says what it is.

## One owner

A fact has one owning doc. Other pages name it and point there. Do not paste a second copy of a table, a formula, or a timeout.

Do not delete an accurate note, reference, or example to make a page shorter.

## Public pages

Public docs stay free of agent tooling: sessions, prompts, editor config, skills, and handoff files. If the repo already says, in one named place, that development uses coding agents, leave that sentence and do not add another. The person who approves a change is the role the repo uses (maintainer, reviewer), not an agent.

Match the doc's existing form. A NumPy docstring stays a NumPy docstring. A comment stays one or two sentences on the guarantee and the failure.
