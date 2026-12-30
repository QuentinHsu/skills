# Recipes and Shell

## Core Principle

Each logical recipe line runs in its own shell. Stateful sequences must be joined into one logical line, every expansion must be quoted, and failure must abort the target.

## One Shell Per Logical Line

- Lines joined with trailing `\` form one logical line and share a shell; separate lines do not. `cd`, `export`, and shell variables set on one line are gone on the next.
- Join stateful sequences explicitly:

  ```make
  install: build
  	@set -e; \
  	dir="$(INSTALL_DIR)"; \
  	dest="$(INSTALLED_APP)"; \
  	... \
  	echo "==> 已安装到 $$dest"
  ```

- `.ONESHELL:` exists but changes behavior for every target; prefer explicit `\` joins so each recipe reads the same way.

## Failure and Output

- Start stateful recipes with `set -e;` so the first failing command aborts the target instead of being masked by a later success. Scripts use `set -euo pipefail`.
- Prefix recipe lines with `@` to silence echo, and print your own progress (`echo "==> ..."`). Do not silence stderr on important commands; suppress only known-benign noise (e.g. `lsregister ... >/dev/null 2>&1 || true` for best-effort registration).

## Quoting and Expansion

- **Quote every variable expansion** that could contain spaces or shell metacharacters: `"$(DIST_APP)"`, `"$$dest"`, `"$(HOME)/Applications/$(APP_NAME).app"`.
- Shell variables in recipes need `$$`: `$$dir`, `$$dest`, `$$other`. A single `$` is make's.
- Verify with `make -n <target>`: it prints the fully expanded recipe (except shell-only expansions) — the cheapest way to catch empty/wrong expansions before running anything.

## Control Flow

- Closers must match openers: `if … fi`, `for … done`, `case … esac`. When restructuring a block (e.g. turning an `if` into a `for` loop), remove the old closer — a leftover `fi;` after `done;` is a real syntax-error bug that only shows up at runtime. Re-read the rendered recipe with `make -n` after any block edit.
- Prefer probing over assuming: `[ -w "$$dir" ]` before writing, `[ -e "$$dest" ]` before removing, `pgrep -x` before warning about a running app.

## Privileges

- **Conditional `sudo` only.** Try the operation normally; fall back to `sudo` in the branch that needs it, and say why (`echo "==> $$dir 需要管理员权限，使用 sudo 安装"`). Never blanket-`sudo` a whole recipe.
- Use `mkdir -p` for directories; if creation fails for permissions, only then escalate.

## Destructive Commands

- Before any `rm -rf`, guard the target: `[ -n "$$dest" ]`, and refuse obviously wrong values (`/`, `$HOME`, empty). An unquoted empty variable turns `rm -rf "$$dest"` into `rm -rf ""` at best and `rm -rf` (plus following words) at worst.
- `rm -rf "$$dest"` before copying makes installs idempotent; keep it, but only ever on your own artifact path.
- Never `rm -rf` a path built from an unvalidated user variable without the guards above.
