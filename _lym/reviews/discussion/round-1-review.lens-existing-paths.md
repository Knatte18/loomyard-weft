```yaml
lens: existing-paths
outcome: reported
```

Existing-paths lens: tracing the code that already writes or reads each state the record's decisions change.

Paths traced, per decision:

- D9 new fresh-start lock wait field: the field is read by `daemon.run` (`internal/dobbyengine/loop.go:392-402`). The only production writer is `internal/beamcli/dobbydeps.go:445`, which builds `dobbyengine.Deps`. Its only production caller of `dobbyengine.Run` is `internal/beamcli/cli.go:678`. **Breaks**: see F1.
- D9 re-exec wait: `Deps.ReexecLockWait` treats zero as ten seconds (`loop.go:111`, `395-397`), and beamcli never sets it, so beamcli relies on that zero default today. Survives, because D9 leaves the field unchanged.
- D9 and `cmd/lym/daemonwakeups_test.go:34`, which lists `internal/dobbyengine/loop.go` as a wait site: survives. The wait stays a bounded lock acquire in the same file.
- Constraints, ratchet: `cmd/lym/filelength_test.go:28-30` lists `arm.go` at 1106, `wire.go` at 1689 and `innerrun.go` at 1225. This matches the record's ratchet list. A D1 split only shrinks these files, so it survives.
- D4, dobbyengine tier1 to tier0: `lym gate report` shows dobbyengine's tier1 row at 0 processes and 0 git calls. No cmd/lym test pins the package's tier set. Survives.
- D2 and D7, `//lym:seam` markers above `TestWire_EverySeamFilled` (`internal/battencli/wire_seams_test.go:274-293`), read by the repo-wide scan in `internal/testkit/envkit/envkit_test.go:305-341`: survives. D7 keeps the test and its markers, and the scan keys on the test that reflects, not on where the fixture lives.
- D6, `//testtiming:keep` markers in 16 test files across the three packages: survives. D6 already says a marker stays only while its reason holds.
- Scope citations: cmd/lym tests that name these packages (`configstrictness_test.go:55,84`, `pathrules_test.go`, `verifiedtree_test.go:32`, `daemonwakeups_test.go`) name production files or packages, never a test file. `docs/overview.md` cites no test of these packages. The only other hits are research TSV records, which are measurement reports. Survives.

Findings:

- F1 — **BLOCKING**, design, `_lym/discussion/decision-record.md` D9 ("production passes the lock package's probe grace").
  - The dobby's only production `Deps` is built in `internal/beamcli/dobbydeps.go:445`, and Scope's Out bullet excludes `internal/beamcli`.
  - D9 does not say what the new field's zero value means. If zero means no wait, the unedited beamcli wiring makes a fresh start refuse with no grace. That breaks the Constraint that production behaviour does not change. If the field is meant to be set in beamcli instead, D9 asks for a step outside the Scope.
  - Evidence: `internal/beamcli/dobbydeps.go:445` (`deps := dobbyengine.Deps{`), `internal/beamcli/cli.go:678` (sole `dobbyengine.Run` call), `internal/dobbyengine/loop.go:111` (the precedent: zero means ten seconds), `internal/slackengine/relay.go:62` (the precedent: zero waits only `lock.ProbeGrace`).
  - Fix: D9 states that the new field's zero value waits `lock.ProbeGrace`, so beamcli stays untouched and only tests set a short wait.

Tool calls:
1. Grep for `dobbyengine.Deps{` and `ReexecLockWait` across the repo: to find who builds the dobby's `Deps` outside the package. My context held only the loop's reader.
2. Grep cmd, internal and docs for paths to the three packages' test files: to find outside references a deletion would leave stale.
3. Grep `testtiming:keep` markers, cmd/testtiming and gate.yaml references, and doc test citations: to find readers of test names outside the packages.
4. Grep `//lym:guard` and `//lym:seam` markers, and cmd/lym tests naming the packages: to find enforcement tests that read these packages' files.
5. Grep `dobbyengine.Run(` callers, the `daemonwakeups_test.go` list and the `//lym:seam` reader: to confirm the sole production caller and what reads the seam markers.

I created no throwaway repository.
