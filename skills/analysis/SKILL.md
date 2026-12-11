---
name: analysis
description: >-
  Answer a stated question from data, with units, a seed, and an honest
  account of what was not checked. Use when analyzing a dataset,
  writing a notebook, making a plot, or computing a statistic. Invoked
  as /analysis.
disable-model-invocation: true
---

# Analysis

The question comes first. The table or the figure exists to answer it.

## Before computing

Write the question in one sentence: the quantity, the comparison, and the decision the result supports.

Then write the data contract from the files, not from memory:

- path and what a row is
- columns used, with units
- time base or frame, if there is one
- how missing values are handled
- seed, if anything is random

If a fact is not in the file or the owning doc, it is a question for the user. Do not invent a sample rate, a coordinate frame, or a fill value.

## The computation

Use the function that already owns the statistic. Do not reimplement it in the notebook.

State the convention where the number is produced (one-sided or two-sided, which normalization, which window). A plot does not apply a scale factor so two series line up. If they disagree, fix the series or stop and report the disagreement.

Set the seed in the code that draws the sample. Record the seed next to the result.

## The artifact

Axes are labeled with the quantity and the unit. The title states the comparison. A number in prose matches the output that produced it. After editing a notebook, re-run the cells that changed before quoting a figure.

## What you did not check

End with what the result does not cover: one station, one file, a filtered subset, a single seed, a time range. Name the check you did run (the command or the notebook path) and whether it was re-run after the last edit.
