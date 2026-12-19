```yaml
lens: fix-affected-set
outcome: reported
```

Task: the fix-affected-set lens, checking that the fix covered every member of each set-based finding.

**Left unchecked:** none. F1, F2, F7, F8 and F11 I checked against what was already in context. F4, F5 and F12 I searched again. F3, F6, F9 and F10 are not set findings.

**Findings**

1. **MEDIUM. F5 was fixed for cards 15 and 33 only; the other cut cards have the same gap.**
   - **Changed text:** the F5 change (member glyphs plus "no other external-side test is cut"). It was not applied to card 6 (`06-drift-cut.md`), card 20 (`20-orch-cut.md`) or card 25 (`25-orchcli-cut.md`).
   - **Gap:** each of these cards targets only `internal/<pkg>#`, but its package also has external `<pkg>_test` files that the target does not cover:
     - `driftengine`: `reinterpret_test.go`, with `TestDropSkipFileArguments`, `TestDropJudgeAskParentFalse`, `TestDropProfileJudgeAskParentFalse`, `TestDropRunSettingsJudgeAskParentFalse` and `TestCarryJudgeAskParentDefault`.
     - `orchengine`: `config_test.go` (the `TestLoadConfig_*` and `TestConfig_*` tests), `reinterpret_test.go` (`TestFlagRemoteControlDefault`) and `revival_test.go` (`TestStripRemoteControlArgument`, `TestRevivalFilter`).
     - `orchcli`: `notifierwiring_test.go`, with `TestRootPreRun_InstallsTheHubNotifiers` and `TestRunnerNotifiers_ResolveWithTheAskerRule`.
   - **Where it bites:** card 25 step 2 says "The source-reading tests of `notifierwiring_test.go` are judged the same way", and that file is package `orchcli_test`, outside the card's **Edit:** group. So the card names a step its targets do not cover.
   - **Fix direction:** either add member glyphs for the external tests each card may cut, or state that none is cut and drop or reword card 25's sentence.

The other sets are covered:
- **F4:** no other card's member deletions leave a test file empty without deleting it or adding a test to it.
- **F12:** the only other cited `cmd/lym` test outside the names added is `TestFarmRunRoute`, which is `//lym:guard`. The rest are guard or `//lym:only` tests, or in `farmserve`'s eleven.

Outside my lens, for the claims lens: card 6's new sentence says all four producer tests drive their producer "over the rig's fixtures". `TestJudgementGate` builds `Deps{Paths: NewPaths(t.TempDir())}` itself and uses no rig fixture.

**Tool calls**
- Listed the external-package test files of the six packages and their tests; my context held only the `beamcli` and `farmserve` ones.
- Searched `pattern/`, `PATTERN.md`, `contracts` and `doc.go` for test names of the six packages (writing and removing `.scratch/affset-names.txt` for the name list); my context held only the five `cmd/lym` names and the `farmserve` ones.
- Compared per file the tests that cards 4, 5, 17, 30, 31 and 32 delete or edit with each file's test count; my context did not hold those counts.
- Read `TestFarmRunRoute`'s doc comment and its `pattern` citation to see whether it is a guard; my context held neither.
