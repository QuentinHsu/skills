---
name: makefile
description: "Write, review, or fix GNU Makefiles: targets, variables, recipes, install/uninstall flows, and macOS .app bundle handling. Use when the user asks to add or change a Makefile, fix a broken make target, or review install logic, e.g. '写 Makefile', '规范一下 Makefile', 'make 安装失败', 'review this Makefile', 'fix the install target'."
metadata:
  author: QuentinHsu
  version: "2026.12.30"
---

# Makefile

A Makefile is a small declarative task runner, not a general scripting language. Keep the surface small: a handful of obvious targets (`build`, `install`, `uninstall`, `test`, `clean`, `help`), variables computed once at the top, and complex logic delegated to scripts under `Scripts/`.

## Core Principle

Readability and idempotence beat cleverness. A reader should be able to run `make -n <target>`, see exactly what will execute, and predict the result. Every target must be safe to re-run, and every destructive step must be guarded and quoted.

## When To Use

- Writing a new `Makefile` or adding targets to an existing one
- Fixing a broken target (`missing separator`, silent no-op, wrong expansion)
- Reviewing install/uninstall logic, especially macOS `.app` bundles
- Standardizing variable naming, help text, or target conventions across repos

## Working Mode

1. **Read the existing Makefile and the scripts it calls first.** Preserve its naming and idioms; change only what the task requires.
2. **Classify the change:** new target, recipe fix, variable change, or install-flow change.
3. **Apply the rule files below** that match the change.
4. **Verify before shipping:** run `make -n <target>` for every edited target, run `make help` if present, execute the target when it is safe, and confirm artifacts (files, registrations) match expectations.

## Rules

Detailed rules live in:

- [rules/targets-and-variables.md](./rules/targets-and-variables.md) — `.PHONY`, default goal, variable kinds (`?=`, `:=`), `$$` escaping, `help` drift
- [rules/recipes-and-shell.md](./rules/recipes-and-shell.md) — one logical line per shell, `set -e`, quoting, guarded `rm -rf`, conditional `sudo`
- [rules/install-and-uninstall.md](./rules/install-and-uninstall.md) — single installed location per bundle id, `ditto`, `codesign`, `lsregister`
- [rules/pitfalls.md](./rules/pitfalls.md) — symptom → cause → fix catalog from real failures

## Boundaries

- Do not migrate a project to `just`, CMake, or another runner unless the user asks.
- Do not add targets nobody asked for; a minimal Makefile is a feature.
- Keep recipes thin: logic longer than ~15 lines, or with its own branching/loops over data, belongs in a `Scripts/*.sh` file with `set -euo pipefail`; the recipe just calls it.
- Do not use zsh/bash-only syntax in recipes unless `SHELL` is set accordingly and the syntax is valid in that shell.
- Never run a destructive install/uninstall target just to "test" it without confirming the target location first; prefer `make -n`.

## Default Output Expectations

- Show the final Makefile diff or the changed target, not a full tutorial.
- Report which targets were dry-run (`make -n`), which were executed, and which were not verified.
- For install fixes, state the invariant enforced (e.g. "one bundle id, one installed location") and how duplicates are detected.
