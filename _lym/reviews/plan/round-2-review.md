---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
---

No new BLOCKING defect on a changed hunk.
All prior findings are resolved.

## Focus verdicts

- **Stand-ins (cards 8, 10, 12):** no defect.
  Cards 10 and 12 drive the real `farmserve`, with `farmkit.Systemd` standing in for `systemctl` and `loginctl` alone.
  The `UnitStarts` seams are faked only in `farmserve`'s own test, which `PATTERN-test-stand-ins` admits.
- **Start-choice rows:** one choice has no row, for either process: a unit that is not loaded on a booted machine starts directly.
  Card 8's direct-start rows are `NoBus` and not `Booted`.
  Card 12 says the dropped fresh-start row of `TestStart_StartsTheFarmServerOnlyWhileOwnUserServingIsOn` moves to `farmserve`'s test,
  and that row covered a machine with no unit.
  Not raised: the test-economy rule makes a missing single-branch test at most non-BLOCKING, and this round takes BLOCKING findings only.
- **`SSHPort`:** card 9 writes it, in `storeSetupDestination` and `Start`, and card 11's refusal reads it.
  `setupNote` holds after each card, and the port-moved note is dead from card 9 until card 11 removes it.
- **`TestPeerVerbs`:** card 10 has the list output name `lym peer start` where it named the peer setup script.
  In the one row asserting that text (`internal/peercli/cli_test.go:333`) it comes from `unlinkedWayForward` (`internal/peercli/list.go:28`),
  which card 14 rewrites, not card 10.
  That row's machine has no farm user and no WSL, so card 10's `root_steps` names nothing there.
  The row therefore keeps its old text until card 14.
  Not raised: round 1's fixes did not change that line of card 10.
- **Starts beside a held lock:** no BLOCKING defect.
  The peer service's verb path tests the lock before a unit start, and its unit stays down on `RunningExit`.
  The own-user server is told apart by its pid file, which is written after the start probes,
  so a unit start inside that window would be reported as started while its process exits `RunningExit`.
  On a direct path a second peer service exits on the lock and is reported as started rather than running.
- **Card 12 against card 10 and D10:** no defect.
  Both call `UnitStarts.OwnUserServer`, so every `State` answer, errors included, is handled alike.
