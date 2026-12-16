```yaml
lens: bound-breaker
outcome: reported
```

Task: attack the record's claims, bounds and guards (lens: bound-breaker).

**Claims attacked**

| Claim | Result |
| --- | --- |
| D2: the arbiter's accept of an all-deferred round is "as at `full` today", and `halts` is where it newly opens | **broken (B1)** |
| D2: the list of what a hub at `halts` sees change | **broken (B1)** |
| D2: the knock-off post always goes out, and the orch also gets the line while Slack is off | held |
| D2: the hard cap's extra round, rulings and hand-back run "as at `full` today" | held |
| D2: `Settle` answers `halts` and `full` alike | held |
| D2: an unanswered judge's ask halts the run | held |
| D1: three rows move to the orch, and an unread level reads no override | held |
| D3: the hard-cap hand-on, and no Go refusal left on the accept | held as stated |
| D4: an override can take the note path from the module and give it to the operator | **broken (B3)** |
| D4, D8: release judged per note, as `triageReleases` does | held |
| D5: creel lets only the holder answer, settle or mark | held |
| D5: no new run post reaches the mailbox after the upgrade | **broken (B9)** |
| D5: the run relay reads no other `AUTONOMY` mail and leaves it as creel holds it | **broken (B9)** |
| D5: carrying `Offered` means no standing draft is offered again | **broken (B5)** |
| D6: the unscoped name reads as no run agent, no orch and not the operator | held; `Parse` gives role `AUTONOMY`, no slug |
| D6, D7: a dropped line's notes stay fresh | held |
| D7: a dobby that restarts mid hand-over marks nothing | held; the standing record guards an agent that did start |
| D8: the caller can only start over *more* notes than the dobby's line | **broken (B2)** |
| D8: an owed hand-on is never overwritten | held, but it weakens the write guard **(B6)** |
| D8: failed conclusions go to the orch "on each conclusion attempt" | **broken as a bound (B4)** |
| D8: failed issues stay left out until a listing no longer shows them open | **broken (B7)** |
| D8: each waiting issue is named once | **broken (B7)** |
| D8: `revised` detects a changed entry | held; `scopeChanged` covers all but status and dates |
| D8: the re-check stops the removal of a changed note | held, bar the gap between `get` and `remove` |
| D10: the level rename per place, and the fold in tracked beam files | held |
| D10: the `drift.judge_ask_parent: false` carry reaches every place, once | **broken (B8)** |
| D10: one notice names every change | **broken (B10)** |
| Constraints: creel post flag, no triage verb, `stall-watch-fixes` overlap | held |

**Findings**

**B1 — BLOCKING, design, `decision-record.md:58-62` (also 88-97, 401)**
- **Summary:** D2 has the budget rule backwards. The all-deferred accept is open at `halts` and closed at `full` today, so the change widens the arbiter at `full`, and neither the record nor D10's notice says so.
- **Evidence:**
  - `internal/stopclass/actions.go`, `ActionBudgetAccept`: `halts: VerdictLym, full: VerdictNone`.
  - `internal/arbiterstop/budget.go:41-55` closes the accept on any verdict but `lym`.
  - The board entry's "Seen" says the same: on at `halts`, off at `full`.
- **Counterexample:** at `full`, a round past its budget has its only BLOCKING finding deferred. Today the arbiter must continue or hand on; after the change it may accept.
- **Second half:** what does change at `halts` is missing from the list. `blocking-escalate` is `none` there. `SpentBudgetEscalates` (`internal/loomcli/wiring.go:941`) therefore reads false, and a perch without `blocking_escalates` can auto-accept over an open BLOCKING finding by the soft-cap rule (`bouncer.go`, `settleUndecided`). After the change that round escalates.
- **Fix:** state the accept as new at `full`, with its bound. State the escalation as new at `halts`. Correct the halts list and the notice, and name the widening at `full` in both.

**B2 — BLOCKING, design, `decision-record.md:253-257`**
- **Summary:** `lym board triage start` refuses a note titled `Decision for <slug>:`, but the dobby's own triage line can list one. Every triage line at that level is then refused while the note stands.
- **Evidence:** `NoteView.covered()` (`internal/dobbyengine/triage.go:104-122`) has no title check; only `sweepCandidates` has one (line 391). `postTriage` lists every covered note that is not held, seen ones included.
- **Counterexample:** a `Decision for x:` note labelled `enhancement` at `full` is covered. The verb refuses, D6 treats that as a failed verb, and the line goes to the orch. This repeats on each later line until the note goes, so the triage agent never starts. Today the agent just leaves the note out.
- **Same cause:** a note parked, promoted or removed between the dobby's read and the verb's re-read also fails the whole line.
- **Fix:** have the verb leave out each note it may not take, print those it left out, start over the rest, and refuse only when none is left.

**B3 — MEDIUM, design, `decision-record.md:144-146, 152-153, 252`**
- **Summary:** an `operator` override on `note-to-task` is bypassed on a line of mixed notes, because the failed start hands the whole line to the orch with the instruction to make the tasks.
- **Evidence:** `postTriage` groups notes by `note.Level` alone, while overrides sit per note in `NoteView.Cells` (`triage.go`). A root-driven beam has its own `beam.yaml`, so one line can mix cells.
- **Counterexample:** notes A (shipped cell) and B (`note-to-task@full: operator`) are both at `full`. The verb refuses over B, and D4's failed-step mail "gives the orch the step for that line's notes", B included.
- **Fix:** split lines by the resolved `note-to-task` cell, or have the failed-step instruction keep each note whose cell reads `operator` with the operator.

**B4 — MEDIUM, design, `decision-record.md:248-249`**
- **Summary:** mailing the orch "on each conclusion attempt" has no bound, so one standing fault mails it on every dobby tick.
- **Evidence:** `concludeTriageAgent` runs every tick from `runTriage`. Today a failure is logged once per episode through `stepFailed`, and a report that does not read waits for the deadline because it may be caught mid-write.
- **Counterexample:** the board does not read for an hour, so the orch gets a mail per tick, each telling it to make tasks from the same notes. A report caught mid-write also triggers one while the agent is still working.
- **Fix:** mail once per record, mark it on the record, and keep the mid-write wait until the deadline.

**B5 — MEDIUM, design, `decision-record.md:172, 265-267`**
- **Summary:** "so it offers no standing draft again" is false, since the carried `Offered` values are digests and the new comparison uses `revised`.
- **Evidence:** `offerFingerprint` in `internal/autonomyengine/release.go` stores 16 hex digits of a SHA-256. A `revised` time never equals that, so every standing draft is offered once more after the upgrade. `Pending` has the same mismatch, so its waits restart.
- **Fix:** state how a carried digest converts, for example by treating an entry with an old digest as offered at its current `revised` on the first read.

**B6 — MEDIUM, design, `decision-record.md:241-246`**
- **Summary:** keeping the triage record while a hand-on is owed reopens the board's write guard for an agent that has ended.
- **Evidence:** `endTriageAgent` (`internal/dobbyengine/triageagent.go`, end of file) removes the record so that "the board refuses any later write of the strand", because `StopStrand` may fail. `checkTriageStrand` (`internal/boardengine/triageguard.go`) passes any strand the record names.
- **Counterexample:** the stop fails and the orch is down for an hour. The record stands with its release flag set, so the strand can still make and release tasks from notes already being handed on.
- **Fix:** have the guard refuse once the record carries an owed hand-on or an ended mark, and state that in D8.

**B7 — MEDIUM, design, `decision-record.md:270-273`**
- **Summary:** the module cannot keep the failed-issue or waiting-issue memory from what `lym board intake start` prints.
- **Evidence:** `intakeStart` (`internal/boardcli/intakestart.go:117-175`) prints only the issues it takes and `waiting`. It also puts every untrusted issue into the agent's record, where `listIntake` today leaves out those already named.
- **Counterexample, failed issues:** #7 is left out, so the printout lacks it. The module reads it as closed, drops it, and the agent takes it again at the next interval.
- **Counterexample, waiting issues:** #9 is named once, and then again in every later agent's conclusion line through `record.Waiting()`.
- **Fix:** have the verb also print the left-out issues still open, and take the already named waiting issues so the agent's record omits them.

**B8 — MEDIUM, design, `decision-record.md:323-327`**
- **Summary:** a carry that runs once behind a marker misses any worktree that walk did not reach, and the leftover `false` then silently turns the parent's agreement off.
- **Evidence:** the comment on `RenameWorktreeValues` (`internal/dobbyengine/reinterpret.go`) says a once-per-hub or once-per-machine marker "would pass over a worktree". `reconcileWorktree` also skips one that is mid-merge.
- **Counterexample:** a worktree is mid-merge at the marked walk with a tracked `judge_ask_parent: false`. At `halts` and `full` today `ApplyAutonomy` forces it to true; afterwards its judge asks no one and stores its rulings.
- **Fix:** mark each worktree on its own, or write the marker only once every worktree was reached, and say which.

**B9 — LOW, consistency, `decision-record.md:175-179`**
- **Summary:** two of D5's mailbox claims do not hold on existing code.
- **Old tick record:** the one left on disk stays fresh for up to `StaleAfter`, five minutes (`internal/autonomyengine/paths.go`). An older binary can still route a post to `AUTONOMY` in that time. If the taken-over record holds no entry, no one reads the post until creel's fallback moves it to the orch. Removing the old tick record at takeover closes this.
- **Mailbox read:** `GoClient.ReadAll` (`internal/creelcli/goclient.go:166`) acknowledges all unread mail together, and `Store.Read` filters by sender only. Leaving other mail "as creel holds it" needs a read creel does not offer.

**B10 — LOW, consistency, `decision-record.md:328, 427`**
- **Summary:** one notice naming every change is not what the walk produces.
- **Evidence:** `internal/hubreconcile` mails separately from `notifyReinterpretations`, `notifyMovedKeys`, `notifyCarried` and `carryMovedRunSettings`, and the local carry runs per machine.
- **Fix:** say the walk's notices together name each change, or name the new step that joins them.

**Tool calls (3)**
- `internal/creelcli/goclient.go` `ReadAll` and `internal/creelengine/verbs.go` `Read`: whether a program can read part of its mailbox; the bodies were not in context.
- `internal/agentname` `Parse` and the uses of `Revised` in `internal/boardengine`: how the board judges `<shortname>:AUTONOMY`, and what bumps `revised`; neither was in context.
- Uses of `Decision for ` and of `blocking_escalates`: whether another filter covers decision notes, and which perches set the escalation; my context had only part of each.

I created no throwaway repository.
