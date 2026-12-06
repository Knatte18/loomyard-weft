---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: internal/pairteardown/teardown_integration_test.go#liveHub
    summary: The Goal asks for few broad tests over one shared rig, but the tier2 split gives each of its three tests its own hub copy and tmux server, where the old scenario used one hub.
    fix: "Two choices for the run's parent. (a) Accept three rigs: the change description's Design decisions section argues for them, since running the tests in parallel needs a hub and tmux server per test, and the last step asserts that the server goes with its last session. Leave the code as it is. (b) Keep one rig: fold TestRun_RemovalsEndTheSessionAndRemoveThePair's two steps into TestEndSession_LoopHandOverAndGoneWorktree, ahead of TaskWorktreeRemovedByHandEndsTheSessionByName, so the removal steps share one liveHub; the refusal test may keep its own hub or move its steps in ahead of them too. Unverified: whether the measured tier2 time drops with either shape, because this host's tier2 runs spread from 5.66 s to 55.7 s."
  - id: F2
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: "The blast radius says tests, but the diff also changes production code that a wrong change would break: `lym board serve`'s answer (internal/boardcli/serveopen.go runServe) and the teardown's landed read that settles a board claim (internal/pairteardown/claim.go finalizeDone)."
    fix: "In _lym/landing/summary.md, under ## Merge danger, replace the line `**Blast radius:** tests` with `**Blast radius:** board`. Both production changes act on the board: one is the board server verb, the other is the read that decides a removed pair's board entry status. Keep the door at two-way."
---

### [LOW] The pairteardown split runs three live rigs where the Goal asks for one shared rig

**Location:** `internal/pairteardown/teardown_integration_test.go#liveHub`, called by each of the three tier2 tests.

**Issue:** The Goal's How section asks to "keep few broad tests over one shared rig for what only a live rig shows."
Each of `TestRun_RefusalsLeaveTheSessionAndStrandsLive`, `TestRun_RemovalsEndTheSessionAndRemoveThePair` and `TestEndSession_LoopHandOverAndGoneWorktree` calls `liveHub`, which copies its own hub and starts its own tmux server.
The change description argues for this in its Design decisions section: the copies let the three tests run in parallel.
Its own tier2 figures don't settle it either way (13.2 s and 8.3 s before, 55.7 s and 5.66 s after).
"One shared rig" can mean one rig for the package or one per test, so the reading is the parent's to choose.

### [LOW] The Merge danger blast radius leaves out the production code the diff changes

**Location:** `_lym/landing/summary.md`, `## Merge danger`.

**Issue:** The diff changes two production files.
`runServe` now carries `lym board serve`'s answer, including the `running` envelope a second server prints.
`finalizeDone` now carries the landed read that decides whether a removed pair's board entry is marked done.
The code-correctness lens ran both extractions and found them behaviour-preserving.
Still, the blast radius names what breaks if the change is wrong, and here that is the board, not only tests.

## Rejected

- code-tests LOW: no live test shows `pairteardown.New(h.Location)` reading batten's seed at the prime. `New` sets `t.prime` straight from its argument (`internal/pairteardown/teardown.go:216`). The tier0 `BattenSeedAndStatus` rows pin the read under that prime, and `TestTeardown_CallSequence`'s running-batten row pins the held settlement. Nothing between them is left uncovered.
