---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "Card 8 lists startCmd under Edit and places tentedStart after seedAndCommitBootstrap and the bootstrap lock, before c.reed.Up(). I read start.go, arm.go and wiring.go: wire builds the reed engine without calling it, and refuseRestart and seedAndCommitBootstrap read no reed, so Up is the first reed call. The card skips Up, ensureStatusStrand, FollowRun and spawnWatchdog."
  - id: F2
    status: resolved
    answer: "Card 8 gates tentedStart on mustUseLLMDriverArm and refuses a Go-driver run through NoBrokerRequest naming the host shell."
  - id: F3
    status: resolved
    answer: "Settled by the added entry 'Added after Discussion (parent, 2026-12-11): Tented list, status and remove go through the broker'. Card 10 now routes reed list, status and remove and orch status and stop through shuttleengines.Access, and refuses only verbs no broker request covers."
  - id: F4
    status: resolved
    answer: "Card 1 retries only when connect fails, before any request byte is written. I read client.go: connect returns a connLostError for a nil spawn, and exchange returns one at the failed write and at the connection closed before the answer. Card 1 returns on those at once and adds a row for the drop after the write."
  - id: F5
    status: resolved
    answer: "Card 8 lists stepStopRunner under Edit and returns pairShuttleRunner's brokered runner inside a tent, even when wire built c.runner."
  - id: F6
    status: resolved
    answer: "Card 7 refuses --fresh inside a tent before RunKind through NoBrokerRequest and names the reaching input."
  - id: F7
    status: resolved
    answer: "Settled by the added entry 'Added after Discussion (parent, 2026-12-11): Brokered attach joins only running runs'. Card 2 and the overview's Joining a run decision keep running-only matching, and a finished run is reached through lym shuttle join <id> (card 5)."
  - id: F8
    status: resolved
    answer: "Card 11's note names areacli/inside.go:271 and loomcli/wiring.go:707 and :712, and says the search finds sites inside this part's packages. I re-ran the search over non-test files: every other site is routed or refused by a card, or is daemon-side."
  - id: F9
    status: resolved
    answer: "Card 8's tentedStep refuses a step without --until-stop and a step given a run-id other than shedrun.SelfRunID, naming the host shell."
  - id: F10
    status: resolved
    answer: "Card 3 puts BrokerDial in internal/creelcli/brokerdial.go. Card 9 limits cli.go's postCmd to one call of parentPostRouting. cli.go has 958 lines, and the postCmd branch adds a few."
  - id: F11
    status: resolved
    answer: "Card 11 adds join to the shuttle verb list at docs/overview.md:2683 and to the shuttle feature entry, whose header at :751 holds the other verb list."
---

No new finding: this round is incremental, so a new finding needs BLOCKING severity on a changed hunk, and none of what the focus entries named reached that bar.

## Focus verdicts

- Card 8 `lym loom start`: no call reaches reed's tmux socket before `tentedStart`.
  `resolvePersistentPreRun` arms through `wire`, which only builds the reed engine, and `refuseRestart` and `seedAndCommitBootstrap` read files, git and the board.
  The first socket call is `c.reed.Up()`, after the branch, so skipping `Up`, `ensureStatusStrand`, `FollowRun`, `spawnWatchdog` and `driverPaneProbe.Strands()` is complete.
  The branch is gated on `mustUseLLMDriverArm`, and the Go arm is refused.
  The parked and working driver cases are settled: a parked driver goes through `lym loom resume`, and the host runner refuses a live one.
  The dependency's runner card confirms its `loom-driver` kind runs `refuseRestart`, the bootstrap lock, `Strands()` and `startLLMDriverArm` only, so the status strand and the watchdog stay with the host.
- Card 8 `stepStopRunner` and `tentedStep`: the tent's step stop reaches the brokered runner, never the in-process runner `wire` builds.
  A tented `lym loom step` without `--until-stop`, or with a run-id argument other than `self`, is refused, which matches the flags `shedverbs/step.go` defines.
- Card 1: the retry covers a failed dial and an unknown-verb refusal, and nothing after a written request byte, so a `broker-start` is never re-sent.
- Card 7: a tented `lym webster run --fresh` is refused before `RunKind`, naming the host shell.
- Card 10: `lym reed list`, `status` and `remove` and `lym orch status` and `stop` reach reed only through `Status`, `ResolveStrandGUID` and `StopStrand`, which the broker's `list` and `end` answer.
  The refused verbs (`up`, `down`, `add`, `resume`, `watchdog`, `button`, the attach, window and follow verbs, area's two verbs, and orch's `watch`, `move-account` and `remote-control-on`) do reed work no request covers.
  The texts that send tented agents to `lym reed list`, `lym orch status` and the like point at routed verbs.
  The two `--detach` lines card 10 cites exist at `internal/shuttleengine/open.go:115` and `internal/loomcli/driverprompt.go:160`.
- Card 2: `runningMatch` and `attachBrokered` match running runs only, and the plan records that as the chosen alternative in the overview and in the added entry.
- Cards 3, 9 and 11: `internal/creelcli/cli.go` stays under the cap.
  Card 11's note matches the search, and `docs/overview.md`'s two shuttle verb lists both gain `join`.

## Rejected

- Card 8 says every caller of `stepStopRunner` then stops a step's runs as a broker `end`.
  `StopStepRuns` and `StopOrphanedStepRuns` call `stopRecorded`, which calls `removeStrandIfPresent` on `r.reed`, and `BrokerReed.RemoveStrand` returns `NoBrokerRequest`, so a step stop would not send `end`.
  Not raised: the loop hooks that call these run only in the host runner's `step --until-stop`, and `goto`'s `RetireInterruptedRuns` reads no reed, so no tented path reaches it, and it is not BLOCKING.
- Card 7 says a tented caller reads the same envelope, but `websterengine.RunResult` carries no `fabricCommitted`, which `runCmd` takes from `fabricSync`.
  Not raised: the field is informational and the result shape belongs to the dependency, so it is not BLOCKING.
- Card 2's `ResolveStrandGUID` matches a full name, while `lym reed remove --name` documents a role segment too.
  Not raised: it is not BLOCKING.
- Card 1 says `Broker` sends with the client's per-call timeout, but `Client` holds no such field.
  Not raised: the cap the caller passes bounds the retries, and it is not BLOCKING.
