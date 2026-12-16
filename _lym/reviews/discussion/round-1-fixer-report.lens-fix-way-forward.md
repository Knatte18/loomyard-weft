```yaml
lens: fix-way-forward
outcome: reported
```

Lens: fix-way-forward. I checked every refusal, next step, outcome and test the fix added for whether it can be reached and leads to progress.

1. **MEDIUM**: a message left in the `AUTONOMY` mailbox can never reach the fallback sweep.
   - Changed text: D5, "a message there that answers no taken-over original and is no run's post is left to the fallback sweep".
   - Evidence: the fix has the run relay read that mailbox on every tick. The sweep only moves mail that is unread or an open question (`internal/creelengine/fallback.go:65`, `isFallbackCandidate`). Once the relay has read such a message, for example the orch's reply to a module mail, it is neither, so the sweep never moves it.
   - The record should say the relay leaves such a message unread, or name another step that delivers it.

2. **MEDIUM**: a tidy line the module hands to the orch at `full` gives the orch no step.
   - Changed text: D8 Tidy, "A tidy that timed out, and a report whose list does not read, go to the orch as their line", and "the orch takes the rest of the report … as the table gives it".
   - Evidence: `tidy-remove-note` reads `module` at `full` (D4). By D6 the orch acts on a row only through a mail's instruction or its own cell. The fix states the instruction for triage hand-ons (D4, the F21 fix) but not for these tidy lines.
   - So the orch gets a timed-out tidy or an unreadable removal list with no step to remove or keep the notes. The line should carry an instruction, as the triage hand-on now does.

3. **MEDIUM**: the fold and drop of cells does not reach local layers, so a leftover cell D4 now forbids makes the config check refuse.
   - Changed text: D10, which says the fold and drop run on the hub base file, profiles and each tracked worktree beam.yaml, and skips only cells of a removed row or of `off`. D4 now closes `orch` on the `halts` cells of the module rows.
   - Evidence: `CheckAutonomyCells` (`internal/dobbyengine/autonomycells.go:244-249`) skips only `namesRemovedAutonomyRow`. It checks every other cell through `checkAutonomyCell`, so a cell such as `release-draft@halts: orch` left in a local beam.yaml fails the check.
   - The way forward is a hand edit, which `PATTERN-config-layers` rules out. Either carry the fold and drop into local layers, or skip cells D4 no longer allows the way removed rows are skipped.

4. **LOW**: D7 names no outcome for a failed mail to the orch.
   - Changed text: D7's three outcomes (started, mailed to the orch, dropped).
   - When the module's mail to the orch fails, it is unstated whether the notes are marked (and lost until `triage_wait_h`) or lined again. Today `postTriage` marks them only when the post returns no error, so the record should say a failed mail leaves the notes fresh.

5. **LOW**: D7's read bound contradicts itself.
   - Changed text: D7, "reads `lym board release-offers` … at most once a minute … a second read just before it mails an offer stays within that bound".
   - A second read within the minute exceeds "at most once a minute", so the bound as written cannot hold. It should be stated as at most two reads a minute, or as one listing read plus a re-read of each offered entry.

Tool calls:
- Read `CheckAutonomyCells` (`internal/dobbyengine/autonomycells.go`), `isFallbackCandidate` (`internal/creelengine/fallback.go`) and the fallback wiring in `internal/creelcli/daemon.go`. My context did not show which cells the check skips or which mail the fallback sweep moves.

I created no throwaway repository.
