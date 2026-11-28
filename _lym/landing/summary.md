# Name each implementer's batch profile in its own config

Webster and Weaver both grouped cards by the one `batcher.active` key, whose template value is `wide`.
`wide` is sized for a Webster fork, which inherits a large start, so few large batches pay off there.
A Weaver batch session inherits no start, and its cost grows with the batch's length.
In `docs/research/weaver/bench-2026-11-28/report.md`, plan 1, such a session grew from 15k to 401k in batch 1,
past the 300k budget `wide` is meant to hold.

## What changes

- `webster.yaml` and `weaver.yaml` each gain `batch_profile`, naming a profile under `batcher.yaml`'s `profiles`.
  Webster's template names `wide`; Weaver's names `identity`, one card per batch.
- `batcher.yaml` keeps only `profiles`.
  `active` is retired: a layer file or a task's run settings that still set it are refused,
  and the refusal names `webster.batch_profile` and `weaver.batch_profile`.
- Weaver's template ladder changes from `sonnet[medium]`, `opus[medium]`, `opus[high]`
  to `haiku[medium]`, `sonnet[medium]`, `opus[high]`.
  A one-card session is expected to stay small, where Haiku is cheap,
  and the higher rungs take over after a failed attempt.
- The config check for `batcher.yaml` builds every profile, not only a selected one,
  so a broken profile that no implementer names is refused too.
- Preflight resolves both implementers' profiles for a recipe with an Implementer row.

## Design decisions

- The profile choice belongs to the implementer, so `batcher.Active` is replaced by `batcher.Named`,
  which takes the profile name and the config key that chose it, for the refusal to cite.
  An empty name still resolves to `identity`.
- The reinterpretation `batcher-active-retired` removes `active` from a hub's `batcher.yaml`.
  It does not carry the value over to either implementer.
  A hub that had set any value other than `wide`, an empty one included,
  gets `wide` for Webster until `webster.batch_profile` is set.
  Weaver gets `identity` until `weaver.batch_profile` is set, whatever `active` held.
  The rewrite line states the removed value and how to set the new keys.
- Loom's full wiring resolves Webster's profile, so a `webster.batch_profile` naming no profile refuses
  the fully wired verbs, in a Weaver run too.
- A `weaver.batch_profile` naming no profile is left to Preflight and to the Weaver row, which goes Stuck.

## To check by hand

- No Weaver run on the new ladder was launched, so `haiku[medium]` is untried live and its cost is not measured.
- The batcher module's registration in `internal/configreg`: check that
  `TestLookup_BatcherRetiresActiveAndChecksEveryProfile` fails if the reinterpretation or the every-profile check
  is dropped, since without the reinterpretation an upgraded hub that still sets `active` is refused at every load.
- The profile faults in `internal/loomcli/wiring.go`: check `TestWire_BatchProfileFaults`.
  An unknown `webster.batch_profile` refuses at wiring.
  An unknown `weaver.batch_profile`, or a Webster profile removed from `batcher.yaml` after wiring, fails Preflight.
- A `weaver.yaml` that does not load, in the same file:
  check that it is refused with `weaver.yaml` named, not as a batchifier fault.
- The blast radius below: check it against the config loading, both implementers, loom's wiring and Preflight,
  and the reconcile that this change touches.

## Merge danger

**Door:** one-way
**Blast radius:** hub

The hub-wide reconcile removes `batcher.active` from the hub's `batcher.yaml`, and a revert does not restore it.
An older binary then fills the missing key from its own template, `wide`, whatever the hub had chosen.
A mistake here reaches batcher config loading, both implementers, loom's wiring and Preflight, and the reconcile.
Weaver runs change in batch size too: from the profile `batcher.active` named, `wide` by default,
to `identity`, one card per batch, until `weaver.batch_profile` is set.
A hub that does not set `weaver.ladder` itself also moves to the Haiku-led ladder.
