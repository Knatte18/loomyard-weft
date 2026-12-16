```yaml
lens: fix-proposal
outcome: reported
```

Findings (lens fix-proposal):

1. **MEDIUM** — `internal/pairteardown/teardown.go` (`Run`, the warning built when `removeRecord` fails).
   - **Summary:** The fix reuses a way forward that cannot clear a running halted-review record.
   - **Evidence:** With `DropRunRecord` set, a failed deletion now words `the pair of <slug> is removed but its run record is not: <err>; way forward: run "lym batten cleanup --apply", which removes it`. `internal/battencli/cleanup.go:592-603` (`judgeStatus`) makes only a done run a candidate. It skips every other state, running included, with `run is running; way forward: "lym batten cancel <slug>" ends it`.
   - **Case:** If the deletion of a halted review's `running` record fails (disk full, status lock), `cleanup --apply` skips it. The `cancel` step that skip names is refused, by the review's own F1 analysis (the `EntryEnded` / `done` branch in `internal/battencli/cancel.go`).
   - **Result:** The warning points the operator at a command that will not remove the record, and the run stays wedged. The `fix` key did not propose this wording. It came from generalising the cancelled-only warning text.
   - **Check not made:** I did not read `internal/battencli/cancel.go` and relied on the review's account of it.

2. **LOW** — `internal/pairteardown/followup.go` (`removeRunRecord`), the `anyState` path.
   - **Summary:** The deletion commits and pushes on the records side, and the review marked its remote effect unverified. No test covers the push, and nothing shows that origin's records branch drops the record.
   - **Evidence:** The new `RemovalSeams` row `RunningRecordIsDeletedAndTheRemovalCommittedWhenAnyStateIsAsked` checks only the local records HEAD. `SpawnStatusPush` is not asserted.
   - **Case:** If origin keeps the child's `blocked` record, `runfsm.Act` with `Halted` read from origin can still plan passes on another machine. The reviewer left this unverified, and the fix did not settle it.

3. **LOW** — `internal/beamcli/dobbydeps.go` (`tearDownLeftover`) and `Request.DropRunRecord`.
   - **Summary:** The record deletion runs unconditionally for `LeftoverHaltedReview`, after a single quiet probe.
   - **Evidence:** F3's own answer in the review says a resume that starts between that probe and `endOwnedBeforeSession` is still ended.
   - **Case:** A resumed run whose record advanced past `Run-Shed` before the teardown has its record deleted with no state check. The scenario is narrow, since the reviewed subject is gone.

F4: no findings. The reworded `PATTERN-pair-remote.md` bullet matches `settleClaim` as the review described it.

Calls made, one line each:
- `grep` over `internal/battencli/cleanup*.go` for the state constants: my context did not show whether `cleanup --apply` removes a running record.
- `Read` of `internal/battencli/cleanup.go:575-625`: to read `judgeStatus` and confirm it skips running records.

No throwaway repositories created.
