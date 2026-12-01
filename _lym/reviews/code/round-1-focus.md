---
round: 1
focus:
  - "internal/gateslot/chooser.go: does the expected run time use the median WallSec of the last 20 verdict records on the host for tier and gate key, exclude carried, abandoned and no-verdict records, and fall back below 3 records to the tier's every-key records, then the other host's figure, then equal?"
  - "internal/gateslot/chooser.go and priority.go: is the local queue simulated from free slots, holders' starts and medians, and only tickets of equal or higher rank counted as ahead, with a rank-0 ticket outranking nobody and PriorityOther waiters behind Other waiters?"
  - "internal/gateslot/priority.go: does every waiter, PriorityOther included, hold a ticket that gains tier and gate key; are only tickets a live waiter's lock holds counted; is an unheld ticket of any rank removed only past the stale-ticket age; can the new ticket description file race or leak?"
  - "internal/gateslot/chooser.go: the farm wins a tie, the 10 % move margin applies in the right direction and only to a waiting call, the farm's trim or update hold counts as ahead until the last active run's expected end, and no farm candidate gives the local-only answer."
  - "internal/gatecli/farmchoice.go, run.go and farmroute.go: is the estimate made before acquiring and once a second while waiting; does a move cancel the request it leaves; is a grant arriving during cancellation kept; does a started run never move; does a farm down mid-wait fall back safely; are goroutines and timers cleaned up on every path?"
  - "internal/gatecli/detachfront.go: does the wait cap weigh whole calls by call id, count a call toward a host only when every verdict tier ran there with no-verdict attempts left out, and take the longer of the two host medians?"
  - "internal/farmwire/runmessages.go and Holder in internal/gateslot/pool.go: the new expected-run-time and hold fields and the gate key on a holder record: are they read and written compatibly with older records and the farm's server side?"
  - "internal/gateslot/chooser_test.go and the other new tests: is each criterion in the D15 acceptance list pinned by an independent literal expectation, with no tautological expectations, duplicated coverage or loosened checks in tests that existed at the base?"
  - "pattern/PATTERN-daemon-wakeups.md and cmd/lym/daemonwakeups_test.go: do the declared file list changes match the once-a-second loops the diff adds, and do doc.go comments and the commit messages avoid naming the tooling?"
---

Seed focus drawn from the D15 decision and its acceptance criterion against the committed diff's file list.
