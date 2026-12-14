# Card 7 — repin-from-start

**Create:**
- `plan:internal/farmlisten#MarkRepin` -> `func MarkRepin(paths Paths) error`
- `plan:internal/farmlisten#AskRepin` -> `func AskRepin(ctx context.Context, paths Paths) error`
- `plan:internal/farmlisten#hub.repinHeld` -> `func (h *hub) repinHeld()`
- `plan:internal/gatecli#TestFarmStartRepinRefuses` -> `func TestFarmStartRepinRefuses(t *testing.T)`

**Edit:**
- `internal/farmlisten#hub.serveClient`
- `internal/gatecli#farmStartCmd`
- `internal/gatecli#runFarmStart` -> `func runFarmStart(ctx context.Context, out io.Writer, repin bool) int`
- `internal/farmlisten_test#TestSocket_TentedPeer`
- `internal/farmlisten_test#TestAListenerReportsItsReleaseAndPushesOnlyAVerifiedNewerOne`

**Extends:**
- `internal/farmlisten/doc.go`
- `internal/gatecli/farmdoc.go`

**Uses:**
- `internal/gatecli#farmPaths`
- `internal/gatecli#farmStartFromHost`
- `internal/gatecli/doc.go`
- `internal/farmlisten#hub.report`
- `internal/farmlisten#hub.repin`
- `internal/farmwire#FrameRepin`
- `internal/farmwire#Repin`

**After:**
- `2-listener-reports-and-pushes`
- `3-farm-pin-and-records`
- `6-start-script-keeps-release`

**Intent:**
`lym gate farm start --repin`, run by an operator on a linked machine, makes the hub's listener send the farm a repin naming this machine's trusted key.
That is the only way the farm's pin is replaced (D4).

`farmStartCmd` gains the boolean flag `--repin`, and its `Long` text says what the flag does and what bounds it.
`runFarmStart` takes it.
With `--repin`, its first steps, before it reads the working directory, are two refusals:
- `hubgeom.RefuseHubDaemonInTent("farm repin", farmStartFromHost)`, whether or not a listener is live.
  A tented session so never repins the farm, while the existing check, which refuses only when no listener is live, stays for the plain start.
- A machine that `lymrelease.Trusted` reports unlinked has no key to pin, so the repin is refused with the way forward `lym machine release key` on the machine that signs releases or `lym machine release trust` on a receiver, then the same command again.
  No mark is written, so a machine that links later never repins the farm unasked.
It then writes the mark through `farmlisten.MarkRepin(farmPaths(location))`.
After `startFarmOverSSH` ends, with the listener live, it calls `farmlisten.AskRepin`.
A failed ask is reported as a refusal whose way forward is to run the same command again; the mark stays, so the next farm connection sends the repin anyway.
`farmStartCmd`'s `RunE` passes the flag; it is the only caller of `runFarmStart`.

`MarkRepin` writes `Paths.Repin`.
`AskRepin` dials the listener's unix socket and sends one `SocketMessage` of kind `farmwire.FrameRepin` with this protocol version.
`hub.serveClient` takes a first message of that kind before the lease checks, and answers with a `SocketMessage` of the same kind carrying a `LeaseAnswer` whose `Refusal` is empty once the repin is taken.
From a tented peer it refuses with the way forward `lym gate farm start --repin` from a host shell.
Otherwise it calls `hub.repinHeld` and answers.
`hub.repinHeld` reads this machine's trusted key and name, and passes the held farm to `hub.repin` with an empty pinned key,
so `hub.repin` sends the `Repin` when `Paths.Repin` exists and leaves the mark for a later Hello to remove.
With no farm held or a machine that is not linked it sends nothing;
with no farm held, the next connection's report sends it.
The farm closes the connection on a key change (card 3), so the listener reports again under the new pin and pushes the release that key signed.

What the flag lets through: any operator of a paired hub on a linked machine replaces the farm's pin with that machine's trusted key, as D4's bound accepts.
What bounds it: the farm takes the repin only on a connection whose hub's token passed the handshake.
The listener takes the socket request only from an untented peer, and the CLI refuses it in a tent and on an unlinked machine.

`internal/gatecli/farmdoc.go`'s paragraph on `lym gate farm start` gains the flag, and `internal/farmlisten/doc.go`'s `# Gate calls` section gains the socket's repin message beside the lease.

Tests:
- `TestFarmStartRepinRefuses` (tier0) calls `runFarmStart` with `repin` set, outside any hub.
  Rows: inside a tent, marked as `internal/hubgeom`'s `TestRefuseHubDaemonInTent` marks one, the refusal names the host-shell way forward;
  outside a tent with a state directory holding neither key nor pin, the refusal names `lym machine release key` and `trust`.
  It touches the process environment, which it names. It adds under 0.2 seconds to one tier0 run.
- `TestAListenerReportsItsReleaseAndPushesOnlyAVerifiedNewerOne` (tier0) gains a row.
  With a fake farm held and no mark at its connection, `MarkRepin` then `AskRepin` brings a `Repin` naming the machine's key to the farm end.
  It adds under 0.5 seconds to one tier0 run.
- `TestSocket_TentedPeer` (tier1) gains a row: a tented peer's repin message is answered with a refusal that names the host-shell way forward, read from the answer's `LeaseAnswer.Refusal` as the table's other rows read theirs.

**ImpactSummary:** one flag on `lym gate farm start` and one socket message kind the listener takes; `runFarmStart`'s one caller is updated; two docs gain a sentence; one new tier0 test and two tests gaining a row each.

**Commit:** 7: Repin the farm from lym gate farm start --repin
