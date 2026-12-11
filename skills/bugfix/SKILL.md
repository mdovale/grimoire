---
name: bugfix
description: >-
  Fix a defect by reproducing it first and keeping the documented
  definition. Use when the user reports a bug, a wrong result, a
  regression, or a failing test, or asks to fix a discrepancy. Invoked
  as /bugfix.
disable-model-invocation: true
---

# Bugfix

Reproduce the failure, then change the module that owns the quantity. A patch that hides the discrepancy is not a fix.

## Steps

1. Reproduce. Smallest input, exact command, expected value, actual value. Include the seed, the unit, and the convention when the result is a number. If you cannot reproduce it, say what you ran and stop before editing.
2. State one hypothesis. Make the smallest change that tests it. Look at the result before forming the next hypothesis.
3. Put the fix in the module that owns the quantity. Keep the documented definition: the formula, the unit, the layout, the flag default.
4. Add a regression test that locks the corrected behavior. Run it on the old code and see it fail, or say that you did not. Then run it on the fix.
5. Before calling it done, run the check that reaches the changed component. A green suite that never executes that component is not done. Say which command you ran and which you did not.

## Stop instead of patching

Stop when the only change that goes green is one of these:

- a scale factor at one call site or in a plot, so two series line up
- a wider tolerance or a looser `approx` that absorbs a systematic bias
- a special case for one input, one size, or one device
- a second copy of the algorithm that can drift from the maintained one
- disabling a backend, swallowing an error, or skipping the fallback
- editing the doc to match a wrong result, or the result to match a wrong doc, without checking the definition

Write up the repro, the expected value, the actual value, what you tried, and what a correct result must satisfy. Use the repo's handoff location when it has one. Do not pick a convention the user did not give you.

## After it is green

Say the cause in one or two sentences, the command you ran, and any component that command does not reach.
