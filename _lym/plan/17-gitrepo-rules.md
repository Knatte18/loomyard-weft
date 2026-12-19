# Card 17 — gitrepo-rules

**Create:**
- `internal/gitrepo/pushrules.go`
- `internal/gitrepo/pushrules_test.go`
- `plan:internal/gitrepo#pushDestinationFacts` -> `type pushDestinationFacts struct`
- `plan:internal/gitrepo#pushDestinationAnswer` -> `type pushDestinationAnswer struct`
- `plan:internal/gitrepo#choosePushDestination` -> `func choosePushDestination(f pushDestinationFacts) pushDestinationAnswer`
- `plan:internal/gitrepo#recordsPush` -> `func recordsPush(trackingRef string, setUpstream bool) bool`
- `plan:internal/gitrepo#trackingRefFacts` -> `type trackingRefFacts struct`
- `plan:internal/gitrepo#trackingRefMove` -> `type trackingRefMove int`
- `plan:internal/gitrepo#chooseTrackingRefMove` -> `func chooseTrackingRefMove(f trackingRefFacts) trackingRefMove`
- `plan:internal/gitrepo#TestPushRules` -> `func TestPushRules(t *testing.T)`
- `plan:internal/gitrepo#TestPushErrorMapping` -> `func TestPushErrorMapping(t *testing.T)`

**Edit:**
- `internal/gitrepo#Repo.resolvePushDestination`
- `internal/gitrepo#Repo.recordPush`
- `internal/gitrepo#Repo.moveTrackingRef`

**Uses:**
- `internal/gitrepo/doc.go`
- `internal/gitrepo#mapPlainPushError`
- `internal/gitrepo#leasedPushError`
- `internal/gitrepo#lastLineHolding`
- `internal/gitrepo#roundOutcomeOf`
- `internal/gitrepo#pushRejection`
- `internal/gitrepo#TestRetryablePushRefusal_ClassifiesByTheReasonOnThePushedRefsLine`

**Extends:**
- `docs/benchmarks/test-cut-landing-fabric.md`
- `docs/research/no-fake-other-modules/fabric-batten.md`

**Intent:**
Move `internal/gitrepo`'s inline push choices into pure functions in `gitrepo` with tier0 rows, and give its already-pure push error classifiers rows (D3).

Per the decision record's added entry on the push tracking writes, the branch does not yet hold `7fb00112a`.
Before editing, read `pushdestination.go`, `push_test.go`, `push_destination_integration_test.go` and `ownbranch_integration_test.go` as that commit left them, with `git show 7fb00112a:<path>`, and `trackingwrites.go` it adds.
Move only the choices that version still decides inline: the push-remote choice, the tracking ref's refspec match, the record-skip guard and the keep-newer, absent and no-op switch.
Keep the in-process tracking-ref and upstream writes and their fallbacks to git out of the move, and write the move so it merges onto that version: change the decision lines, not the write calls around them.
That commit inserts its in-process write between the close of `moveTrackingRef`'s keep-newer block and its last `runChecked`,
so write the `chooseTrackingRefMove` call with the lines from that block's close to that `runChecked` byte for byte as they are.
The push tests that commit changed are not folded (card 23).

- `choosePushDestination` holds `resolvePushDestination`'s choice over config values: the remote (the branch's push remote, `remote.pushDefault`, the upstream remote, else `origin`),
  whether the push sets the upstream (no upstream, remote or merge, and not when the remote is not configured), and the tracking ref (the destination of the first fetch refspec matching the branch ref, else none).
  The engine reads go-git's config and hands the values in; the URL lookup stays a read.
- `recordsPush` holds `recordPush`'s guard (nothing to record with no tracking ref and no upstream to set).
- `chooseTrackingRefMove` holds `moveTrackingRef`'s switch (no sha and absent, or already at the sha: nothing; no sha: delete; keep-newer and present and the current ref descends from the sha: keep; else update).
- `roundOutcomeOf`, `mapPlainPushError`, `leasedPushError` and `lastLineHolding` are already pure and stay where they are; they get rows here.
  `retryablePushRefusal` keeps its rows in `pushretry_test.go`.

Tests, both tier0 in package `gitrepo`, in `internal/gitrepo/pushrules_test.go`, with literal expected values:
`TestPushRules`, one table over `choosePushDestination`, `recordsPush` and `chooseTrackingRefMove`, and `TestPushErrorMapping`, one table over `mapPlainPushError`, `leasedPushError`, `lastLineHolding` and `roundOutcomeOf`,
asserting the sentinel each maps to (`ErrPushRejected`, `ErrLeaseRejected`, the exhausted-retries wrap) and the line it picks, never the whole text.
A row that feeds git's stderr is an input row of `gitrepo`, the sole parser of that output (`PATTERN-gitrepo-client-boundary`), and follows the inventory's row for those texts in `docs/research/no-fake-other-modules/fabric-batten.md`:
each text is stderr recorded from a real git push, made by running a refusing scenario of the package's tier1 tests (a hook refusal, a non-fast-forward, a stale lease) and copied as git printed it,
with a source comment beside it naming the command, the date and `git --version`; no text is written by hand, and `pushRejection` builds the error around it.
The auth branches of `mapPlainPushError` and `leasedPushError` get no stderr row: no local git scenario prints an auth refusal, and an `ext::` remote's line is its script's, written by hand.
They stay untested by rows, as the test-economy rule admits for a branch that is not critical.
The inventory row "Transport and push-rejection stderr texts" in `docs/research/no-fake-other-modules/fabric-batten.md` gains `gitrepo/pushrules_test.go` in its test files column.
The moved functions parse no git output beyond what `gitrepo` already parses.
The two tests raise the package's count before its cut card: run `lym gate baseline raise github.com/Knatte18/loomyard/internal/gitrepo --reason <why>` naming them, and add the line to the figures file (D8).
They add under 0.1 seconds to one tier0 run.

**ImpactSummary:** Three Repo methods inside gitrepo ask new pure functions with unchanged signatures; every push caller and the in-process tracking writes of 7fb00112a stay as they are.

**Commit:** 17: Move gitrepo's push destination and tracking ref choices into pure functions
