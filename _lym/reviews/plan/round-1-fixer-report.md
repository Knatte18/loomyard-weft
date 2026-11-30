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
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: ruling
    reason: "The parent's added entry 'Prime settings failure keeps its order and text' chose the second option: card 2's builder seam gains a Check function fabric calls before lockHubWorkspace, returning today's 'read prime settings: %w' unprefixed; carried out in card 2."
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed-differently
    reason: "The stop-at-first-name rule is the reader's, not the core rule's (each per-name field records the first name that answered), so the rows showing the second name is not asked sit in the flow's seam test TestPairTaskBranch_ReadsThePairItself, which sees the reads, and not in TestPairBranchFlow, which sees only fields."
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed-differently
    reason: "The recorder moves to internal/testkit/fabrickit as proposed, but its exclude-line check runs git through internal/gitkit and its stamp check reads internal/hubreconcile, both outside the kit's import set that TestEnforcement_FabrickitLeafOnly holds (internal/testkit/enforcement_test.go:101-112), so the recorder takes caller-supplied checks; the fabricengine test types and helpers are deleted rather than edited, and the stamp assertion that stays-side subtest reads moves to the fabriccli test."
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
  - id: F18
    disposition: fixed
  - id: F19
    disposition: fixed
  - id: F20
    disposition: fixed
---

# Plan round 1: fixer report

## Changes

- **F1** (cards 8, 9, 11, overview):
  - Card 8's `runAdd` paragraph now says `addSteps` keeps the first failed action's error in a `failure` field that is set once and never overwritten. `runAdd` returns that error, with today's wrapped text and identity, whenever `AddVerdict` reports a failure, and `AddVerdict` returns only the stop kinds.
  - Card 9's `runCheckout` returns the kept error after the inverse switches. Card 11's `ActionHubTeardown` runner hands `teardownHub` the error `cloneSteps` kept as its cause.
  - `keepingLastError` is dropped from the Uses lists of cards 8, 9 and 11.
  - The overview's rollback bullet says each flow keeps and returns the first failure.
  - After the self-check: the runners for store gc, hook install and the seam call now log a failure and return nil, as today's code does. So no failure the flow goes on past is ever the kept error (cards 8 and 11), and the flow row for "store and hook failures read past" is gone.
- **F2** (card 8, overview):
  - The rollback is keyed on the code worktree add's runner having recorded the creation. A failed add that created nothing ends with the regeneration alone.
  - New `TestAddRollback` row: a code worktree add that creates nothing answers only the regeneration.
  - The overview states the one exception to "the inverse of every action that ran". The self-check had the bullet keep checkout's unconditional switch back.
- **F3** (card 8): the hook fires at the end of the code worktree add's runner, after the tokens and the creation are recorded.
  - Card 8's Tests name `AddFailedByTheHookStillRegenerates`.
  - After the self-check, that subtest gains an `errors.Is` assertion on the injected error. It is a plan change and was not red-checked: this round changes only the plan, and no code exists to break.
- **F4** (card 2): `checkPrimeWriteFailure`, `checkPrimeSettingsReadFailure` and `checkSkipsTrackedVSCode` are on the Edit list and install `&Workspace`.
  - The review's unverified fact was read: `seed` writes the worktree config before the regeneration (`internal/ideengine/spawn.go`). The planted directory may therefore fail through Spawn's own write first, and the check's assertions hold either way. The card says so.
- **F5** (card 2): `FailedRegenerationWarnsAndLeavesTheVerbResultAlone` now installs a builder whose `Build` fails, keeps its assertions, and restores the echo builder before its reconcile.
  - After the self-check: `RecordsAWriteOnlyWhenTheBytesChange` drops its prime-settings step (`hubworkspace_integration_test.go:680-688`). That step's splice rule moves to the IDE module's rows.
- **F6** (card 2): `readWorkspaceFolders` keeps reading the written file and decodes the echo JSON. Only `TestAnchorChange`'s layout subtest asks `HubWorkspaceFilesForTest`.
  - After the self-check, `assertFoldersAndNoPortals` is off the Edit list, since it no longer changes.
- **F7** (card 2): `WorkspaceBuilder`'s doc states the `Build` contract, a JSON object whose first line is a bare `{`.
  - The echo builder encodes with `json.MarshalIndent(file, "", "  ")`, `markBeamWorkspace` keeps its prefix splice, and `TestBuildWorkspaceFile` gains a row for the first line.
- **F9** (card 3): `cloneHubResetRealHubCase` is on the Edit list and calls `fabricengine.CloneHub`, and `livestate_verbs_test.go` drops `internal/fabriccli`.
  - The Intent names the search without the file-name filter, each other hit, and the part that hit belongs to. The self-check corrected the `spawn_status_integration_test.go` sentence: that file does drive the CLI's add.
- **F10** (card 6): each per-name field records the first name that answered and stops there, as today's loops and `firstOnOrigin` do. `FieldPairOtherPrefix` lists the records origin only after a code-origin match. Fixed differently; see the frontmatter.
- **F11** (card 7): adds `AddParentFacts.HeadRead`. The HEAD refusals apply only once it is set, and a new row covers a forkable parent's first call.
- **F12** (card 2): `TestBuildWorkspaceFile` is not parallel at its top level. Its `LymBinary` rows run sequentially with the restore on `t.Cleanup`, and the other rows run as one parallel group.
- **F13** (card 3): the recorder, its event type and three helpers move to `internal/testkit/fabrickit`, whose `doc.go` is extended. Fixed differently; see the frontmatter.
  - After the self-check:
    - A Delete list now covers `fakeWorktreeSeam`, its methods, `recordedEvent` and the three helpers.
    - The made-before-the-walk assertion (`worktreeseam_integration_test.go:223`), whose subtest stays in fabricengine, moves no looser to the fabriccli test, so the stamp check really sits only on the fabriccli side.
- **F14** (card 9): the empty-marker and move-record subtests stay only for the disk read each one alone pins, and the change description names those reads. The review's unverified fact stays unverified, and the card says so.
- **F15** (card 6): four read-order rows of `TestPairTaskBranch_ReadsThePairItself` are cut and become flow rows. The kept rows are listed with the read each one pins, after reading the test.
- **F16** (card 8): `AddRule`'s order splits the two probe errors around the records-not-live stop, and a `TestAddFlow` row covers it.
- **F17** (cards 7, 10): `WayForward` starts with `way forward: `, citing `internal/fabriccore/pushside.go`. `requiredseam.go` sits in `internal/fabriccore`, not `internal/fabricengine`. Cards 7 and 10 also have rows for the printed message.
- **F18** (card 8): `internal/fabriccore#ActionWorktreeAdd` is on the Edit list. The Intent says its kind comment names `SHA`; the self-check moved that sentence out of the action list.
- **F19** (card 11): `FieldCloneHub` reads `checkResetTarget` only in the two-argument and one-repository forms, and a new row covers a one-argument `--reset`.
  - After the self-check, the card also says the one-argument form's reset-target refusal still comes through `resetHub` (`clone.go:937-938`).
- **F20** (card 8): `pattern/PATTERN-shed-driver.md` is on the Edit list, with the reworded background line.

`lym loom validate-plan` returns `ok: true` after the last edit.

## Self-check

- fix-consistency, MEDIUM, card 3 target lists miss the replaced helpers: fixed (Delete list added).
- fix-consistency, LOW, card 2 lists `assertFoldersAndNoPortals` as an Edit target: fixed (entry removed).
- fix-consistency, LOW, card 8 claims the hook subtest checks the error's identity: fixed (the subtest gains an `errors.Is` assertion).
- fix-consistency, LOW, card 8 kind-comment sentence spliced into the action list: fixed (moved to the Intent).
- fix-claims, MEDIUM, card 3 stamp check placed on the wrong side: fixed (the `:223` assertion moves to the fabriccli test).
- fix-claims, MEDIUM, card 3 "none of those five drives a verb this part moves" is false: fixed (sentence corrected).
- fix-claims, LOW, card 11 one-argument reset refusal through `resetHub` left unsaid: fixed.
- fix-proposal, MEDIUM, the kept first error would be a read-past failure's: fixed differently. The read-past runners return nil, as the lens's second option has it, and the read-past flow row goes.
- fix-proposal, LOW, the overview rollback rule contradicts checkout's unconditional switch back: fixed (the overview keeps "every action that ran" and states the one exception).
- fix-proposal, LOW, nil `Check` left undefined: fixed (a nil `Check` is skipped).
- fix-affected-set, MEDIUM, `RecordsAWriteOnlyWhenTheBytesChange`'s prime-settings step: fixed (step dropped and its rule placed).

## Disputed

None.

## Deferred

None.

## Rulings

- **F8**: the parent's added entry "Prime settings failure keeps its order and text" says card 2 keeps today's order and message for an unreadable prime settings file, through a builder check function fabric calls before `lockHubWorkspace`.
  - Carried out in card 2:
    - `WorkspaceBuilder` gains `Check func(primeAnchor string) error`, run before the lock and skipped when nil, with its error returned unprefixed.
    - `ideengine.CheckPrimeSettings` is created, returning `read prime settings: %w`, and `ideengine.Workspace` sets it.
    - A new `TestRegenerateHubWorkspace` subtest shows a failing `Check` records no lock-file entry and writes no file.
    - `TestBuildWorkspaceFile` gains the `CheckPrimeSettings` row.
  - Not flagged to the parent: the ruling is neither mistaken nor redundant.
