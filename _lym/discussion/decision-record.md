## Goal

```markdown
Makes config reconcile report and migrate stale or misplaced `beam.yaml` values instead of failing a load or leaving them silent,
and makes the walk that moves beam keys off the board drop a key only once the prime's upstream holds it.

## A beam value left in the default file can still fail a config load

### Seen

The board tidy after `p0-is-the-hub-beam-value` (`0ea9c2bf6`) found that a value left in the hub's default `beam.yaml`, because its key does not take a value from that file, can still fail a config load.
The push-order window of the same landing is the board-walk section below.

### Idea

A key the default file may not set is reported by reconcile and ignored by the load, never a failed load; reconcile's notice names the key and the file to move it to.

## Autonomy rename left unattended in every worktree's beam.yaml

Imported from [issue #317](https://github.com/Knatte18/loomyard/issues/317).

After `bc7ba275d` (rename `beam.autonomy` level `unattended` to `full`) landed and deployed on one machine at 09:57 local, DOBBY refused `beam.autonomy` for every run in flight, so their notices carried `autonomy: false`.

The change says reconcile rewrites the hub's `beam.yaml` once per hub, and a per-machine marker rewrites the local `beam.yaml` of every worktree but the prime.
Neither happened, and no reconcile notice reached the orch.
`autonomy: unattended` stayed in `_lym/config/beam.yaml` (the worktree layer, a symlink into each `-weft` records worktree) of the prime and of five task worktrees: farm-core-connect, landing-batch-gather-window, severe-halt-post-stall-chase, hub-wide-max-runs, stale-overview-help-leftovers.

DOBBY's refusal named `lym config beam --set autonomy=...` "in that worktree, or in the task's run_settings".
The orch fixed it by hand with `lym config beam --layer worktree --set autonomy=full` in each of those worktrees (and a `--layer local` override first).
Those worktrees are fixed; what stands is the migration for the next renamed value.

Expected: a value rename's migration rewrites the worktree-layer `_lym/config/beam.yaml` of every task worktree, or the reconcile notice names each file with its command.

## Moving beam keys off the board can race the prime commit across machines

### Seen

Code-Review round 1 of `p0-is-the-hub-beam-value` raised F3 (MEDIUM).
The walk that moves beam keys from the board into the prime's `beam.yaml` drops them from the board and commits the prime in two detached pushes, in no set order.
A machine that pulls the board before its prime holds the move commit resolves every moved key from the template until its prime pulls that commit, with an older build and with the new one.
The run accepted the window under full autonomy.

### Idea

In the walk that commits the move, drop from the board only the keys the prime already sets (`PrimeSets`).
Drop a moved key on a later walk, once the prime's upstream branch holds a `beam.yaml` that sets it.
That keeps an older build's fallback until the prime commit is on origin; it needs a fabricengine call that reads a file at the prime's upstream ref.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - missing-root-cause-trailer (class consistency, severity MEDIUM, open in rounds 1)
  - reinterpret-flags-contradict-worktree-rename (class consistency, severity MEDIUM, open in rounds 1)
  - waiting-prime-set-key-no-test (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
