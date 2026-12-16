```yaml
lens: coverage
outcome: reported
```

Task: coverage lens over the plan — per decision and criterion, the card that carries it and the test that would fail if it broke.

1. **MEDIUM — D5, "The sender's start, forward and package-probe paths … send those command words".** No test drives the sender's `start`.
   - Card 4 deletes `TestStartScript`. Its replacement, `TestFarmEntryServesItsCommandWordsAlone`, feeds the entry `farmkit.Handoff`, never what `startFarmOverSSH` writes.
   - Card 3's `answeringSSH` answers `packages` alone and refuses "every other as today", so `TestFarmPair`'s start still ends unreachable.
   - No other gatecli test reaches `startFarmOverSSH` (my grep found none). A sender that sends a bare `Pairing`, the wrong word, or a handoff with no handshake version or slots passes every planned test and starts no farm.
   - Possible fix: have the stand-in ssh run the real `lym farm entry` for `start`, as card 12's `sshkit.ForcedCommand` does for the relay, in an existing tier1 test.
   - Evidence: `internal/gatecli#startFarmOverSSH`, `internal/gatecli#answeringSSH` (`pair_integration_linux_test.go:664-678`), cards 3 and 4.

2. **MEDIUM — D5, "the listener asks `port` before each forward, forwards that port to itself and names it in the pairing's candidates".** The candidate half has no test, and card 7 removes the one that exists.
   - `TestFarmCandidates` loses both SSH rows, which pin `127.0.0.1:41000` today.
   - The two replacements, `startFarmOverSSH` naming `127.0.0.1:<port>` and `hub.greet` answering with its own link's loopback candidate, are named by no test.
   - A wrong `greet` answer overwrites the farm's stored candidates, so the farm cannot redial.
   - Possible fix: an assertion on the candidates frame in a `TestRun` or `TestRunKeepsItsForwardSession` row with a held forward.
   - Evidence: `internal/gatecli#TestFarmCandidates` (`farm_test.go:1091-1092`), `internal/farmserve#dialer.replaceCandidates`, card 7.

3. **MEDIUM — D5 and the Goal, "The listener holds one connection per live peer, judging the forward of each peer it reaches".** No planned test has two forwards.
   - `TestRunKeepsItsForwardSession` keeps one forward per row, and card 6's two-peer `TestRun` subtest has none.
   - A forward state or cause recorded on the wrong link, or one given-up forward that drains a listener still holding another peer's farm, passes every test.
   - Possible fix: make one row of `TestRunKeepsItsForwardSession` two peers, one holding and one failing, read through `State.For`.
   - Evidence: `internal/farmlisten#hub.setForward`, `internal/farmlisten#hub.drainingWithForward`, cards 6 and 7.

4. **MEDIUM — D5, "the runner holds one session per such hub, and asks for the list again at each redial and at least once a minute".** No test names the refresh.
   - Card 12's acceptance test lists one hub and does not say whether the runner starts before or after the hub names it.
   - A `followSenders` that asks once, or an `errHubUnlisted` that never ends a loop, passes.
   - Possible fix: state in the acceptance test that the runner starts before `gate.farm.peers` names it, with an injectable ask interval.
   - Evidence: `internal/farmserve#server.followSenders`, card 12.

5. **LOW — D5, the `port` ask on the sender.** `askFarmPort` has no test.
   - `TestRunKeepsItsForwardSession` hands in its own `Port` closure.
   - So the sent word, the origin stripped of credentials and the range check from `PeerPortFirst` to `PeerPortLast` are unreached.
   - An origin sent with its credentials would both fail the policy match and put a token on a command line.
   - The fix of finding 1 could carry it.
   - Evidence: `internal/gatecli#askFarmPort`, card 7.

6. **LOW — D5, "`lym peer serve on --own-user` … says that each sender needs a new offer".** Card 11 carries it in `ownUserOfferNote`, but names no test for it.
   - The `TestPeerVerbs` subtest it adds covers the key line alone.
   - One assertion in that subtest, or in an existing `serve on` row, would reach it.
   - Evidence: `internal/peercli#ownUserOfferNote`, card 11.

7. **LOW — D5, "the runner's down cause names the same way forward".** Card 12 gives the cause a log line only, at `Warn` once per episode.
   - The record calls it a down cause. The card does not say that it counts the log as that, and no test reads `linkFailure`'s text.
   - Evidence: `internal/farmserve#linkFailure`, card 12.

8. **LOW — D5, "dials no other loopback port".** The second guard, which closes a connection whose remote address is loopback behind another host name, has no test.
   - Card 9's one subtest names literal loopback addresses, which `barsLoopback` stops before the dial.
   - `pipeDial` answers with a `net.Pipe`, whose remote address is never loopback, so that fake cannot reach the guard.
   - Evidence: `internal/farmserve_test#pipeDial` (`serve_test.go:65-80`), card 9.

Further tool calls:
- One grep of the farmserve tests for loopback candidates and of the gatecli and viewcli tests for callers of `startFarmOverSSH`. My context held only part of those files, so it could not show whether an existing test already covers the sender's start or conflicts with card 9.
