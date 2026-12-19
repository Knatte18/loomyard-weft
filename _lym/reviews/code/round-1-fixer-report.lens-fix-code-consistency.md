```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1–F6 change set against its surroundings and the sets it had to cover.

**Sets left unchecked:** none. F1 and F2 each name a single missing assertion, so neither has a set to rerun. F3–F6 were rechecked.

**Findings**

1. **LOW.** `docs/research/no-fake-other-modules/mail-board.md`, the rewritten `Hubs` and `Bridge` rows (lines 12–13).
   - The fix added `rig_test.go`, but both file lists still omit users of the same stand-ins.
   - `withHubs()` is also called in `deliver_test.go:1474`, `flags_test.go:161` and `machinemail_test.go` (lines 175 and 513).
   - `withBridge(creelfake.NewBridge(...))` is also called in `tenting_test.go:276`.
   - These omissions probably predate this change set. I did not check that at the merge base.

The other rechecks turned up nothing:
- **F3:** no other dead helper in the `boardengine`, `slackengine`, `creelengine` or `boardcli` rig files.
- **F4:** `newExpectingBoard` and `newAheadBoard` already build on `newTestBoard`. `newMotifReasonBoard` loads its own `board.yaml` with a different vocabulary, so it is not the same case as `newRenameBoard`.
- **F5:** grep over `internal`, `docs`, `pattern` and `contracts` found no remaining reference to `intakestrand_test.go` in the output shown.

**Tool calls (6 of 6)**
1. `git diff` of the test declarations since the merge base: my context did not show which stand-ins and builders the branch moved.
2. Grep for dead rig helpers, `boardengine.New` sites and stale names: my context showed only some of the rig files.
3. Grep for board-builder functions in `boardengine` tests: the full set was not in my context.
4. Grep of `creelengine` rig and crosshub stand-ins, and of docs naming deleted or renamed test files: neither was in my context.
5. `crosshub_test.go` at the merge base and the `rig.client` span: needed to tell whether the inventory's spawn row went stale in this branch. It did not.
6. `newExpectingBoard` and `newAheadBoard` bodies: not in my context.

I created no throwaway repositories.
