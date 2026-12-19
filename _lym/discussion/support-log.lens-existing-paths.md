```yaml
lens: existing-paths
outcome: reported
```

I reviewed the decision record through the existing-paths lens: for each state each decision changes, I checked which code that already runs also reads it.

**Findings**

- **MEDIUM — D6 and D8 (PATTERN backgrounds name tests D6 deletes or folds).** Three PATTERN background files name tests in these packages as the tests that hold their rules. D8 covers comments, `doc.go` and the inventory, but not `pattern/*.md`. The record also states no PATTERN change. D6 deletes "a test that re-checks … `internal/tenting`'s probes", and `TestCheckStart_RefusesATentThatCanReadCredentials` is that kind of test, yet a PATTERN entry cites it as its guard. Evidence:
  - `pattern/PATTERN-strand-broker.md` cites `TestRunner_Brokered` (`brokered_test.go`) and `TestTentReach` (`tenterreach_test.go`).
  - `pattern/PATTERN-tent-git-writes.md` cites `TestTentAccount`, `TestRunner_StartsSessionsInTenter` and `TestRevivalLine` (`tenter_test.go`), and `TestTentReach`.
  - `pattern/PATTERN-tent-exits.md` cites `TestCheckStart_RefusesATentThatCanReadCredentials` (`tentcredentials_test.go`).
  - Fix: either keep the tests these backgrounds cite, or extend D8 to update the background's "Held by" line to the row or flow that replaces each one. The record should also say whether such an edit counts as a PATTERN change.

- **MEDIUM — D2, Scope and Constraints (the file-length ratchet fails when a listed file shrinks).** `cmd/lym/filelength_test.go` lists `internal/shuttleengine/run.go` (1852 lines), `send.go` (1037) and `wait.go` (2153) in its ratchet. That guard also fails when a listed file drops under its entry: "under its ratchet entry of %d; lower the entry to %d". D2 extracts rules from the run loops into new pure functions, which shrinks `wait.go` or `run.go`. That fails the guard unless `cmd/lym/filelength_test.go` is edited too, and Scope does not include that file. The Constraint "a ratchet-listed file does not grow" covers only one direction. Fix: put the ratchet entry update in scope, and add it to D2 or the Constraint.

- **MEDIUM — D6 and D4 (the `shuttlefake` golden loses the test that holds it).** `internal/testkit/shuttlefake/tokencount-run-reads.json` is the golden of the Claude reader over `claudeengine/testdata/tokencount-run/`. The only check of it against the real reader is a row in `internal/shuttleengine/claudeengine/transcriptread_test.go` ("the tokencount-run transcripts read as the shuttlefake golden"). `tools/tokencount` consumes the golden through `shuttlefake`.
  - The inventory calls the `tokencount-run/` fixtures hand-written. They name no source, so D6's keep rule for recordings does not protect them.
  - D4 folds the transcript builders, and D6 deletes fixtures and narrow tests. Either can drop that row or those fixtures, and the stand-in in `shuttlefake` would then drift without notice.
  - Fix: name this golden comparison and its fixtures as kept in D6.

- **LOW — D6 and D8 (the redundancy report names cut tests).** `docs/benchmarks/test-redundancy.md` has sections `## internal/shuttleengine` and `## internal/shuttleengine/claudeengine` that name tests. After the cut those names are stale, and D8 is silent about it. Fix: rerun `go run ./cmd/testtiming -redundancy -pkg …` for the four packages, or say that the report is a measurement left as it is.

**Paths traced, per decision**

- **D2:**
  - The file-length ratchet breaks when `run.go`, `wait.go` or `send.go` shrinks.
  - The `cmd/lym/daemonwakeups_test.go` scan over `wait.go`, `loadturn.go` and `accountroom.go` survives, because pure functions hold no wait.
  - The `cmd/lym/testonlycode_linux_test.go` dead-code guard survives, because moved functions keep production callers and the Constraint covers it.
- **D3:** The completion-signal enforcement test and the three sections of `PATTERN-shuttle-provider-seam` that name these tests survive, because the sites stay put.
- **D4:**
  - `internal/testkit/hostrunkit/hostrunkit.go` reads the corpus file `master-fork-running/transcript.jsonl`; it survives, because the corpus is kept.
  - The `shuttlefake` golden's comparison row is at risk.
- **D5:** The `cmd/lym/interactivespawn_test.go` scan of `claudeengine/` reads production files only, so it survives.
- **D6:**
  - The PATTERN backgrounds for strand-broker, tent-git-writes and tent-exits break.
  - The PATTERN text for `seam_enforcement`, `promptengine_enforcement`, `modelchoicemapping_enforcement` and the completion signal survives, because those tests are kept.
- **D7:** `lym gate report` `package_costs` survives, provided the after figures come from a whole-package run, as the record says.
- **D8:** The inventory rows survive. The redundancy report goes stale.

**Tool calls I made, and why my context lacked each**

1. Searched for outside files that name these packages' test files or testdata, because no earlier read had covered readers outside the packages.
2. Read the matching lines in the PATTERN backgrounds, `hostrunkit`, `shuttlefake` and `tokencount`, and the `cmd/lym` guard tests that list these packages, to see which tests and files they cite.
3. Read the ratchet semantics in `filelength_test.go`, the `tokencount` reader, and how often the redundancy report names these packages; the shrink rule had not appeared in my context.
4. Located the `claudeengine` test that compares the `shuttlefake` golden, and the redundancy report's section headings, to confirm which test holds the golden.
