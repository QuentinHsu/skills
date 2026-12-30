# Targets and Variables

## Core Principle

Declare intent once, at the top: what the targets are, which variables users may override, and which are derived. Everything below is consequences of those decisions.

## Targets

- **Declare `.PHONY` for every target that is not a real file.** `build`, `install`, `test`, `clean` collide with directories/files (`build/`, a file named `test`) very easily; without `.PHONY`, make reports `'build' is up to date` and silently does nothing.
- **The first target is the default goal.** Put `all: build` (or set `.DEFAULT_GOAL :=`) first so a bare `make` does the expected thing, never an accidental `install`.
- **Aliases are one line:** `reinstall: install`. Do not copy the recipe.
- **Name targets by verb + object** (`install-user`, `uninstall-user`) and keep a symmetric pair for every install location.

## Variables

- **Single source of truth for names and paths.** Define `APP_NAME` once and derive everything else: `DIST_APP := dist/$(APP_NAME).app`, `INSTALLED_APP := $(INSTALL_DIR)/$(APP_NAME).app`, `USER_APP := $(HOME)/Applications/$(APP_NAME).app`.
- **`?=` for user-overridable configuration** (`INSTALL_DIR ?= /Applications`). Users override the input knob: `make install INSTALL_DIR="$HOME/Applications"`. Document knobs in `make help`.
- **`:=` for derived/internal values**, defined *after* the inputs they derive from. Definition order matters: a `:=` captures values at parse time.
- **Remember precedence:** command-line assignments (`make install INSTALL_DIR=...`) beat ordinary file assignments. Overriding a derived variable (`INSTALLED_APP=...`) bypasses derivation and can desync related paths — override inputs, not derivatives.
- **`$$` escapes a literal dollar for the shell.** In recipes, `$(VAR)` is a make variable and `$$var` / `$$1` is a shell variable. Forgetting `$$` makes make expand `$v` as `$(v)AR` — usually to empty, silently (see pitfalls).
- **`SHELL := /bin/zsh`** on macOS when recipes need modern shell features; otherwise know that `/bin/sh` there is bash 3.2 in POSIX mode. Scripts called from recipes declare their own shebang and do not inherit `SHELL`.
- **Use automatic variables** (`$@`, `$<`, `$^`) only in real file targets; phony task targets should use explicit paths.

## Help Text

- A `help` target that hand-echoes the target list **will drift** from `.PHONY` and the recipes. When editing targets, update `help` in the same change, or generate it from `##` comments above targets (single source).
- Keep `help` output aligned: one line per target, variable knobs and an example override at the end.

## Delegation to Scripts

- Thin Makefile, thick scripts: recipes call `./Scripts/build-app.sh release` instead of inlining 40 lines of build logic. The script owns `set -euo pipefail`, path resolution from its own location, and artifact assembly.
- Pass configuration as arguments or environment, not by editing the script per project.
