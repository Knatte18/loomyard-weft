---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The env is loaded when a check runs, through hubgeom.EnvEntries and RenameCheckRunnerWithEnv, not once at wiring: an unloadable env.yaml then fails only a symbol-Rename check, not every webster verb. The .NET build-server switches are set too, as panes and gate runs set them."
  - id: F4
    disposition: fixed-differently
    reason: "The tail is 200 bytes, not the proposed 250: the text before the output is about 340 bytes before the two glyphs, so 250 left no room. The symbol pair and card also moved after the cause, so long glyphs cannot push the output past Weaver's 600-byte clip."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

## Changes

- F1: `languageconfig.RenameChecksKeyName` renders the key name; `renameChecksKeyName` is gone from `websterengine`.
- F2: both hub wirings (`loomcli`, `webstercli`) run the checks with the `env.yaml` variables.
  The nil-`Run` fallback keeps the inherited environment.
  `envconfig`'s template comment lists rename checks among the consumers.
  I read that `webstercli` and `loomcli` both import `hubgeom`, which already imports `envconfig` and `fabricengine`.
- F4: tail of 200 bytes, pair and card after the cause, and the change description says 200.
  A long worktree path or check command can still push the end of the output past the clip.
- F5: the `ConfigTemplate` comment names the three lists.
- F6: blast radius `loom` in `_lym/landing/summary.md`; `lym loom validate-description` passes.
- F7: an exit code of -1 with no error reads "was killed by a signal".
- The way forward of a failed check also says to fix any config file the cause names, since an unloadable `env.yaml` reaches it.

Red checks, each run with its code broken and then restored:

- `TestCheckRenameTools`, long-output row: failed with the tail limit back at 1000.
- `TestCheckRenameTools`, signal row: failed with the signal branch off, reading "exited -1".
- `TestRunRenameCheck`, added-variable row: failed with the entries dropped, output empty.

The last tier 1 run, over the changed packages, the config packages and `cmd/lym`, passed with no failure.

## Self-check

- fix-code-correctness, MEDIUM, long glyphs still clip the output: fixed.
- fix-code-correctness, LOW, way forward wrong for an unloadable `env.yaml`: fixed differently, by extending the way forward.
  `env.yaml`'s own way forward can still be clipped in Weaver's reason.
- fix-consistency, LOW, build-server switches missing: fixed.
- fix-consistency, LOW, `envconfig` template consumer list: fixed.
- fix-affected-set, LOW, `RenameCheckRunner` comment silent on -1: fixed.
- fix-proposal, LOW, build-server switches missing: fixed (same as above).
- fix-proposal, LOW, way forward wrong for an unloadable `env.yaml`: fixed differently (same as above).

## Disputed

## Deferred

## Rulings
