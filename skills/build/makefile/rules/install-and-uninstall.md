# Install and Uninstall

## Core Principle

One bundle id, one installed location. The same `CFBundleIdentifier` installed in two places (e.g. `/Applications/FinderX.app` and `~/Applications/FinderX.app`) creates two competing LaunchServices registrations; `open -a FinderX` may then launch the stale copy. Install targets must enforce a single canonical location.

## Diagnosing Duplicates

- Find every copy of a bundle: `mdfind "kMDItemCFBundleIdentifier == 'com.example.app'"`.
- Confirm identity and compare builds: `PlistBuddy -c "Print :CFBundleIdentifier" App.app/Contents/Info.plist`, `shasum -a 256 App.app/Contents/MacOS/App`, timestamps via `stat`.
- See which copy is actually running: `pgrep -lf AppName` shows the executable path.

## Install

- **Remove the competing copy first.** Before installing to location A, unregister and delete any copy at location B:

  ```sh
  "$(LSREGISTER)" -u "$$other" >/dev/null 2>&1 || true
  rm -rf "$$other" || sudo rm -rf "$$other"
  ```

  Print what happened (`检测到另一位置已有安装 … 已自动删除旧副本`). Silent deletion of user data is only acceptable for your own bundle at a known path.
- **Copy bundles with `ditto`**, not `cp -R`: `ditto` preserves resource forks, extended attributes, and bundle metadata on macOS.
- **Verify after copying:** `codesign --verify --deep --strict "$$dest"`.
- **Register explicitly:** `lsregister -f "$$dest"` (force re-register even if timestamps are unchanged).
- **Warn if the app is running** (`pgrep -x "$(APP_NAME)"`): the new binary only takes effect after restart.

## Uninstall

- **Idempotent:** if the destination does not exist, print `未安装：$$dest` and `exit 0` — uninstalling twice is not an error.
- Unregister (`lsregister -u`), then remove only your own bundle path. Use the same writability probe + `sudo` fallback as install.

## Registration Hygiene

- After deleting an app outside `make`, run `lsregister -seed` to rescan; stale registrations otherwise linger in LaunchServices/Spotlight.
- A build artifact (`dist/App.app`) shares the bundle id with the installed copy. Launch dev builds by explicit path (`open -n dist/App.app`), never `open -a`, to avoid ambiguity.

## General (non-macOS) Binaries

- The same invariant applies with prefixes: one canonical `PREFIX`/`INSTALL_DIR` knob, derived paths computed from it, and install targets that replace rather than accumulate (`rm -rf` own dest, then copy).
- Document the override (`make install PREFIX=...`) in `help`, and quote the knob at call sites when it may contain spaces or `~` (`INSTALL_DIR="$HOME/Applications"` — quoted, because `~` does not expand inside the Makefile).
