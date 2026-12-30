# Pitfalls

Symptom → cause → fix, from real failures. Check this list before debugging a broken target.

| Symptom | Cause | Fix |
| --- | --- | --- |
| `*** missing separator. Stop.` | Recipe line indented with spaces, or a mangled `\` continuation | Recipes start with a TAB. Check continuations end with `\` and the next line is part of the same logical line |
| `make: 'build' is up to date.` and nothing runs | Target not in `.PHONY` and a file/dir named `build` (or `test`, `clean`, …) exists | Declare all non-file targets `.PHONY` |
| Variable expands to empty inside a recipe | Shell variable written with single `$` (`$dest` → make expands `$(d)est`), or make variable used where a shell one was meant | `$$dest` for shell, `$(DEST)` for make; confirm with `make -n` |
| `cd` / `export` / variable lost on the next line | Each logical line is a separate shell | Join the sequence with trailing `\` into one logical line (or `.ONESHELL`) |
| `syntax error near unexpected token 'fi'` (or `done`) after editing a block | Restructured control flow left the old closer behind, e.g. `done; \` followed by stray `fi; \` | Match closers to openers; re-read the recipe via `make -n <target>` after every block edit |
| Old/stale app version launches | Same bundle id installed in two locations (`/Applications` + `~/Applications`), or a stale LaunchServices registration | Enforce one installed location (unregister + remove the other copy on install); `lsregister -seed` after manual deletion; find copies with `mdfind` on the bundle id |
| Target keeps going after a failed command | No `set -e`; a later command succeeds and masks the failure | Start stateful recipes with `set -e;`; scripts use `set -euo pipefail` |
| `rm -rf` removes the wrong thing, or errors on empty path | Unquoted/empty variable expansion in the destination | Quote `"$$dest"`, guard `[ -n "$$dest" ]`, refuse `/` and `$HOME`; dry-run with `make -n` first |
| `Permission denied` mid-install | Copying into a root-owned directory without escalation | Probe `[ -w "$$dir" ]`; use `sudo` only in the fallback branch, with a message |
| New version installed but old behavior persists | Previous copy still running, or `open -a` resolved to the other duplicate | Warn via `pgrep -x` that a restart is needed; remove duplicate registrations (see above) |
| `INSTALL_DIR=...` override has no effect | Overriding a derived variable, or the derivation runs before the knob is defined | Override input knobs (`?=`), define derived `:=` paths after them; never override `INSTALLED_APP` directly |
| Paths with spaces break the recipe | Unquoted expansions, or unquoted call-site values | Quote every `"$(VAR)"` / `"$$var"`; quote at call sites: `INSTALL_DIR="$HOME/Applications"` |
| `~` in an override is treated literally | Shell tilde expansion does not happen inside make or in quotes | Use `$$HOME` in recipes / `"$HOME/Applications"` at call sites |
| Help text lists targets that no longer exist | Hand-maintained `help` echo list drifted from `.PHONY` | Update `help` in the same change as any target edit, or generate from `##` comments |
| Build breaks mysteriously after moving the checkout | Tool caches (`.build/`) embed absolute paths from the old location | Validate cache root before reuse (`swift package clean` when stale); `make clean` removes `.build` + `dist` |
| Parallel `make -j` corrupts an install | Multiple targets mutating the same destination concurrently | Keep a single install target; do not parallelize destructive steps against the same path |

## Pre-flight Checklist for Any Makefile Edit

1. `make -n <each edited target>` — expansions sane, closers matched, no stray lines.
2. `make help` — still matches the real target list.
3. Run the target if safe; for install/uninstall, confirm the destination path and check for duplicate bundles afterwards (`mdfind`, `pgrep -lf`).
4. Re-run is safe: every target is idempotent (`rm -rf` own dest before copy, `mkdir -p`, uninstall exits 0 when absent).
