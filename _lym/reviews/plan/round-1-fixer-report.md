---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: ruling
    reason: "Ruling (a) handed back: routing reed list, status and remove and orch status and stop through shuttleengines.Access recasts cards 2, 4 and 10 and the overview's orchcli decision; parent told."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: ruling
    reason: "Ruling is redundant: card 2's runningMatch and attachBrokered and the overview's Joining a run decision already match running runs only; no change made; parent told."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
---

## Changes

All edits are under `_lym/plan`.

- F1, F2 (card 8): the driver-start branch moves out of `runDriverSpawnAndWait` into `startCmd`'s RunE through a new `tentedStart`, before `c.reed.Up()`.
  It skips `reed.Up`, `ensureStatusStrand`, `FollowRun` and `spawnWatchdog`, runs only for `mustUseLLMDriverArm(driver)`, and refuses a Go-driver start through `NoBrokerRequest`.
  The card states that the status strand, follow state and watchdog are not brought up by the host runner (unverified beyond the ahead snapshot) and that parked-driver resume goes through `lym loom resume`.
  Edit, Create and Uses lists and the doc.go line follow.
- F5 (card 8): `stepStopRunner` is added under Edit and returns `pairShuttleRunner` inside a tent; the false claim about the step stop is replaced.
- F9 (card 8): `tentedStep` refuses a step without `--until-stop` or with a run-id argument other than `shedrun.SelfRunID`.
- F4 (card 1): `Broker` retries only when `connect` fails, running `connect` and `exchange` itself; a drop after the write returns at once naming the request as possibly served and `lym shuttle join`; a third `TestDaemon_Lifecycle` row holds it.
- F6 (card 7): `runCmd` refuses `--fresh` inside a tent through `NoBrokerRequest`.
- F8 (card 11, overview): the note names `areacli/inside.go:271` and `loomcli/wiring.go:707`, `:712`; the overview decision is renamed and says the same.
- F10 (cards 3, 9): `BrokerDial` goes in the new file `internal/creelcli/brokerdial.go`; card 9's tented branch in `postCmd` is one call of the new `parentPostRouting` in `parentreceiver.go`.
- F11 (card 11): `join` is added to the shuttle verb list at `docs/overview.md:2683`.

No test was added or changed apart from the planned card 1 row, so nothing was red-checked.

## Self-check

- fix-consistency, MEDIUM: `lock.FileLock` missing from card 8's Uses — fixed.
- fix-consistency, MEDIUM: loomcli doc.go line did not name the new refusals — fixed.
- fix-consistency, MEDIUM: card 10, card 11 and the overview still refuse the verbs F3's ruling would route — left, because the ruling is handed back (see Rulings).
- fix-consistency, LOW: card 11 Intent line 40 stale — fixed.
- fix-consistency, LOW: card 1 doc.go line omitted the possibly-served failure — fixed.
- fix-consistency, LOW: `BrokerDial` Create entry carries no file — disputed in place, not reported as a dispute: Create entries name package symbols, and the file is stated in the card's prose.
- fix-consistency, LOW: card 7 `--fresh` refusal has no test row — not fixed: the refusal guards no data and no run state, and the plan's tmux test is out of its reach (rubric: no finding for a single refusal).
- fix-consistency, LOW: enumerated callers of `stepStopRunner` — fixed (reworded to "every caller").
- fix-claims, MEDIUM: card 1's `Call` and `connect`-only sentences contradicted each other — fixed (`Broker` runs `connect` then `exchange` itself; `Client.exchange` added to Uses).
- fix-proposal, MEDIUM: same card 1 finding — fixed with the above.
- fix-proposal, LOW: card 9 helper unnamed — fixed (`parentPostRouting` added to Create).
- fix-proposal, LOW: card 11 Intent line stale — fixed.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

- F3: the parent's ruling (a) asks card 10 to drop reed's list, status and remove and orch's status and stop from its refused set, and a card to route them through `shuttleengines.Access`.
  Carrying it out redesigns more than card 10: `BrokerReed.RemoveStrand` refuses and no broker request maps reed's remove (retire, then remove a strand record) onto `end` (card 2), reedcli's `strandOps` is wired in `wireLocation` (`internal/reedcli/cli.go:126-151`), and orchcli's `wireCLI` builds its runner, strands and `recordStop` over an in-process reed (`internal/orchcli/cli.go:235-315`).
  So it recasts cards 2, 4 and 10 and the overview's orchcli decision.
  Left undone and handed back; the parent was told to send the run back to Plan-Write.
  Cards 10 and 11 and the overview keep the refusal wording until then.
- F7: the parent's ruling keeps running-only matching in `runningMatch` and `attachBrokered`, with a finished run reached by `lym shuttle join <id>`.
  The plan already holds that (card 2's running-match text and the overview's Joining a run decision), so no change was made; the parent was told it is redundant.
