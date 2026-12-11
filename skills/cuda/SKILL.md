---
name: cuda
description: >-
  Write or change CUDA so launches are checked and the device result
  matches an independent reference. Use when editing .cu or .cuh files,
  kernels, device memory, or a GPU backend. Invoked as /cuda.
disable-model-invocation: true
---

# CUDA

Match the file: the error-check macro, the memory wrapper, the launch style, and how the host code names types. Do not introduce a second error-handling style.

## Launches and memory

Check every launch and every copy with the macro or wrapper the file already uses. Check after the call that can fail, on the path that reports it.

State who allocates, who frees, and the bounds. A buffer the kernel indexes has a count the host and the device agree on. Do not hide a size in a magic number the launch config does not use.

A race or an out-of-bounds hypothesis is checked with `compute-sanitizer` (`memcheck` or `racecheck`), using the repo's target when it has one. Do not "fix" a race by deleting a synchronization you have not shown is redundant. Show the sanitizer result, or say it was not run.

## Reference

Compare the device result to a reference this kernel did not produce:

- a CPU implementation in higher precision, or
- the existing trusted path in the repo (the other backend, the host fallback)

Generate the reference by running that path. Do not copy device output into the expected values. Do not rewrite a kernel the task asked you to call. Call it.

Report the error you measured. Do not widen the tolerance to make the comparison pass. If the repo leaves the tolerance unset until a measurement, leave it unset and report the error.

One numerical change at a time. Say which input you compared: shape, dtype, seed, and device.

## Host and device

Name the unit at the boundary. A conversion between frames or units happens in one place the reader can review.

Index spaces are explicit: which dimension is `threadIdx`, what the grid covers, and what happens when the count is not a multiple of the block size. Guard the tail.

## Build

Use the repo's CUDA configure and build. Do not invent an architecture list or a toolkit version. If the GPU cannot be run here, say the command that was not run. A host compile is not a device pass.

Do not add a CUDA library the task did not ask for.
