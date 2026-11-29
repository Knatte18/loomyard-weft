```yaml
lens: fix-claims
outcome: reported
```

Task: check that every claim the fix added or rewrote holds against the code at HEAD.

**1. MEDIUM.** D7, "They drive it over a `fix-review-approved` world; no config skips the fix review."
- The claim is false. The fix review runs only over a fixer change that exceeds a cap.
- `internal/landingshed/finalize.go:1441-1443` computes `capReason := FixCap{MaxLines: fz.deps.Config.FinalizeFixMaxLines, IsTestFile: fz.deps.IsTestFile}.Exceeded(change)`. When `capReason == ""` it returns `letThrough(rec)` before `runFixReview` (`:1455`).
- So `landing.finalize_fix_max_lines` is a config that keeps a fixer change off the review.
- Skipping the review may change what the rows pin. That would be the honest reason to choose the scenario, but "no config skips" does not hold as written.

**2. MEDIUM.** D3, "the files under the session's own transcript directory and its registry entry, both named by the recorded session id".
- This contradicts D4's new bullet, "the registry file name and the pid, from the recorded pid that the process seam answers".
- It also contradicts the code. The registry is every `.json` file under `<config>/sessions` (`internal/shuttleengine/claudeengine/resume.go:153-161`, `:300-326`). Each entry carries a `pid` field (`resume.go:32`). The session id is a field of the entry, not its file name.
- The bound should name the registry entry as the one whose content names the recorded session id, or whose file name is the recorded pid, as D4 says. "Both named by the recorded session id" holds for the transcript alone.

**3. LOW.** D4, "transcript timestamps stay as recorded, and the interrupt reader reads them only when a turn was interrupted" (taken over from the reviewer).
- The reader is not gated on an interrupt. `internal/shuttleengine/sessionread.go:183-184` calls `prober.TurnStartInterrupt(*newestTurnStart)` whenever a turn start exists. That scans the transcript every time (`claudeengine/prober.go:74-82`).
- What may hold is that its time only matters when it reports an interrupt. I did not read `newestEntryInterrupt`, so that is unverified.

**4. LOW.** D7, "Rows on `spentFixerSeats` … With one fix attempt each, these rows pin the fixer's spent end".
- `ACulpritLeaderWithNoAttemptLeftStopsWithNoFixer` also uses `spentFixerSeats`, but with `deps.Config.FinalizeFixAttempts = 0`. It asserts `seats.runs != 0` fails (`finalize_queue_integration_test.go:1867-1876`).
- That row runs no session and pins the "spent every attempt" stop, not the fixer's spent end. Under D7's other bullet it belongs to the no-recording world, and the bullet reads as covering it.
- The spent-end claim does hold for the one-attempt rows. `fixerrun.go` `judge`: a parsed non-escalate report, then a failing gate with `s.rec.Spent >= s.cap`, gives `fixerEndSpent`.

Tool calls:
- grep and `sed` of `internal/landingshed/finalize.go` around `runFixReview`: my context had only lines 1455-1495, not the cap condition that gates the review.
- `sed` of `internal/landingshed/fixerrun.go` `judge`, grep of `TurnStartInterrupt` in `claudeengine`, grep of the registry fields in `resume.go`: my context lacked the fixer's end judgement, the interrupt reader's body and how registry entries are named.
