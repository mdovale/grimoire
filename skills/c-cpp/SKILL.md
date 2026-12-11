---
name: c-cpp
description: >-
  Edit C or C++ to match the file, keep shared layouts checkable, and
  build with the repo's command. Use when writing or changing C, C++,
  headers, or CMake targets. Invoked as /c-cpp.
disable-model-invocation: true
---

# C and C++

Match the file you are editing: language standard, error policy, indentation, and naming. A new file copies the neighbor it will live beside.

## Errors and types

Follow the file's error policy. If the file returns `false`, `0`, or an empty object, do not introduce exceptions or a new status type in that file.

`auto` is for a type the initializer already names (`cast`, `new`, `make_unique`, iterators). Write the type when the reader needs it. Qualify a deduced pointer: `auto*`, `const auto*`.

## Comments and constants

A comment sits above the declaration, in one or two sentences. Name the guarantee and the failure.

A new constant that protects a layout, a protocol, or a capacity gets a comment that says what breaks if it changes. A layout constant also gets a `static_assert` on `sizeof` or `offsetof`.

## Shared layouts

A struct that crosses a process, a shared-memory region, a file, or an FFI boundary stays free of pointers and standard containers. Do not "improve" an existing shared struct by adding either. Local C++ in the same file may use the containers the file already uses.

Both sides of a layout change ship together, with the doc that owns the layout and a test that locks the size or the offsets. Follow the contract skill when it is attached.

## Build

Use the configure, build, and test commands the repo documents. Do not invent a generator, a standard, or a sanitizer build the repo does not have. If the documented command is missing, say so.

When the bug is memory or undefined behavior and the repo has a sanitizer target, run that target. Report the stack. Do not silence the diagnostic, and do not leak the allocation to make it disappear.

Do not add a dependency the task did not ask for.

## Done

Run the repo's test command. If it does not build the binary you changed (a plugin, a firmware image, a separately compiled tool), say that the command did not reach it.
