---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The proposed line two runs past the 120-character line limit, so it is split at its independent clause into two lines; the entry is four lines with the proposed wording. The scan list in cmd/lym/daemonwakeups_test.go also gains internal/farmlisten/forward.go, the twin of the pattern entry, since the pattern names that list as the files the scan reads."
  - id: F6
    disposition: fixed
---

# Round 1 fixer-report

## Changes

- **F1** (commit `a142f670f`): `internal/gateslot/template.yaml:89` names `gate.farm.ssh` in full.
- **F2** (commit `c7339b146`): `docs/gate-farm.md` adds the proposed sentence after the switch-back line, broken at its clauses into three lines.
  The premise holds: `pickListenAddress` keeps a written `127.0.0.1` host under `direct`, and `farmCandidates` returns it as the one candidate.
- **F3** (not committed): `_lym/landing/summary.md` says `**Door:** one-way`; `lym loom validate-description` returned ok.
  The premise holds: `warnUnknownKeys` in `internal/configengine/config.go:333` says the machine layer refuses a unit the template lacks.
  The file is under `_lym`, which this round never commits.
- **F4** (commit `d33ab3e90`): `internal/gatecli/status.go` Long help adds the proposed line.
- **F5** (commit `6a8f92e4a`, fixed differently): `pattern/PATTERN-daemon-wakeups.md` lists the SSH forward loop after the drain wait, and `cmd/lym/daemonwakeups_test.go` adds `internal/farmlisten/forward.go` to `unboundedWaitFiles`.
  Red-check of the added list entry: with `forwardWaitDelay` set to `500 * time.Millisecond`,
  `TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor/declared_files_hold_no_unannounced_sub-second_wake` failed naming `internal/farmlisten/forward.go:38:26`;
  restored, and `git diff` came back empty.
- **F6** (commit `c4f3faf13`): `internal/farmlisten/forward.go` declares `forwardWaitDelay = 5 * time.Second` beside `forwardStderrTail` and sets `cmd.WaitDelay` in `runForward`.
  The unverified fact holds: the daemon-wakeups scan passes on `forward.go`, which it now reads, since 5 seconds is not sub-second.
- **Gate failure** (commit `4e38b7929`): the round's gate failed `TestCLIForm_EveryCommand` at `cmd/lym/clitree_test.go:413`, `lym gate farm pair: Long is 2046 bytes; the cap is 2000`, from the task's own help line.
  `internal/gatecli/pair.go` shortens the loopback sentence to "which the SSH forward reaches".

Gate: `lym gate test --gate code-burler-fix` passed, tier1 2348 passed and 2 skipped, guard tier0 212 passed.
`TestDaemonWakeups`, which that key skips, passed through `lym gate test --tier 1 ./cmd/lym -- -run TestDaemonWakeups`.
`lym loom lint-comments --base 948061549359ef34e14c71ee17d908cffd0db70e` returned ok.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, the `status.go` help line leaves out `since`: disputed, premise false.
  `farmStatusOf` in `internal/gatecli/farm.go` builds the status `forward` object from `destination` and `up`, and adds `cause` when it is set; it writes no `since`, so the help line names every field the object carries.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
