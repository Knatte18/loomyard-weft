```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (fix-code-correctness lens).

LOW, `internal/shuttleengine/tentingrestart.go`, `tenterAcceptsRestart` and `restartOnTentingChange`: a refusal episode is only cleared by a later check that passes.
- The episode is cleared only when a later check start succeeds, which resets `watch.refusals` and `watch.refusalNoticed`.
- Concrete case: the switch is turned on, tenter refuses (one Warn and one notice), then the operator turns the switch back off. Now `want == tented`, so `restartOnTentingChange` returns before `tenterAcceptsRestart` runs, and the episode stays open with `refusalNoticed == true`.
- If the switch is later turned on again over a config that is still refused, that new refusal logs only at Debug (`Episode.Fail` past its first tick) and sends no notice.
- The operator then gets no word of the second refusal, though the review's fix asked for a log and a notice once per episode.
- Evidence: in `restartOnTentingChange`, the line `if want == tented || !run.resumable(sessionID) { return ... }` comes before `if want &amp;&amp; !run.tenterAcceptsRestart(tenterPath)`. `logger.Episode.Fail` logs at Warn only when `failedTicks == 1` (internal/logger/episode.go:21-27).

The other changed functions and branches hold when traced:
- `checkTenterStart`: a refusal still wraps `ErrRefused` with `%w`, and the ApproveLine is still present, so the tenter_test assertion on "tenter approve" holds.
- `TentingChanged`: the check runs only when moving into tenter.
- `resumable`: it short-circuits before the idle probe and logs once.
- `relaunchUnderAccount`: the prepare error is no longer wrapped, and the audited Errorf count of 3 matches the code.
- `RelaunchStrand`: it sets `Warning` before the launch. A failed launch does not save state, so the old warning persists.
- `operatorLaunchInTenter`: its caller reuses the `err` declared earlier and returns through `output.Err`. Every return path now returns two values.
- `Confinement.Check`: it drops any inherited `TENTER_CONFIG_DIR`, then appends `c.ConfigDir` when it is set.
- `ForAgent`'s `bolt_git_common_dir` branch: it reads `dotgit.Read(boltDir)`, and the test's `.git` file plus `commondir` "../.." resolve to the temporary common directory.
- The parent's red-check run showed each added or changed test failing with its line broken: the Wait refusal row, the Warning assertion, the TentingChanged refusal row and the TestForAgent row.

I created no throwaway repositories and made no further tool calls.
