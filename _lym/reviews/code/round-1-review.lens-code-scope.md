```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to a goal point of the board entry, and report changes no goal point asks for and goal points no change builds.

**Decisions (the Goal's points; the record has no `Added after Discussion` entries)**
- G1: find where `internal/loomcli`'s tier1 tests spend their time, per test, rig setup against the run itself.
- G2: cut that time the way `internal/fabricengine` was cut:
  - G2a: move the decisions tier1 tests drive through live rigs into I/O-free code tested as tier0 rows.
  - G2b: share one rig across the tests that need one.
  - G2c: keep only a few broad tests for what only a live rig shows.
- G3: measure on the final commit with the named command, two base runs and two after, back to back, and give both in the change description.

**Changes → decision**
- C1, the done write's backoff seam (`runpusher.BoardDoneWrite`, `parentSeams` DoneWrite, the parent-push fixture's no-op backoff): traces to G2's purpose, the cut, but by none of G2's named methods. It removes a waited-out production duration, which `PATTERN-test-speed` ("No test in any tier waits out a production duration") also asks for. Traced.
- C2, `boardengine.HubConfig` and `OpenHub` loading through it: forced by C1.
- C3, the parent lock poll seam (`ParentLockDeps.Sleep`, `newParentGuard` wiring, `shortLockPoll`, the `Landing.Lock.Sleep` wiring-check entry): traces to G2's purpose, the cut, by no named method. Same rule as C1. The wiring-check entry is forced by the new field. Traced.
- C4, five queued-Finalize flows split into ten top-level tests, each over its own `hubforge.CopyHub` copy: traces to G2's purpose, but runs against G2b and G2c. There are now more rigs and more top-level live tests, and nothing is shared or merged.
- C5, the new header and doc comments of the split flows, and the bisect spent phase's `addWorked("fourth")` with `clearQueue` dropped: forced by C4.

**Decision → changes**
- G1: none in the diff. The change description gives only the slowest test of each call and the 7.3 s of the two refused-push scenarios. It gives no per-test breakdown of rig setup against run.
- G2a: none. The change description says the earlier cut `7a25dac71` already moved these decisions. That commit's message supports the claim for the decisions it lists. No added entry records that G2a is settled.
- G2b: none. C4 goes the other way.
- G2c: none. C4 adds five top-level live tests.
- G2 (the cut itself): C1, C3 and C4. The measurements do not show a package-level cut: base 41.1 and 25.9 s, after 20.9 and 40.8 s.
- G3: the change description, not the diff. It ran base, after, after, base, back to back, with the named command.

**Findings**

1. MEDIUM, class `scope`, location `_lym/landing/summary.md` (`## Measurements`). G1 asks for each tier1 test's time split into rig setup and the run itself. The change description gives no such breakdown; it names only the slowest top-level test per call and two scenarios' times. Evidence: decision-record.md:12; summary.md, the Measurements table and the paragraph after it. Fix: add a per-test table from the `-v` runs that gives each top-level test's hub setup time against its run time.

2. MEDIUM, class `decision`, location `internal/loomcli/finalize_queue_batch_test.go:195`, `finalize_queue_bisect_test.go:186`, `finalize_queue_integration_test.go:734` and `finalize_queue_landing_test.go:99`. The split adds five top-level live flows, each over its own hub copy (`newQueueHub` → `newParentFixture` → `hubforge.CopyHub`, parentpush_integration_test.go:56). G2 asks for the opposite: one rig shared across the tests that need it, and only a few broad live tests. No added entry records the writer's choice to split instead. Evidence: decision-record.md:13–14; summary.md's Design decisions bullet "Splitting a flow costs one more hub copy". Fix: leave the code in place and defer to the run's parent, who rules whether splitting flows across hub copies is an accepted departure from G2b and G2c.

3. MEDIUM, class `decision`, location `_lym/landing/summary.md` (`## Design decisions`, first bullet). G2a is not built; the writer states that `7a25dac71` already did it. That commit's message lists the queued-Finalize and parent-push decisions moved into `loomcore`, `landingshed` and `runpusher`, so the claim holds for those. The record has no entry accepting G2a as already met. Evidence: decision-record.md:13; `git show 7a25dac71` message. Fix: defer to the parent, who rules whether G2a was already met.

4. LOW, class `scope`, location `_lym/landing/summary.md` (`## Measurements`). The Work's cut is not shown. After 20.9 and 40.8 s against base 41.1 and 25.9 s, the change description itself says the spread within each side is wider than the cut, and that neither after call meets 15 s. The diff's changes trace to the cut, but the measurements do not show it was made at package level. Evidence: summary.md, the Measurements table and the paragraph after it. Fix: rerun the G3 command pairs at a load where the spread within a side is smaller than the cut, and replace the table.

No unrequested scope: every change traces to G2's purpose or is forced by a traced change. No commit carries a `Pattern-Departure:` trailer.

Tool calls:
1. grep for `newParentFixture`'s hub builder in `internal/loomcli/parentpush_integration_test.go`: to judge G2b, I needed to know whether each flow's hub is a copy of a shared template, and the manifest did not cover the fixture constructor.

No throwaway repositories were created.
