```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, find what calls, reads, asserts or describes it, and report any member the diff leaves wrong.

**Affected set, per change:**

- **`sweepOrphans` takes a new `keep` parameter.**
  - Callers: `run.go:1339`, plus the tests `rundir_test.go:335`, `rundir_test.go:389` and `enginedispatch_test.go:352`. All are updated.
  - Doc comment: updated at `rundir.go:392-393`.
  - Pattern doc: `pattern/PATTERN-shuttle-provider-seam.md:96-98` covers only the relaunch keep and lists no other keep rule, so it is not made stale.
  - Covered.
- **`sweepOrphansOpportunistic(resumeRunDir)`.**
  - Its only caller is `run.go:676`, which passes the resume run directory.
  - The doc comment is updated.
  - The comment "Read before the sweep, which may remove the predecessor's directory" (`run.go:~657`) is still true, because a start that only carries instructions still sweeps that directory.
  - The `crashresume.go:75`, `relaunch.go:49`, `accountrelaunch.go:339/345`, `loomshed/samplersession.go:221` and `landingshed/prsession.go:80` resumes now keep their directory too. None of their comments said otherwise, and none mentions the sweep.
  - Covered.
- **`resumeOrch` takes a new `runDir` parameter.**
  - Its only caller is `start.go:826`.
  - The test fake `fakeStarter` is updated, and `TestStart_ResumesTheRecordedSession` asserts `ResumeRunDir`.
  - Covered.
- **`startedSession.RunDir`.**
  - Its writers are `runnerSessionStarter.StartSession` (`start.go:205`) and the test fake.
  - Its reader is `relaunchStrand` (`start.go:805`).
  - Covered.
- **`State.RunDir` (JSON key `run_dir`).**
  - Writers: `relaunchStrand:805` sets it and `adoptStrand:959` clears it.
  - `ResetForFreshLaunch` (`state.go:492`) and the watcher reset (`watcher.go:941`) keep it. Both resets keep the same strand or the caller sets the field, which is correct.
  - `recordSessionID` (`watcher.go:444`) changes only `SessionID`. That is right, because `/clear` keeps the same launch and therefore the same account.
  - Reader: `launchOrch:826`.
  - Views: `lym orch status` (`status.go:52-70`, Long text `:159`) and `beamcli/orchview.go:20` expose `session_id` but not `run_dir`. They are curated views and no rule requires every key, so this is not a finding.
  - Docs: the `orchengine` package doc (`doc.go:245-246`) and the field's own doc are updated.
  - Decoding an older state file with the key missing works, because the key is optional, which fits PATTERN-tolerant-records.
  - Covered.
- **Package doc for `ResumeRunDir` (`shuttleengine/doc.go:133`).**
  - Updated.
  - `spec.go:88-91` says "Empty when the session was not run by a run of this machine". The orch still leaves it empty for a bound strand and for an older state file. That gap predates this diff and the diff narrows it, so I am not raising it.
- **Commit messages.**
  - Both commits carry a `Root-Cause:` trailer that names the defect the diff removes.
  - No commit carries a `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed.
- **Declared PATTERN changes.** The directive declares none. **Stencils.** The diff changes none.

**Findings:** none.

Tool calls:
1. Grepped the callers of `sweepOrphans`, `sweepOrphansOpportunistic` and `resumeOrch`, and the markdown docs that mention the sweep or `ResumeRunDir`. My context lacked the test callers and the doc and pattern sites.
2. Read the sweep line in `PATTERN-shuttle-provider-seam.md` and the orch state views in `status.go` and `orchview.go`. My context lacked the readers of the orch state keys.
3. Read the sweep context in the pattern file and the full status key list and help text, to judge whether they now need `run_dir`.
4. Read the `ResumeRunDir` doc in `spec.go` and grepped other resume writers for sweep comments that the change could make stale.

I created no throwaway repositories.
