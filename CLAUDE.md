# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A Python tool that balances chemical equations by casting the problem as a homogeneous linear system **Ax = 0** and solving it via differential evolution (SciPy). No build system or package management file exists — `numpy` and `scipy` must be available in the environment.

## Running the Tool

```bash
python3 RxnBalance_wrapper.py
```

Modify the equation string in `RxnBalance_wrapper.py` (lines 25–26) to change the input reaction. The format is `'Reactant1 + Reactant2 -> Product1 + Product2'`.

## Architecture

Two files make up the entire codebase:

- **`RxnBalance_ClassModule.py`** — defines the `RxnBalance` class with all logic
- **`RxnBalance_wrapper.py`** — instantiates the class and calls methods in order

The wrapper drives the pipeline by calling methods sequentially on the `RxnBalance` object. There is no `main()` guard; the wrapper is the entry point.

### Processing Pipeline (in call order)

1. `strip_space()` — remove whitespace from the input string
2. `input_split()` — split on `->` to produce `self.reac` and `self.prod`
3. `r_p_split()` — split each side on `+` into compound lists; sets `self.Nr`, `self.Np`
4. `create_ListOfDict()` — calls `dict_AtomMultiplicity()` per compound, building `self.ListofDict_R` and `self.ListofDict_P`
5. `input_check()` — validates atom sets match on both sides
6. `fill_emptyKeys()` — pads missing atoms with 0 so all dicts have the same keys; sets `self.Na`
7. `matrix_formation()` — builds numpy matrix `self.A` of shape `(Na, Nr+Np)` with product columns negated
8. `main()` — runs `differential_evolution` on bounds `(1, 10)` per compound; calls `dec_to_int()` to convert float solution to integers
9. `display(ans)` — formats and returns the balanced equation string

### Key Design Details

- **Coefficient search bounds** are hard-coded to `(1, 10)` in `main()`. Equations requiring coefficients larger than 10 will fail silently (wrong answer, not an error).
- **`dec_to_int()`** finds integer coefficients by incrementing a scalar `α` by `0.01` until `α * x` rounds cleanly (norm of rounding error < 0.05). This is a heuristic and can be slow or inaccurate for complex equations.
- **`dict_AtomMultiplicity()`** parses compounds character-by-character. It does **not** support parentheses/brackets (e.g., `Ca(OH)2`) or ionic notation — these are known limitations noted in the wrapper comments.
- The empty-string key `""` is explicitly deleted from the atom dict at the end of `dict_AtomMultiplicity()` as a parser artifact.
- `input_check()` calls `sys(exit)` (a bug — should be `sys.exit()`) on mismatched atoms, so invalid input will raise a `TypeError` rather than exiting cleanly.

## Known Limitations / Open Enhancements

Noted in `RxnBalance_wrapper.py` header comments:
- No support for bracket/parenthesized compounds (e.g., `Ca(OH)2`)
- No ionic compound support
- No multi-reaction support
- `sys(exit)` bug in `input_check()` means invalid input raises `TypeError` instead of exiting
