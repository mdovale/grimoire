---
name: test
description: >-
  Add or change a test so it locks one behavior without weakening the
  check. Use when the user asks for a test, a regression test, or to
  lock a behavior. Invoked as /test.
disable-model-invocation: true
---

# Test

A test locks one behavior. The name says the quantity and the situation, not that something "works".

## Write it

- Assert the value the owner of that quantity promises: the number, the error code, the flag, the layout size, the printed line.
- Use the runner, the fixture style, and the tolerance type the repo already uses.
- One new behavior is one test. A neighbor you broke is a separate test, added because it failed, not because it might.
- A regression test is run against the broken code. Record that it failed, or write that you did not run it that way.
- Do not add a test the project's runner cannot execute. A manual check belongs in the owning doc, with the command and the expected result.

## Leave the check intact

Do not widen a tolerance, skip a case, delete an assertion, or edit a fixture or reference file to make a run pass. If the asserted value is wrong because the definition is wrong, stop and say so. Do not silently change the expected value to whatever the code emits.

A numeric expected value comes from an analytic result, the documented formula, or a reference implementation. It does not come from printing the function under test and pasting the output.

## Run

Run the new test, then the narrowest suite that covers the neighbors. Report the command and the result. If the suite does not reach the component, say so.
