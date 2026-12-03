```yaml
lens: fix-consistency
outcome: reported
```

Task: checking that the F1–F13 change set agrees with its surroundings.

**Findings**

1. **LOW: `restartForWatcher` (F4, `internal/orchcli/watch.go`) against `internal/orchengine`'s restart contract, which was left as it was.**
   - `orchengine/restart.go:16-20` says each restart "returns the state it saved on the new strand" and "A restart removes the old strand before it launches, so a failed one leaves no strand to go on with." `orchengine/doc.go:230-231` says "a failed restart has removed the old strand and ends the watcher".
   - The new closure can return the persisted state with nothing relaunched. It can also fail before any removal, at the lock, `LoadState` or the strand listing.
   - On a dropped restart, `restartOnTurnEnd` still logs "restarted the orch's session". On those early failures it logs "failed after its old strand was removed".

2. **LOW: the `start.lock` holder texts (F4), whose twins were left unchanged.**
   - The watcher's own restart now takes `start.lock`.
   - `internal/orchcli/stop.go:96` ("It waits for a running bring-up") and its refusal at `stop.go:106` ("still held by a running `lym beam start`") name only a bring-up. So does `startLockHeldHint` in `status.go:77` ("a `lym beam start` or `lym orch stop` is running").
   - A `stop` that times out behind a watcher restart's launch would name the wrong holder.

3. **LOW: the dead-strand check wording (F3).**
   - `startOrch`'s doc, `orchcli/doc.go` ("A listed dead strand's run is checked the same way before its resume"), `docs/reference/claude-accounts.md`, `moveAccount`'s doc and `_lym/landing/summary.md` all say any listed dead strand is checked.
   - The code checks only when `st.Strand == strand.GUID` (the `StartRelaunch` branch in `start.go`). A state that names another run resumes `st.RunDir` unchecked.

4. **LOW: mid-phrase line breaks in new comments, against the repository's semantic-line-break rule that recent commits on this branch enforced.**
   - `accountkeeper.go`, `AccountRenewal.Restore`: "for a caller whose resume of the run never replaced / the session still running on the old account".
   - `start.go`, `startOrch`'s doc: "is relaunched with a resume / on the account the setting resolves to now".

Outside my lens: the F7 test comment says a new beam pair starts from the prime's `beam.yaml`, inherited `task_account` included. If production pair creation does the same, the docs' "A beam below that sets no `account` of its own" deserves a look. This predates the fix.

Tool calls:
1. One `grep` over `internal/orchengine/{doc,watcher,state}.go`, `docs`, `contracts` and `pattern` for restart, `start.lock` and `OwnTaskAccount` text. My context held `restart.go` but not the package doc or the other mentions.

I created no throwaway repositories.
