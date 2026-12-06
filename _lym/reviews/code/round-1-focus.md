---
round: 1
focus:
  - "internal/gatecli/farmssh.go step 9 PowerShell one-liner: does it unregister both `lymfarm SSH` and any task whose action runs `lymfarm-setup.cmd` (Execute plus Arguments, regex-escaped name), name each removed, and survive a machine with no matching task, a task with no actions, and a `$ErrorActionPreference='Stop'` abort that sets `failed`?"
  - "Batch quoting in step 9 and the `{script}` placeholder: do `%`, `'`, `|` and `-or` inside the `powershell -Command \"...\"` string survive cmd.exe parsing, and does `{script}` render to `lymfarm-setup.cmd` in every place the replacer is used?"
  - "Removal of the `auto` argument: no leftover reference to `%~1`, `auto`, or an at-logon registration remains in the script, `pair.go` help text, `farmdoc.go`, `docs/gate-farm.md` or elsewhere in the repo, and the `pause` now always runs."
  - "Decision record's four bullets against the diff: one script, no scheduled task registered, each run removes earlier tasks and says which, and `docs/gate-farm.md` states the farm runs only while the keeper window is open and a reboot leaves it down."
  - "Comment and docs wording in farmssh.go, farmdoc.go, pair.go and docs/gate-farm.md: no stale 'logon task' or 'runs again at every logon' phrasing, and the `farmSetupTitle` doc comment still describes what the constant names."
  - "internal/gatecli/farm_test.go new assertions and the pair_integration_linux_test.go change: weigh them against the test-economy rules, and check the TestFarmPair edit keeps checking that a root destination is refused before anything is written."
  - "The `Root-Cause:` trailer on b87326d57: does it name the defect the diff removes, and does `_lym/landing/summary.md` claim nothing the diff does not bear out, including its Merge danger door and blast radius?"
---

Seeded from the diff stat and the decision record; the record carries only the board entry under `## Goal`, so the amended entry is the measuring stick.
