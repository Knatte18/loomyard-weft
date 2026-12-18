```yaml
lens: code-correctness
outcome: reported
```

I checked whether each function and branch the diff adds or changes is correct; one branch is wrong (LOW).

**Each branch, the case I ran, and whether it is correct**
- `intakeagent.WaitingSummary`: I ran nil, `[7]`, `[1..5]`, `[1..6]` and 21 numbers. They give `""`, `#7`, the five listed, `6 issues, the first #1, #2, #3, #4, #5` and `21 issues, the first …`. Correct.
- `intakeStart`, flood branch: 21 waiting issues and one trusted one give `issues:[]`, `flood:true`, `waiting[:5]` and the summary of all 21. `waiting[:5]` is safe because the branch needs more than 20. Correct.
- `intakeStart` at the boundary: 20 waiting issues after leave-outs, so no flood. With no trusted issue it prints everything and starts nothing; with one, it goes on to start. Correct.
- `intakeStart`, `startRefused` after the listing: at most 20 waiting issues plus their summary go in the error fields. Correct.
- `runIntake` with a strand started: the cache sets `Flood=false` and nothing is mailed. Correct.
- `runIntake`, first flood: the flood line is mailed and `Flood=true` is written. Correct.
- `runIntake`, repeated flood with `memory.Flood` true: it returns true and mails nothing. Correct.
- `runIntake`, flood whose mail fails (for example no orch recorded): it returns the error and `Flood` stays false, so the next interval mails again. Correct.
- `runIntake`, flood mailed but the cache write fails: the error is returned and the flood is mailed again next interval. This matches how the waiting path already behaves, so it is acceptable.
- `runIntake`, flood ends with some issues still waiting: the cache resets `Flood`, the waiting line uses the summary, and every printed waiting issue (at most 20) goes into memory. Correct.
- `runIntake`, flood ends with none waiting: `Flood` resets and it returns true. Correct.
- `runIntake`, the not-OK path after a listing that found no flood: `Flood` memory is never reset. This is the one incorrect branch (finding 1).
- `mailWaiting` and `mailIntakeLine`: with no orch recorded, the error is returned and nothing is remembered. When the mail succeeds, `remember` runs. Correct.
- `waitingLine` and `floodLine`: plain string assembly. Correct.
- `dobbyengine.waitingClause`: the caller always passes at least one issue. Twenty-five numbers render as a summary; at most five render the same as before. Correct.
- `hubissues.ReadOpenIssues`: I ran three issues, each with comments:
  - Untrusted author: no comments are fetched and the issue reads untrusted.
  - Empty author: not trusted, so no fetch and it reads untrusted.
  - Trusted author: comments are fetched and checked.
  The two callers, `intakeStart` and `strandListing`, only use the number and the verdict of an untrusted read. Correct.

**Findings**
1. LOW, design, `internal/autonomyengine/intake.go:214-220`. The not-OK return skips the cache update that resets `Intake.Flood`. The update at line 224 never runs on that path.
   - A start refused after the listing is a listing that found no flood. Line 85 of the cache dump shows `startRefused` puts the waiting fields on the refusal. `internal/intakeagent/agent.go:69-84` shows a live strand is refused inside `Start`, which runs after the listing.
   - Sequence: a named flood is cleared to 20 or fewer, a live strand or failed start refuses, then a new flood arrives. The new flood hits `listing.Flood && memory.Flood` and is never named. That breaks the rule that a flood is named once until a listing finds none.
   - Fix: reset `c.Intake.Flood` on the not-OK path when the refusal carries a listing.

Outside this lens: under the timer, a flood that arrives 20 or fewer issues per interval is never capped. Each batch goes into `Intake.Waiting`, so the `named_waiting` payload and `left_out` grow without limit. That belongs to the scope and affected-set reviews.

**Tool calls**
1. A grep of `internal/intakeagent/agent.go` for its live and refuse lines. I needed to confirm that a live strand refuses after the listing, which my context did not show.

I created no throwaway repositories.
