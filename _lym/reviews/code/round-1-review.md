---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/testkit/tmuxrec/testdata/session-not-started.json:1
    summary: The four stored tmuxrec recordings were edited by hand (pr-session became {session}, inside recorded out screen text too) instead of being recorded again, against PATTERN-test-stand-ins, and each source block now names a command that did not produce the file.
    fix: "Record all four files under internal/testkit/tmuxrec/testdata/ again from real tmux with the new {session} binding, running `lym gate test --tier 2 ./internal/testkit/tmuxrec -- -run TestRecordings_RealTmux -tmuxrec.write testdata` (go test runs in the package directory, so testdata names internal/testkit/tmuxrec/testdata). Commit the rewritten session-ends.json, session-not-started.json, session-paste.json and session-start-stop.json as the recorder wrote them, with their new source date. Then run the tier1 gate over ./internal/testkit/tmuxrec, ./internal/loomcli and ./internal/battencli, so the replays and the notice tests are shown to pass on the re-recorded files. Unverified: whether a re-record on this host reproduces calls every existing replay test accepts. If it does not, raise that with the parent rather than hand-editing again. The other choice is a Pattern-Departure trailer naming PATTERN-test-stand-ins and a reason the rule forbids re-recording, which no reason in the range gives today."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/testkit/tmuxrec/session.go#PlayOutside
    summary: Nothing pins that NewHubDelivery routes each worktree's reed through the outside it is given; with the outside dropped, reed reaches real tmux under tmuxkit.Main, finds no session, and every notice test still passes, since PlayOutside's cleanup checks only for unanswered calls.
    fix: "Add an answered-call count to Replay in internal/testkit/tmuxrec/tmuxrec.go, raised under r.mu in Replay.answer each time it returns a recorded call. In PlayOutside's t.Cleanup in internal/testkit/tmuxrec/session.go, also call t.Errorf when the replay answered no call, naming the recording, and add a sentence to PlayOutside's doc comment saying a replay no call reached fails the test. Unverified: that every current PlayOutside caller's daemon lists strands before cleanup. Both startNoticeOrch helpers post mail, which makes creel list strands, so run the tier1 gate over ./internal/loomcli and ./internal/battencli to confirm."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/testkit/tmuxrec/session.go#PlayOutside
    summary: No test drives PlayOutside's promised cleanup failure on a call the recording cannot answer.
    fix: "Add a test in a new internal/testkit/tmuxrec/playoutside_test.go, package tmuxrec_test, at the lowest tier that runs it. It passes PlayOutside a testing.TB wrapper: a struct embedding the test's *testing.T that collects Cleanup functions and records Errorf calls instead of failing. Build a reed over the returned outside with reedengine.NewOver, or call the outside's Tmux field once with a has-session for a session name other than the bound one. Run the collected cleanups, and assert that exactly one Errorf was recorded naming that call. If F2's answered-call check lands, add a second row with no call made, asserting its Errorf."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/research/no-fake-other-modules/loom-landing.md:33
    summary: The inventory row the diff rewrote still names prreviewask_integration_test.go in its test-files column, a file deleted in 34e64ac2e, while the added Done text names prreview_mail_integration_test.go.
    fix: "In the test-files column of the creelfake.Delivery, Clock, LiveStrand row, replace prreviewask_integration_test.go with prreview_mail_integration_test.go, leaving the other cells as the diff wrote them."
---

### [BLOCKING] Recordings edited by hand instead of recorded again

**Location:** `internal/testkit/tmuxrec/testdata/*.json`, each file's `source` block and every `pr-session` occurrence the diff replaced.

**Issue:** `pattern/PATTERN-test-stand-ins.md:56-60` says what a stand-in answers is "recorded from the real thing, never written by hand", that a test "writes no new content into one", and that a recording names "the run or command that produced it".
The diff rewrote the stored calls by hand, the recorded `out` screen text included (`{user}@{host}:{hub}/{session}$ ...`), and kept the source blocks naming `recordCommand` and the 2026-11-27 date.
The change description states this as a design decision ("without re-recording them").
I checked the edit against the recorder: every edited occurrence is what `placeholdCall` would now write, and no stdin field or reading holds `pr-session`, so the content is probably right.
The rule still forbids the hand edit, and no test proves it right: `TestRecordings_RealTmux` compares only `Readings` (`recordings_realtmux_test.go:92`), never `Calls`.
No commit in the range carries a `Pattern-Departure:` trailer.
The recordings' own contract command can write the files again at tier 2, so re-recording is within reach.

### [LOW] Nothing pins that the delivery's reed reaches the given outside

**Location:** `internal/testkit/tmuxrec/session.go#PlayOutside`; the behaviour lives in `internal/creelcli/delivery.go:60-75,108`.

**Issue:** If `wireShuttle` dropped `outside` and built reed over real tmux, the notice tests would still pass.
The loomcli and battencli test binaries run under `tmuxkit.Main`, where a real `has-session` finds no server, reed reports no session, and the delivery reads every strand as not live (`delivery.go:345-346`).
`PlayOutside`'s cleanup fails only on an unanswered call, never on a replay nobody asked, so the diff's new seam has no test that fails when it breaks.

### [LOW] PlayOutside's cleanup failure is untested

**Location:** `internal/testkit/tmuxrec/session.go#PlayOutside`.

**Issue:** The doc comment promises that "the test fails at cleanup naming each such call".
No test makes PlayOutside meet a call it cannot answer, so nothing catches the check being dropped or the cleanup registered in the wrong place.

### [LOW] Inventory row names a deleted test file

**Location:** `docs/research/no-fake-other-modules/loom-landing.md:33`.

**Issue:** The diff rewrote this row and kept `prreviewask_integration_test.go` in its test-files column, though that file was deleted in `34e64ac2e`.
The Done text it added names `prreview_mail_integration_test.go`, so the row now disagrees with itself.

## Rejected

- code-tests F3, that nothing pins the recorder writing `{session}`: F1's re-record makes the recorder's own output the stored files. A recorder that failed to placehold would then leave a literal `pr-session` in `session-not-started.json`, and `PlayOutside`, bound to a hubforge session name, could not answer the notice tests' `has-session`, so they would fail.
  It needs no finding of its own.
- Holistic, `creelcli/doc.go`: the added paragraph names a use by another package's tests. It describes this package's exported constructor and states no rule for other code, so `PATTERN-code-conventions` does not apply.
- Holistic, `## Merge danger`: the `two-way` call holds. The production change is a rename plus `NewOver` with a zero outside, identical to `New` (`reedengine/lock.go:112-114`), and no record, board format or config meaning changes.
  The blast radius names creel, and the rest of the diff is test code and test data.
- Holistic, change description claims: the skip on other systems (`session.go:224-226`), the absence of `pr-session` from stdin and readings, and the list of other daemon copies on `creelfake.Delivery` (orchcli, beamcli, reedcli, dobbyengine) all match the tree.
  creelengine's and `creelcli/cli_test.go`'s uses are creel's own seam.
- Focus entry 1: one replay bound to the prime's session name answers every reed the notice tests build. Only the prime worktree holds reed strands; `worktreeStrands` returns before wiring a worktree with none (`delivery.go:336-338`).
  Repeated `has-session` probes always match: after the two recorded ones, the backward read scan answers them (`tmuxrec.go:387-393`).
  A reed with another session name fails loudly, as a listing error and a cleanup error.
  The tier1 gate over loomcli, battencli, tmuxrec and creelcli passed, with every target test run and none skipped.
- Focus entry 2: the unknown-strand row (`tr:pr-gone`) is refused because reed's state lacks it. Every strand reads not live, the posted mail stays in the log the tests read, and `PlayOutside`'s cleanup runs after the daemon stops, since cleanups run last-registered-first.
