```yaml
lens: code-affected-set
outcome: reported
```

Lens `code-affected-set`: what the diff forces outside the lines it touches. It produced one LOW finding.

**Per change, the set found**

| Change | Set | Covered |
|---|---|---|
| `judgeHoldWrite` out of `WriteHold` | caller `WriteHold`; `testonlycode` allowlist | yes |
| `syncStepProgressed`, `owedEntryStands` | `syncBoard`, `settleOwedPush` | yes |
| `judgeRunSettingsCaller`; `refuseSandboxProfile` and `refuseBeamOrchOutsideBeam` removed | `prepareEntrySettings`; grep for the removed names returns nothing | yes |
| `splitStrandListing`, `importNextStep`, `closeRefusal` | the three intake callers | yes |
| Intake tests folded into `TestIntakeFlow` | `PATTERN-tent-exits.md` holder line repointed | yes |
| Other PATTERN holders (`agent-addressing`, `strand-broker`, `tent-exits`, `tent-git-writes`) | the names and files they cite are unchanged | yes |
| `tenting.go` and `deliver.go` pure rules | same-file callers; no new wait file for `daemon-wakeups` | yes |
| `mailrules.go` move | `verbs.go` ratchet is 1337, equal to `wc -l` | yes |
| slackengine retry and relay rules | same-file callers; `relay.go` keeps the loop | yes |
| Deleted and renamed test files and helpers | grep of `internal`, `cmd`, `pattern` and `contracts` for the old names found no stale reference; the header comments naming `rig_test.go` are updated | yes |
| Stand-ins moved between test files | `docs/research/no-fake-other-modules/mail-board.md` | **no, finding 1** |
| boardengine tier1 git calls up | `lym gate report` holds this task's `baseline raise` with its reason | yes |
| PATTERN changes and commit trailers | none declared and no `Pattern-Departure` trailer; `PATTERN.md` is untouched | yes |
| Stencil wording | no stencil changed | n/a |

**Finding 1**
- **Severity:** LOW
- **Class:** consistency
- **Location:** `docs/research/no-fake-other-modules/mail-board.md:105-110` (also lines 12–13)
- **Summary:** The stand-in inventory that `PATTERN-test-stand-ins` points to still places the moved fakes in their old test files, so a sweep task reading it looks in the wrong file.
- **Evidence:**
  - Lines 105, 108 and 109 name `inbound_test.go` for `fakeSlack`, `fakeMailbox` and `fakeHub`.
  - Lines 107 and 110 name `holder_test.go` for `fakeDialer`, `fakeSocket` and `fakeLive`.
  - The diff moves all of these to `internal/slackengine/rig_test.go`.
  - Lines 12–13 list the creelengine users of `creelfake.Hubs` and `creelfake.Bridge`. `internal/creelengine/rig_test.go` now uses `creelfake.NewHubs` and is not listed.
- **Fix:** Repoint those file cells to `rig_test.go`.

**Tool calls**
1. A grep for stale helper and symbol names, export and helper use counts, and `wc -l` of the ratcheted files. The context had no search of the moved or removed helpers and no line counts.
2. A grep of `docs` and `contracts` for moved or deleted test files, and the head of `mail-board.md`. The context had not read the inventory.
3. `lym gate report`, filtered to these packages. The context did not show whether the git-call rise had a recorded baseline raise.
4. A grep for deleted test-file names, helper use counts and the current users of the fakes. This settled the truncated results of call 2.
