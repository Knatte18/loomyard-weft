---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The fix offered a revert if the tier passes without the isolated ssh, or else a summary line. I could not show the tier passes without it, since the change was made as a fix for this host, so I kept the change and added the summary line to _lym/landing/summary.md's Tests section. The line names the change and what the isolated ssh keeps out, the host's own ssh config."
---

## Changes

- F1, `b3dba1399`: `TestStartScript/AnInstalledServerOfAnotherBuildTakesTheHubsBuildUnlessTheFarmRefusedIt` now renames a probe-passing stub over the installed server while the second start's server runs.
  It starts the script again, waits for it to exit 0, and asserts the installed server still holds the stub and the previous server still holds the older build.
  Red-checked through `lym gate test ./internal/gatecli --tier 1 -- -run TestStartScript/AnInstalledServerOfAnotherBuild`, with `if flock -n 9; then` in `unlocked` changed to `if true; then`:
  the test ran and failed at its installed-server assertion, the installed server holding the fetched build.
  The break is restored and `git diff` showed only the intended changes before the commit.
- F2 and F3, `70b5a3c74`: in `startScriptRun`'s fetch-first block the script keeps `probe`'s status.
  A pass that cannot be installed sets `uninstalled`, and the final stop names that the fetched build could not be put in place.
  A failed probe prints "so an installed one starts instead" only when an installed or previous server is executable.
  With neither, status 2 stops with the machine-failure message and `machine_exit`.
  The `startScriptRun` comment and the rendered script's header comment describe the new order.
- F4, `bb8a24a54`: `FarmServerLockName` and `FarmPreviousServerName` comments name the start script's use of each.
- F5: no code change; `_lym/landing/summary.md` gained the `TestFarmPair` ssh-isolation line, and `lym loom validate-description` accepts it.
- Self-check finding, `ed0da83d5` and a summary edit: `docs/gate-farm.md` and the summary's "What changes" name the machine-failure stop of a fetched build with no installed or previous server.

No gate run covers F2: it is not a coverage gap, and the only test of the changed block, `TestStartScript`, passed after the change.

## Self-check

- fix-code-correctness: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.
- fix-consistency, LOW, the summary's "What changes" left the fetch fallback unqualified: fixed.
- fix-consistency, LOW, `docs/gate-farm.md`, the package doc and the help text omit the new stops: fixed in `docs/gate-farm.md`;
  the package doc and the help text keep to the happy-path order, and the stops are in the doc that describes the script's outcomes.

## Disputed

None.

## Deferred

None.

## Rulings

None.
