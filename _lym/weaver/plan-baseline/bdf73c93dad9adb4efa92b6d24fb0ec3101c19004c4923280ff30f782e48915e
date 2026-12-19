# Card 22 — slackengine-relay-rules

**Create:**
- `plan:internal/slackengine#relayLockWait` -> `func relayLockWait(previous RelayState, found bool, pid int, reexecWait time.Duration) time.Duration`
- `plan:internal/slackengine#firstReadOutcome` -> `func firstReadOutcome(err error) (accepted, inStrandPane bool)`
- `plan:internal/slackengine#forwardedStep` -> `type forwardedStep struct`
- `plan:internal/slackengine#forwardedToEnsure` -> `func forwardedToEnsure(channels map[string]ChannelEntry, forwarding, beams []string) []forwardedStep`
- `plan:internal/slackengine#TestRelayRules` -> `func TestRelayRules(t *testing.T)`

**Edit:**
- `internal/slackengine#takeRelayLock`
- `internal/slackengine#firstRead`
- `internal/slackengine#ensureForwardedChannels`

**Uses:**
- `internal/slackengine#RunRelay`
- `internal/slackengine#relayStart`
- `internal/slackengine/doc.go`

**After:**
- `1-boardengine-hold-judgement`

**Intent:** Move the relay start and give-up rule of `RunRelay` and `relayStart` (`internal/slackengine/relay.go`) into pure functions, per D1 to D3; `RunRelay` and `relayStart` themselves keep their bodies and reach the rules through the functions they call.

- `relayLockWait` is `takeRelayLock`'s wait: `lock.ProbeGrace`, raised to the re-exec wait when the recorded pid is this process's.
  The lock taken or held by another relay stays `takeRelayLock`'s, and `RunRelay` still exits when another relay holds it.
- `firstReadOutcome` is `firstRead`'s judgement of one read: no error or `errFirstReadAccepted` accepts; `creelengine.ErrProgramClaimInStrandPane` gives up with the lock released and `ErrRelayInStrandPane` wrapped as today; any other refusal is retried with the backoff.
- `forwardedToEnsure` is `ensureForwardedChannels`' choice: an orch with an open channel in the map is skipped; a beam's orch whose beam `beams` does not list is skipped; an orch whose slug cannot be read is a failure; the rest are ensured.
  It returns one list in forwarding order, each `forwardedStep` an orch to ensure or a slug error.
  `ensureForwardedChannels` reads the map, calls the rule, walks the list, ensuring through the keeper or recording the error at each step, and joins the failures,
  so the joined error keeps today's order and `relayStart` and the wake loop act as before (D2).

The rules stay in `relay.go`, which `unboundedWaitFiles` lists for the relay's loop, and no file joins that list.

`RunRelay`'s other exits are already decided outside it: a missing token or setup is `RequireConfigured`'s, an exported function the relay flow reaches, so it is a fold with no new table.
The wake loop's exits, no orch's button left on and a failed re-exec that cannot retake the lock, belong to `wakeLoop.wake` and `wakeLoop.runBinaryCheck`, outside the two functions D3 names; `TestRunRelay`'s flow keeps a row for each, and the rule map names them under the relay family.

`TestRelayRules` is a tier0 table test in the new internal test file `internal/slackengine/relayrules_test.go`, three sub-tables with literal values:
a fresh start and a re-exec with a shorter and a longer re-exec wait; an accepted read, the accepted sentinel, the strand-pane refusal and another refusal; an open channel, an archived one, a retired beam's orch, a live beam's orch, the prime's orch and an unreadable name.
It adds about 0.1 seconds to one tier0 run.

**ImpactSummary:** Three unexported relay functions call new pure rules in `relay.go`; `RunRelay`, its exits and the relay state it writes stay as they are.
