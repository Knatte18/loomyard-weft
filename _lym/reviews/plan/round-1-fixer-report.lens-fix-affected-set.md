```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the plan edits, that is, whether each set-shaped finding's fix covers every member.

Findings I left unchecked: none of the set findings (F6, F7, F8, F9, F10/F12, F13, F15). F6 was checked only at card level; I did not search for new short-cut sites inside dobbyengine.

F6, F8, F9, F10/F12, F13 and F15: no missed member found. `narrowedHarness` is not in card 7's Move list, but only its own tests in `passes_test.go` use it, so card 10's fold step covers it.

F7 (dropped checks of deleted tests) is incomplete. The fix covered only the two tests the review detailed, while card 14 deletes six.

1. **MEDIUM**, card 14 case list and the bullet "`TestBattenPreStep_RefusalKinds` … its six rows are `preStepKindOf` rows, and their texts the done-slug, cancelled-record, act-rule-wait and run-lock cases".
   - `RunOwnedElsewhereIsBootstrap` (`step_test.go`) drives the reconcile's `owned_elsewhere` verdict through `battenPreStep` and asserts `"there"` and `` `lym adopt some-beam` ``.
   - That is the owner pre-flight path, not the hand-over verdict case. No card 14 case holds it, and no `preStepKindOf` row can, since rows hold no text or wiring. I did not check whether `owner_test.go` holds it.
   - The "done-slug" case listed is "a landed run whose status file stands" (`refuseByAct`). `DoneSlugIsBootstrap` drives the other path, a `StateDone` status at `battenPreStep`'s decode switch, with no case.
   - `DecodeFailureIsUnseeded` also has no wiring case.

2. **MEDIUM**, card 14 case "a continue pass of a run its dobby does not drive refuses … and a resume of a parked run its dobby does not drive refuses".
   - `TestBattenPreRun_ContinuePass` also asserts that an admitted pass, with a pause entry covering the slug set aside, posts one detach notice and runs no reconcile, catch-up, window command or pusher start.
   - It asserts the same no side effects on a refused pass.
   - `TestBattenPreRun_ResumeParked` asserts that an admitted resume passes, that both `battenPreRun` and `battenPreStep` refuse with the same text, and that no catch-up runs.
   - None of these is a `continuePassReason` or `dobbyRunReason` row, since they are what the method does with the answer. No card 14 case names them.

3. **LOW**, card 14 "a pass that reopens nothing runs the reconcile and opens no window".
   - The deleted `NoReopenRunsTheReconcileAndOpensNoWindow` row (`reopen_window_test.go`) pins `--no-reopen`, which is checked in `battenPreRun`.
   - `windowReopens` has no input for it, so the case should name `--no-reopen`.

Tool calls (5 of 6):
- Ratchet entries and card 19: my context lacked the other ratchet lines and that card.
- Type declarations in the dobbyengine files card 7 moves from: the context held only the named types.
- `continue_pass_test.go` and `step_test.go` bodies: not in context.
- `reopen_window_test.go` table: only fragments were in context.
- Tier0 battencli tests calling the card 11 and 12 rules, and `narrowedHarness` uses: not in context.

I created no throwaway repositories.
