---
verdict: BLOCKING
findings:
  - id: F22
    carries: F18
    severity: BLOCKING
    class: design
    location: "_lym/plan/02-listener-reports-and-pushes.md:118"
    summary: "A lease relayed after the farm is held and before hub.update records its cause still reaches a farm that is sent no Provision, and waits there unanswered; the fix site is internal/farmlisten#hub.provision, through a follow-up card."
    fix: "Card 2 is done, so do not edit it: insert one follow-up card with `lym loom insert-card` after card 2, with its Card Index line in `00-overview.md`, `**Edit:**` `internal/farmlisten#hub.provision` and the card's test, and `**After:**` `2-listener-reports-and-pushes`. Intent: when `h.update` returns true no Provision is sent, so before `hub.provision` returns it refuses every relay of the held farm that still waits for its lease answer. Under `h.mu` it sends, without blocking, on each `relay.answer` of `held.relays` a `farmwire.LeaseAnswer` whose `Refusal` is the held farm's cause, taken in DownReason's order (`ReleaseDown`, `BuildDown`, `Down`) and worded as `hub.newRelay` words it. `hub.lease` then returns the ungranted answer and forgets the relay, and the gate call runs on its own machine (D5). `newRelay` checks the causes and registers the relay under that same lock, so every lease is refused by one of the two, and none can have been granted, since the farm grants none before a Provision. Test, tier0, under 0.5 seconds, in a `_linux_test.go` file of `internal/farmlisten`: `Options.FarmBinary` is a named pipe, so `digestOfPath` blocks `hub.update`; a fake farm greets with another build; the test asks for a lease with `gateslot.RequestFarmLease`, reads the `FrameLeaseRequest` on the farm end, then writes the pipe and closes it, and checks that the lease is refused naming both builds. Unverified: that the pipe orders the two as described and that the test fails without the refusal."
prior:
  - id: F18
    status: open
    answer: "The landed newRelay check refuses a lease that arrives once BuildDown is recorded, and no lease relayed earlier. Carried as F22."
  - id: F19
    status: resolved
  - id: F20
    status: resolved
  - id: F21
    status: resolved
---

### [BLOCKING] A lease relayed before the down cause is recorded is never answered

**Location:** `_lym/plan/02-listener-reports-and-pushes.md:118`

**Issue:** `hub.serve` holds the farm and writes the state record, and only then runs `hub.provision` in a goroutine
(`internal/farmlisten/accept.go:136-144`).
`hub.update` hashes this hub's `lym`, and `hub.report` reads the held release, before either records `BuildDown`
(`internal/farmlisten/update.go:42`, `:128`, `:197`).
A gate call that waits for the farm reads it from that record once a second and leases at once
(`internal/gatecli/farmroute.go:94-99`, `internal/gatecli/farmchoice.go:187-204`).
In that window `hub.newRelay` finds no cause and relays the lease (`internal/farmlisten/relay.go:119-143`).
The farm queues it on `provisioned` (`internal/farmserve/connection.go:294-300`), which closes only after a Provision,
and this listener then sends none (`internal/farmlisten/provision.go:149`).
Nothing later answers the relay: `hub.markBuildDown` only records the cause.

The call leaves that wait only when this machine's expected finish is a tenth earlier than the farm's
(`internal/gateslot/chooser.go:289-293`).
The farm's queue report does not list the waiting lease, so the farm looks free,
and a call whose host is farm waits with no bound.
D5 says the gate call runs on its own machine.
A push the farm refuses after card 4 leaves an earlier lease the same way,
since `connection.refuseRuns` answers no waiting lease, and the fix covers it.

This is read from the code and was not reproduced.

## Focus answers

- **A farm of another build that is sent nothing.**
  Once `BuildDown` is recorded, the lease is refused and the call runs here, for a dev-build hub and an older farm alike.
  Before that it hangs (F22).
- **The offer after the migration store.**
  Every connection that reported a held serial below the running one, with no key or the pinned one, is offered it.
  A second holder's push of the running release closes its connection,
  and a failed store refuses that caller and closes after the retry span.
- **`releasekit.RecordPlugin`.**
  The landed recording names its source, a tier0 test reads it through `PluginInstalled`,
  and a tier3 contract test compares it with Claude Code's own record.
- **Install paths under `PATTERN-lym-release`.**
  Each is a verified newer release or an exception card 8 names, the start script after a dropped release included.

## Rejected

New defects below BLOCKING, or on lines the last fix round did not change, which this incremental round does not raise:

- Card 4 refuses a second holder of the **pending** release by its serial, ahead of `updater.begin`,
  so it never joins `updater.blocked`.
  If the pending update is given up without a restart, that hub stays refused until its connection drops (MEDIUM).
- Card 5's step 6 checks that the first receiver is offered nothing after the repin,
  while the second key's listener already holds R3 and pushes it at its next connection (MEDIUM).
- Card 6 introduces `lym farm refuse-release` and states no bound on what it lets through (MEDIUM).
- Card 6's refuse step does not check that the installed file is the stored release's `lym`.
  After a swap cut before its store it can list a healthy release's build as refused,
  though that release stays stored and runs (LOW).
- A cut between the two renames of card 4's `releaseStore.store` has the start script promote the previous record,
  and the next migration store then removes `lymfarm.previous`, leaving no fallback (LOW).
- Card 6 grows the script constant in `internal/gatecli/pair.go`, already near the `PATTERN-file-length` cap,
  so the implementer may need to move it to its own file (NIT).
