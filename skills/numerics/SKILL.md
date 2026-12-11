---
name: numerics
description: >-
  Check a numerical result against an independent reference and refuse
  patches that hide a discrepancy. Use when changing a formula, unit,
  tolerance, spectrum, statistic, or a second implementation of the
  same quantity. Invoked as /numerics.
disable-model-invocation: true
---

# Numerics

The implementation under test does not supply its own expected values.

## Reference

The expected value comes from one of these, and you say which:

- an analytic case you can derive in the writeup
- the documented formula, evaluated separately
- the original code, or the existing trusted path (the other backend, the NumPy fallback, the CPU path)

Run that source to produce the reference. Do not type the reference in by hand from the port, and do not make the port read the reference file in order to pass.

A second implementation computes the same statistic. Name that statistic in both places. If one side is one-sided and the other is two-sided, that is the bug. Do not multiply one call site to hide it.

## Tolerance

Use the tolerance the repo or the user already set. If it is unset, leave it unset, report the measured error, and say what would justify a value (ulp, a published bound, a measurement on this input).

Do not widen a tolerance, loosen `approx`, or edit the reference so a run goes green.

## Units and conventions

Convert units and frames in one place, at the boundary, where the conversion can be reviewed. When the code puts the unit in the name, keep that (`range_m`, radians, hertz).

The function that returns a quantity states the convention: which side of the spectrum, which conjugate, which frame, which sign. Other code points at that function. It does not restate the formula.

## When to stop

Stop after three failed attempts at the same comparison. Report the command, the expected value, the actual value, and the best hypothesis.

Stop, and do not pick silently, when the correct result depends on a convention you were not given. Write the repro, both candidate conventions, and what a correct result must satisfy. Use the repo's handoff location when it has one.
