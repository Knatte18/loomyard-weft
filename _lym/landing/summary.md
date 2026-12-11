# A new hub's clone no longer warns about config reinterpretations

`lym fabric clone` of two repositories with no prior hub data logged two `hubreconcile` warnings:
a reinterpretation notice flagging `loom.code.auto_accept` and the unset `orch.remote_control`,
then that no notifier was installed, so the orch was not mailed.
A new hub has no earlier value whose meaning could change.
It now records every registered reinterpretation as applied, without running it, and reports nothing.

## How it works

- `hubreconcile.MarkReinterpretationsOnFirstWrite` writes every `_lym/config/reinterpreted-<id>` marker
  on a board that holds no registered module's config file.
  On a board that holds any such file it writes nothing, so hubs and joins with such a board behave as before.
- `CloneAndWire` calls it before its first hub-wide config write, and the markers join that commit.
  The order matters: the clone writes the hub-wide files itself,
  so by the time the reconcile walk runs, a new board no longer looks empty.
- The reconcile walk and `lym fabric reconcile` call it too, for a board left with no config,
  as by a clone that stopped before its config write.

The hub trial study and its index entry now record this gap as acted on, with the study's other gaps still open.

`TestAreaHubRefusal` in `cmd/lym` now sets `FABRIC_SKIP_PUSH=1`:
a detached board pusher it started could still be writing while the test removed its temporary directory.

## To check by hand

- No real `lym fabric clone` of two fresh repositories was run by hand.
  `TestCloneAndWire_NewHubMarksEveryReinterpretationAndMailsNothing` drives the clone from local bare repositories
  and checks that the orch gets no mail and every marker is tracked.
  It does not inspect the log.
- No test drives `lym fabric reconcile` over a board with no config (`writeHubWideConfig`,
  `internal/fabriccli/reconcilereport.go`).
- `lym config reconcile --layer default --apply` also writes hub-wide config and does not mark.
  Run on a board with no config, it would leave the later walk to apply the reinterpretations.
- The clone and `lym fabric reconcile` look only at the board, and mark before `ReconcileHubWideAt`,
  which can seed an absent board file from the prime's copy.
  Check that no hub with an empty board and values in the prime still needs a reinterpretation applied to them.
- The two clone warnings stay gone only while `CloneAndWire` marks ahead of its config write
  (`internal/fabriccli/clone.go`): marking in the walk alone is too late.
- `internal/hubreconcile/doc.go`, the `reconcileHubWide` comment in `walk.go` and `pattern/PATTERN-config-layers.md`
  describe where a first config write is detected, and must keep naming the clone as well as the walk.
- `TestEnsure_FirstConfigWriteMarksEveryReinterpretationAndMailsNothing`
  (`internal/hubreconcile/ensure_integration_test.go`) builds a board with no config by removing its config directory.
  That stands for a stopped clone's board, not a completed clone's, which the clone test above covers.

## Merge danger

**Door:** one-way
**Blast radius:** config
