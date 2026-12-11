---
name: benchmark
description: >-
  Measure a change and report the artifact. Use when the user asks for
  a benchmark, a speed comparison, throughput, timing, or a performance
  claim. Invoked as /benchmark.
disable-model-invocation: true
---

# Benchmark

A speed claim is a measurement you ran. No measurement, no claim.

## Artifact

Record all of these with the number:

- hardware (CPU, GPU, and the memory size when it matters)
- commit
- the exact command
- input size, dtype, and seed or flags that change the work
- warmup, separate from the timed region
- which clock (wall time, or CUDA events)
- the raw number, and the previous path's number on the same machine

Use the repo's benchmark target when it has one. Do not add a framework the task did not ask for.

## Method

One change at a time. Compare against the previous path, built at the commit you name, on the same input.

Do not quote a peak throughput, a vendor spec, or a number from memory. If you cite a published figure, give the source and mark it as cited, not measured.

A faster wrong result is not a result. Run the correctness check for this component and say whether it passed. If the GPU path was not timed because it cannot run here, say that. Do not substitute a host timing and call it the device result.

## Report

Lead with the comparison: the operation, the input size, the old number, the new number, and the hardware. Then the command. Then what you did not measure.
