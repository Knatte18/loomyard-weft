```yaml
lens: fix-claims
outcome: reported
```

fix-claims: checking that every bound, behaviour and code fact the fix added or rewrote holds against HEAD.

**MEDIUM: the stale-record acceptance in D1's Bound overstates what the relay does**

- **Changed text:** decision-record.md, D1 Bound: "on a machine with Slack and the button on the relay posts it after its two-minute handover, and otherwise it comes back to its sender at the outbound hour with D4's way forward".
- **Summary:** after the handover the relay still runs its per-message checks. A machine with Slack and the button on that has no `lym approve` of the receiving machine gets no Slack post. The message is held `peer-unapproved` and comes back with that hold's way forward, not D4's. The relay also posts only while it runs.
- **Evidence:**
  - `internal/slackengine/bridgeout.go:160` skips a link-carried message only until `peerHandover`. After that it calls `sendOne`.
  - The decision record's own fallback Constraint says the relay "holds `peer-unapproved` for a machine no `lym approve` approved".
  - `internal/creelengine/machinemail.go:264-265` gives `holdPeerUnapproved` its own `lym approve` way forward. D4 does not touch that wording.
  - "nothing is sent wrong" still holds.

Every other claim I checked holds:
- `RecordMeeting` has writers only at `link.go:160`, `:174` and `:228`, and none under `internal/`. So nothing resets the record at start.
- `Discovery.Run` is at `discovery.go:156`.
- `RunPeerService` returns `ErrRunning` on a held lock, and `UnitStarts.PeerService` uses `TryAcquire` (`unitstarts.go:122`).
- `filelock` has no probe that doesn't take the lock: its only functions are `Acquire`, `TryAcquire`, `AcquireWithin`, `TryAcquireShared`, `AcquireShared` and `Release`.
- `daemon.go:121` wires `newSlackBridge`.
- The post help text is quoted correctly at `cli.go:374-375`.
- `SlackGeometry`'s reads and failure cases hold: `CreelGeometry` fails on a missing shortname record, and `SlackMachine` and `os.Executable` fail as described. `machinename.Name` may also fail.
- `PeerMail.Deliver`'s error cases hold (`peermail.go:137-162`).
- The meeting states D2 splits on are states `link` and `dropLink` write.
- `TestCreelCLI` is tier 1 (`cli_test.go:469`), its rig passes `r.bridge` (`cli_test.go:424`), and a carrier program client can call `DeliverMachine` (`cli_test.go:2255-2259`).

I created no throwaway repository.

Tool calls:
- grep for `RecordMeeting` callers under `internal/`, `newSlackBridge` in `daemon.go`, and the handover lines in `bridgeout.go`: my context had only the `lymnet` callers and none of the relay code.
- read `bridgeout.go:130-200`, `CreelGeometry`'s errors and `CredentialDir`: needed to check the relay-posts claim and the geometry failure list, which my context lacked.
