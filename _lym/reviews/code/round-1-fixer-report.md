---
dispositions:
  - id: F2
    disposition: fixed-differently
    reason: "The After column is now the git calls of each tier run's own cost line on 99fea55fd, with -parallel 1 and every test that ran passing. The proposed census method's flags are left out: with them three TestValidatePlanCmd_NamesItsStagesOnStderrPastTheQuietPeriod subtests fail (unknown shorthand flag), which docs/research/git-call-census.md records, and it states a census holds as many processes as the cost line counts."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The three named tests have now run, so the description names none as unrun. TestSmokeProviderlessHubFlows failed on its first run here: the runs-strand start timed out waiting for account room that the earlier start's launches held. That start now takes its own account state, as the description's To check by hand section says."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
---

## Changes

- **F2** (`_lym/landing/summary.md`, Figures): After is 7,157 (tier1) and 8,281 (tier2), a cut of about 8% and 13%.
  The per-flow breakdown is now labelled as the earlier census of `3ac949ca2`.
- **F3** (`landlocally_integration_test.go`): the transient stop and the resume over a held parent are two steps again, over pairs two and three.
  The split put the package one fixture builder call over its cap of 230, so a `recordsHead` helper replaced the repeated records-head reads.
  The description's Local landing bullet is removed.
- **F4** (`smoke_prebootstrap_integration_test.go`): the second start and the subtest name are back, and the added comment is gone.
  The description's bullet naming that start as dropped is removed.
  `WriteSeed` and the reset row needed no change.
- **F5** (`smoke_drivingsurface_test.go`, description): see the disposition.
- **F6** (description): the clean-tree pass of `lint-tiers` is named as no longer asserted, and the rule admits the named drops.
- **F7** (`smoke_driverstrand_test.go`): the liveness key is checked before it is replaced.
- **F8** (`brokerrun_integration_test.go`): the relaunch row removes its seed.
  `shedrun.WriteSeed` writes only the run directory and the seed file.
- **F9** (`smoke_drivingsurface_test.go`): the whole status record the three steps left is read before the failed resume and written back.
  The tier2 run shows the resume wakes from it and finds one status strand.
- **F10** (`aheadawait_integration_test.go`): the header names the merged test, in a sentence of its own.

Red checks, one run of the three tests with all three breaks in place, each restored afterwards:

- `TestLocalLanding_FlowOverOneHub` (F3), with `syncParent` ignoring the owed-landings answer:
  the transient-stop step failed, `Call()` answering stuck on a parent ahead of its upstream.
- `TestLoomVerbsOverABadReedPair` (F4), with `ErrSeedExists` treated as a failure:
  the restored second start failed with "status file already exists".
- `TestIntegrationDriverBootstrap_ReturnsWithoutWaitingOnTheDriver` (F7), with the template's cadence at 11:
  the template build failed with "shuttle config template drift".

The last `lym gate test --guards --tier 0 --tier 1 --tier 2 ./internal/loomcli` passed (tier2: 2087 of 2087).
The commits for the separate findings were made after one gate run over all the changes together.
The serial tier2 counting run drew a budget notice (93s against 60s) that the gate reports as unconfirmed.

## Self-check

- fix-code-correctness, LOW: the F9 restore put back only the `State` field. Fixed as proposed: the whole record is written back.
- fix-code-consistency, LOW: the Figures bullet on tier2 falling only with tier1 contradicted the new table. Fixed with my own wording.
- fix-proposal, LOW: the F9 restore, the same as the correctness finding. Fixed.
- fix-proposal, LOW: the tier2 bullet, the same as the consistency finding. Fixed.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
No ruling reached this round.
The new figures bear on the finding held by the parent: the reachable counts it quotes, 6,307 and 7,433, came from a tree with unfinished steps.
The measured counts are 7,157 and 8,281.
