---
name: python
description: >-
  Edit Python so annotations, NumPy docstrings, and any jitted fallback
  describe the code without changing its results. Use when writing or
  changing Python, pytest, NumPy, or Numba. Invoked as /python.
disable-model-invocation: true
---

# Python

Match the file: import style, quotes, line length, and how annotations are written (`Optional` and `Union`, or `X | Y`). Do not reformat the module to a style it does not use.

## Annotations

Annotations describe the code that is already there. They do not change defaults, control flow, or numeric results.

- `self` and `cls` stay unannotated. `__init__` returns `None` when the file annotates returns.
- An input the body passes through `np.asarray` is `ArrayLike` when the file already uses that. Concrete arrays are `np.ndarray`.
- `*args` and `**kwargs` that forward an open call are `Any`. Annotate a fixed parameter as that parameter.
- Heavy imports that exist only for annotations stay under `TYPE_CHECKING` when the file already does that.
- Do not add `mypy`, `pyright`, or a new ruff category the repo did not ask for.

## Docstrings

If the file uses NumPy docstrings, public functions keep that form. One summary line, ending in a period. Then only the sections the function needs, in this order: description, `Parameters`, `Returns`, `Yields`, `Raises`, `Notes`, `References`, `Examples`.

Every parameter except `self` and `cls` appears under `Parameters`. The documented type agrees with the annotation. Shapes are the shapes the code guarantees.

The docstring describes the code and the tests. It does not invent a formula. `Raises` lists exceptions the body raises on purpose, not errors that only escape from NumPy.

If the docstring and the code disagree about a convention or a formula, stop. Do not edit one to match the other until the owner of that quantity is checked.

## Jitted code

A jitted function and its pure-Python fallback compute the same statistic. Annotate them with the same types. Do not add an explicit JIT signature string the file does not use.

If the file postpones annotations for the JIT, keep that import first among the imports. After editing a jitted function, import the module. If the JIT rejects the annotation, remove the annotation from the jitted function and report that.

## Tests and dependencies

Use the repo's runner. Do not widen `approx` or a tolerance to absorb a systematic bias. An expected number comes from the formula or a reference, not from pasting the function's own output.

Do not add a dependency the task did not ask for.
