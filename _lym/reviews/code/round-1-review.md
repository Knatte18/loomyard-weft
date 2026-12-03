---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/farmlisten/drain.go#TestWait
    summary: The test waits let three listed unbounded waits wake every 100 ms, against PATTERN-daemon-wakeups' one-second floor and its ban on a sub-second configured value for a test's fast loop
    fix: "Floor every test wait at one second, as the rule's 'A configured interval below the floor is floored with one Warn naming the key and the floor' asks. (1) internal/farmlisten/drain.go TestWait: a parsed positive value below one second returns one second (a named constant, such as the existing drainWaitBase), after one logger.Warn naming TestWaitEnv, the value and the one-second floor; keep the current Warn for an unparsable or non-positive value, and update its doc comment and TestWaitEnv's ('take a fraction of a second' no longer holds). (2) internal/farmlisten/drain.go drainWhen and run.go Options.DrainWait: keep the floor channel at drainWaitBase whatever DrainWait holds, so a file change never brings a read within a second of the previous one, and floor a DrainWait below one second at drainWaitBase; update the drainWhen and DrainWait doc comments and the Drain section of internal/farmlisten/doc.go to match. (3) cmd/lymfarm/main.go serveOptions: floor a -test-backoff below one second at one second, writing one warning line naming the flag and the floor (the file's other diagnostics go to stderr through fmt.Fprintln). (4) internal/gatecli/farmrun_integration_linux_test.go: set farmTestWait to \"1s\" and reword its doc comment, which says it stands in for production waits 'of a second and more'. (5) _lym/landing/summary.md: its After rows and median were measured with 100 ms waits, a case this fix changes; re-run the three after runs at the fixed head with the command the decision record's added entry names and replace those rows, the median and the sentences on the 100 ms waits, or drop the after figures and say why. Unverified: that the gatecli farm flows still pass and gain against the 1 s to 8 s and 1 s to 30 s production waits once the floor is one second."
---

### [BLOCKING] Test waits below the one-second floor on three listed unbounded waits

**Location:** `internal/farmlisten/drain.go:30-42` and `:66-74`, `internal/gatecli/pair.go:457-459`, `cmd/lymfarm/main.go:238-240`, with the value set at `internal/gatecli/farmrun_integration_linux_test.go:58`.

**Issue:** `pattern/PATTERN-daemon-wakeups.md` lists the farm listener's drain wait, the farm server's dial loop and the pair's wait for a replaced listener's drain as unbounded waits.
Its rule says any periodic wake is at least one second apart.
It also says a configured interval below the floor is floored with one Warn, and that a test wanting a fast loop never uses a sub-second configured value.
`TestWait`, `Options.DrainWait` and `-test-backoff` take any positive duration with no floor.
The gatecli flows pass 100 ms, so all three loops wake ten times a second.
`DrainWait` also lowers the drain's "never within a second of the previous read" floor on a file event.
The guard `cmd/lym/daemonwakeups_test.go` sees only literals in the listed files, so it passes; its "Bound" section leaves a computed sub-second period to review.
The decision record asks for short waits through a flag or environment value, which a one-second floor still gives (1 s in place of 1 s doubling to 8 s or 30 s).
So the record and the rule do not conflict, and the rule binds.

## Rejected

- Production waits when the test wait is unset or invalid (focus 2): `TestWait` returns 0 for an unset, unparsable, zero or negative value, warning for every set one. `drainWhen`, `awaitListenerDrain` and `serveOptions` keep 1 s to 8 s and 1 s to 30 s at 0. Not a defect.
- Leak of `LYM_FARM_TEST_WAIT` into a non-test path (focus 3): only the gatecli tests set it, `envconfig` refuses any `LYM_` name in `env.yaml`, and the farm takes no caller environment. Not a defect.
- Time dependence left in `TestACallerWhoseUpdateTheFarmCannotPutInPlaceIsClosedWhenTheRefusalLifts` after the fifth start (focus 1, raised outside the code-tests lens): the five refusals the test checks are deterministic, since its own writer holds the file. Past them, a child another test forked may still hold the file, and the test waits on the event under `awaitDeadline` (10 s), a failure bound and no wait it sleeps out. The old count bound gave 1.5 s. Against the old code the test fails, since only four waits happen. Not a defect.
- Root-Cause trailer on `8dfba8a5c` (focus 5): it names the count-bounded retry that the `update.go` hunk removes. Not a defect.
- Scope (focus 4): every hunk traces to a Fix bullet or is forced by one. The timing step is left to the change description and the orch, as the added entry asks. Not a defect.
- Test economy (focus 6): the diff adds no test, and the farmserve assertion tightens from one wait to five exact waits from a literal. Not a defect.
