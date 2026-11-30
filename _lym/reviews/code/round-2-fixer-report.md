---
dispositions:
  - id: F2
    disposition: fixed-differently
    reason: "The tier2 test is added, with three departures from the proposed setup: the dependency stays pending (a landed one sends the resumed driver on into agent rows), the test holds the dobby lock (without it the pass starts a real dobby and orch, and that dobby could close the session before the assertion), and it uses lymbin.Build instead of BuildInto. The test also found that the resume pass never worked, which is fixed in the same finding."
---

# Round 2 fixer report

## What changed

**F2** (commits `4de5e7183`, `cba922b6f`).

The new test showed a defect behind the missing coverage.
`batten run` runs each row through a `batten step <slug>` process, and that argv dropped `--resume-parked`.
The step then refused the run as parked, so no resume pass could reopen anything.
The test's first run failed with `batten run --resume-parked = exit 1` and `run "pair" cannot act: the run is parked at Ahead-Await until its dependencies land`.

- `shedverbs.LoopSpec.ChildFlags` is new; the loop's waiter, keeper, loop process and child steps all carry those flags.
- `battencli` arms it with `--resume-parked`, registers that hidden flag on `batten step`, and refuses an undriven run in the pre-step as the pre-run does.
- `internal/loomcli/integration_parkedresume_test.go` is new: the built `lym batten run <slug> --resume-parked` over a parked run with no session leaves the pair's reed session live.
- `seedRunningBattenRun` is extracted from the parked reed-down test so both tests share it; no assertion changed there.
- `TestLoop_ArbiterAttemptConsumedByTheWaiter` also asserts the armed child flags on the loop and its children.
- `TestBattenPreRun_ResumeParked` also asserts the pre-step's refusal.
- The change description names the fix and the new tests, and narrows "To check by hand" to the dobby's own spawn and the terminal window.
- The `battenshed` comments now say the respawn count resets in each process of a resume pass.

Red checks, each with the covered code broken and then restored:

- `TestIntegrationParkedResume_ReopensTheSession`: with `ChildFlags` armed as nil it failed on `batten run --resume-parked = exit 1`, the parked refusal.
- `TestLoop_ArbiterAttemptConsumedByTheWaiter`: without the append it failed on `argv [lym-fake] lacks the armed child flag --full`.
- `TestBattenPreRun_ResumeParked`: with the pre-step refusal disabled both refusal rows failed on `battenPreStep() = <nil>`.

The append later moved from `stepCmd`'s waiter path into `RunUntilStop`, with no test assertion changed.

Gate: tiers 0, 1 and 2 passed on `internal/loomcli`, `internal/battencli` and `internal/shedverbs` after the first commit.
After the second, tier0 passed on `shedverbs`, `battencli` and `battenshed`, tier1 on `shedverbs`, and the two parked-run tier2 tests passed.
`internal/shedcli` ran at tier0 only.

**Gate repair** (after the round's verify command failed in tier1).

`TestFarmListenAuthenticatesTheFarm` failed to start the installed `lymfarm` with `text file busy`.
The harness message names a missing unprivileged user namespace, which was not the cause.
`lymbin.InstallFarm` wrote the executable while parallel tests were forking,
so a forked child could hold the write open past the later exec.
It now holds `syscall.ForkLock` for reading during the write.
The test and `lymbin` had no change on this branch before this repair, and the test had passed in the previous verify log.
No test is added or changed: the failure depends on the timing of a concurrent fork, so no test reproduces it on demand,
and the repair is not red-checked.
Tier1 passed on `internal/gatecli`, `internal/farmlisten` and `internal/testkit/lymbin` after the repair.

## Self-check

- fix-code-correctness, LOW (`RunUntilStop` did not append `ChildFlags` itself, so the field's comment held only by the caller's hand): fixed as proposed; the append is now in `RunUntilStop` and `driverStep` no longer does it.
- fix-consistency, LOW (the respawn count resets once per step process, not once per pass): fixed as proposed, in the comments of `battenshed`; the behaviour is unchanged, since a further step follows only a real event.
- fix-proposal, LOW (the same respawn-count point): merged with the line above.
- fix-affected-set, LOW (the same respawn-count point): merged with the line above.
- fix-consistency noted, outside its lens and with no severity, that the test does not observe the child's driver parking again; no change, since the finding's criterion is the reopened session.

## Disputed

None.

## Deferred

None.

## Rulings

None.
