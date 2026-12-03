```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fixer carried out, looking for cases where a proposed change is wrong or breaks something else.

Findings:

1. **LOW: F11, `startOrch`'s doc comment (`internal/orchcli/start.go`).** Adding the sentence as proposed leaves the comment disagreeing with itself and with the code.
   - The earlier line still says "A live strand with a live watcher is left alone", and the added lines say a live strand failing the check is relaunched "whatever its watcher".
   - The fixer's neighbouring sentence "A listed dead strand's run is checked the same way before its resume" is wider than the code, which checks only when `st.Strand == strand.GUID`. When the state names another run, nothing is checked.
   - Fix by qualifying the first sentence ("whose account passes") and the dead-strand condition.

2. **LOW: F4, `restartForWatcher` (`internal/orchcli/watch.go`) against the `start.lock` refusal in `internal/orchcli/stop.go`.** The watcher's restart now holds `start.lock` across a withdraw, remove and session launch. `stopOrch` waits `startLockWait`, then refuses with "start.lock (...) is still held by a running `lym beam start`; way forward: rerun `lym orch stop` once it ends". The holder may now be the watcher's restart, or the `move-account` child, so the refusal can name a process that is not running. The `stopStartLockWait` comment likewise names only a bring-up.

3. **LOW: F13, the dry run before `settleRow` (`claudeengine/accountrenew.go`).** Skipping the write when the number is unchanged also skips the row update when the setting changed but the number did not.
   - Cases: `account set auto` in a prime whose row reads `B`, where the pick lands on B's number; or `set B` when A and B map to one number.
   - The row keeps the old `Value` and `Letter` until the next fresh launch, so `lym claude account show` and `HeldAccount` print the superseded setting.
   - Before the fix, `settleRow` rewrote the row here. It is display only, and the pick record the finding objected to can be avoided only by writing the row without `recordPick`.

4. **LOW: F2, `Restore` as proposed puts back `account.json` only.** `settleRow` has already written the worktree's row (and, under auto, recorded the pick) for the account the orch never moved to. After a failed relaunch the record says the old account and the row says the new one, so `account show` and the views misreport where the running orch is. The next check reads the record, so the orch is still moved later. The `AccountRenewal.Restore` doc and the summary say only "record", which is accurate.

I built no breaking case for the F1, F3, F5, F6, F7, F8, F10 or F12 changes. For F1 and F3, `CarryTranscript` searches every known config directory, so moving the record before the resume does not lose the transcript.

Outside my lens: the F7 test showed that a new beam pair starts with the prime's `beam.yaml`, including any `task_account` or `account` the prime set. That may be worth checking against the docs' "A beam below that sets no `account` of its own now follows the new value".

Throwaway repositories created: none.

Tool calls:
- `grep` of `CarryTranscript` in `claudeengine/resume.go`: my context lacked how a resume finds the source transcript after the record has moved.
