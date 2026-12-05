```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens on the `session-ends` poll condition in commit 542f3932d. Result: no findings.

**Per change, what it affects and whether that is covered**

1. **Stop condition of the `session-ends` poll** (`internal/testkit/tmuxrec/scenarios_test.go:148-150`)
   - **Real-tmux test** (`recordings_realtmux_test.go:77-95`): it runs `scenario.run`, then `checkListingAgrees`, then compares with the stored recording. The new condition keeps a reading only when the listing and the status both read the strand dead, which is what both checks require. Covered.
   - **Replay test** (`recordings_test.go:33-41`): `Replay.answer` (`tmuxrec.go:393-421`) answers reads in recorded order. The stored `testdata/session-ends.json` `ended` reading has both reads dead (lines 1643-1654). So the first reading the old condition stopped on also meets the new one, and the replay makes the same calls and leaves no `Remaining`. Covered, and the recording needs no rewrite.
   - **The recording in another package** (`internal/landingshed/prreview_session_test.go:36`, `recordingEnds = "session-ends"`): it reads the recording file. The diff leaves the file unchanged, so this caller is unaffected. Covered.
   - **`paneEndPolls` doc** (`scenarios_test.go:16`, "how many status reads"): each poll already took one whole reading, listing included, before the change. The doc is no staler than it was. Covered.
   - **Failure message** (`scenarios_test.go:157`, "no reading found the strand dead"): it still fits the new condition, and it prints `last`, which shows any disagreement between the listing and the status. Covered.
   - **Docs, stencils and specs:** none reference this poll, per a repository-wide grep outside `_lym`, `.lym` and `.scratch`. Nothing to update.
2. **Repository rules, PATTERN entries and commit trailers**
   - The change touches one `_test.go` file. No PATTERN entry governs a test scenario's poll condition; `PATTERN-test-speed`, `PATTERN-test-isolation` and `PATTERN-test-stand-ins` are not engaged, since the change adds no test and no stand-in.
   - The directive declares no PATTERN changes, so there is nothing to check under "Declared PATTERN changes landed".
   - The commit carries no `Pattern-Departure:` trailer, and none is needed.
   - No `Loosened-Check:` trailer is needed, because the condition gets stricter.
   - The `Root-Cause:` trailer is present.
   - No stencil changed.

**Findings**

None.

**Tool calls**

1. A repository-wide grep for `session-ends`, `paneEndPolls` and `strand dead` in Go and markdown files, outside `_lym`, `.lym` and `.scratch`. My context had no search for readers of the recording or the poll beyond `internal/testkit/tmuxrec`.

I created no throwaway repositories.
