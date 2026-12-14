# Card 9 — refuse-waiting-leases

**Create:**
- `plan:internal/farmlisten#causeRefusal` -> `func causeRefusal(farm Farm) string`
- `plan:internal/farmlisten_test#TestALeaseRelayedBeforeTheDownCauseIsRecordedIsRefused` -> `func TestALeaseRelayedBeforeTheDownCauseIsRecordedIsRefused(t *testing.T)`

**Edit:**
- `internal/farmlisten#hub.provision`
- `internal/farmlisten#hub.newRelay`

**Uses:**
- `internal/farmlisten/doc.go`
- `internal/farmlisten#hub.update`
- `internal/farmlisten#hub.lease`
- `internal/farmlisten#runRelay`
- `internal/farmlisten#heldFarm`
- `internal/farmlisten_test#greetAs`
- `internal/farmlisten_test#receiveMessage`
- `internal/farmlisten_test#startOnFreePort`
- `internal/farmlisten_test#waitState`
- `internal/gateslot#RequestFarmLease`
- `internal/farmwire#LeaseAnswer`

**After:**
- `2-listener-reports-and-pushes`

**Intent:**
A lease that reaches the listener after the farm is held and before `hub.update` records its cause is relayed to the farm.
The farm queues it until a Provision arrives, and a farm that `hub.update` keeps from runs is sent none,
so the lease waits with no answer and the gate call does not run on its own machine (D5).

`causeRefusal` returns the refusal of a lease on `farm`, or an empty string for a farm that names no cause.
It takes the causes in `State.DownReason`'s order, `ReleaseDown`, `BuildDown`, then `Down`,
and words each as `farmlisten: the farm on <machine> takes no run of this hub: <cause>`.
`hub.newRelay` returns it as its error in place of its three cause checks, and keeps its protocol check after it.

When `hub.update` returns true, `hub.provision` refuses every relay of the held farm that still waits for its lease answer, before it returns.
Under `h.mu` it takes `causeRefusal` of the held farm and, when that is not empty,
sends on each `relay.answer` of `held.relays`, without blocking,
a `farmwire.LeaseAnswer` with the relay's run id, the farm's machine and that `Refusal`.
`hub.lease` then returns the ungranted answer and forgets the relay, and the gate call runs on its own machine.
`hub.newRelay` checks the causes and registers the relay under that same lock, so each lease is refused by one of the two.
None of them can have been granted, since the farm grants nothing before a Provision.
A farm that names no cause is one whose report failed to send; its connection is closed, which ends the waiting lease.
`hub.provision`'s doc comment says that such a farm's waiting leases are refused.

The overview's tier0 budget predates this card; with this card's estimate the estimates sum to about 5 seconds of the 60.

Test `TestALeaseRelayedBeforeTheDownCauseIsRecordedIsRefused` (tier0) lies in `internal/farmlisten/relay_linux_test.go`.
`Options.FarmBinary` is a named pipe made with `syscall.Mkfifo`, so `hub.update` blocks in its read until the test writes it.
A cleanup registered after the listener starts opens the pipe for reading and writing and closes it,
so a failed test never leaves the listener's stop waiting on the read.
A fake farm greets through `greetAs` with this protocol, another build and no `Releases`, and the listener holds no release machine.
The test waits until the state record holds the farm, then asks for a lease with `gateslot.RequestFarmLease`,
in a goroutine and under a context deadline.
It reads the `FrameLeaseRequest` on the farm end, then writes bytes to the pipe and closes it.
It checks that the lease is refused with a `*gateslot.FarmRefusal` whose reason names both short builds.
Without the refusal the lease waits until the deadline, so the test fails.
It adds under 0.5 seconds to one tier0 run.

**ImpactSummary:** `hub.provision` in `internal/farmlisten` answers the waiting leases of a farm it sends no Provision; `hub.newRelay` takes its cause refusal from the new `causeRefusal`, with the same wording; no caller outside `farmlisten` changes.

**Commit:** 9: Refuse the leases still waiting on a farm that is sent no Provision
