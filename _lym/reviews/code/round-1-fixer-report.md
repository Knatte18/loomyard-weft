---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The grant's path is the resolved target as proposed, but the grant also keeps the path as named. The proposal alone cut a linked exec grant's folder from PATH and dropped the link's own place from the host inputs."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "The exemption also covers /dev/ptmx and /dev/null, not only /dev/tty and /dev/pts. Both are a terminal or a sink that the ruleset already grants, so refusing a config grant on them would be wrong."
  - id: F7
    disposition: fixed-differently
    reason: "AreaPath answers /dev/null when no directory survives, in place of a set flag and an empty PATH. A shell with an empty PATH searches its working directory, which agents write."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
---

## What changed

- F1, F9: `docs/area-contract.md` names `area.grants` in full and says any other `LYM_` variable needs an `env_keep` grant.
- F2: the Selvage split takes `paneShellLine`. No test was added: no existing test asserts the Selvage split's argv.
- F3: `resolvePathGrants` resolves links. `PathGrant.Named` carries the path as named, for the PATH cut and the host inputs. No test covers the link resolution.
- F4: the overview's area paragraph describes the grant list and the rc file.
- F5: the switch step of `TestAreaCLI` writes a file holding the switch alone, adds a hub grant, and asserts the grant stays and no default appears.
- F6: `isTerminalOrSink` decides the device exemption; the docs that described it say the same.
- F7, F8: `AreaPath` answers `/dev/null` for an empty cut. Its doc, the contract, the template comment and the kind's doc state the cut alike. No test covers the empty cut.
- F10, F12: doc comments.
- F11: `TestArea` asserts the machine record holds no id before the start. No earlier rig step writes one.
- Outside the findings: the `PATH` assertion in `TestArea` failed on this machine, because the probe pane carried the test's own `PATH` from its tmux client. It now reads the tmux server's environment.

## Red checks

- `TestAreaCLI/TheSwitchAloneIsSetFromAHostShellOverAStoppedAreaHub`: with the template written in place of the hub's file, it failed on the switch-file assertion.
- `TestArea/APaneStartsFromTheAreasShellAndTakesTheGrantList`, machine id: with the start's id write disabled, it failed with no `machine.json`.
- The same step, `PATH`: with `areaPathOf` answering empty, it failed on uncovered `PATH` entries.

Every break was restored, and `git diff` was empty afterwards.

## Gate

- Tier2 over `internal/areacli`, `internal/areaengine` and `internal/reedengine` passed on the farm host; `internal/reedengine` has not changed in behaviour since. `TestArea` skips there (Landlock ABI 3).
- Tier2 over `internal/areacli` and `internal/areaengine` passed on the farm host after the last change.
- The last local run of `TestArea` and `TestAreaCLI` on the committed code passed every test but exited 1 on the time budget of `internal/areacli` (60.2s, then 128.0s, against 60s) on a loaded machine. An earlier local run passed within it (58.9s).

## Self-check

- fix-code-correctness, BLOCKING (linked exec grant cut from PATH): fixed differently, with `PathGrant.Named`.
- fix-code-correctness, LOW (`PATH` assertion not red-checked): fixed, see Red checks.
- fix-consistency, BLOCKING (same as the first): fixed, merged with it.
- fix-consistency, LOW (two twins of the F8 wording): fixed.
- fix-proposal, MEDIUM (same as the first): fixed, merged with it.
- fix-affected-set, LOW (two twins of the F8 wording): fixed, merged with the consistency one.

## Disputed

## Deferred

## Rulings
