## Goal

```markdown
## What the operator decided

`beam.gate_host` gets a new value, `farm-first`, beside `auto`, `local` and `farm`, which keep their meaning.
Under `farm-first`, a tier run of tier1 or above goes to the farm whenever the farm has a free slot for it.
This machine's pool is the reserve: a run waits here only while the farm has no free slot, or the farm is no candidate.
Tier0 and a tier whose `farm` is false place as under `auto`.
The farm runs a full tier about three times as fast as this machine,
and keeping tier1 off this machine leaves its slots to tier0.

The Bolt README's Settings table has one Farm row that shows where tier runs go:
`off` when `gate.farm.enabled` is false, else the value of `beam.gate_host`, such as `auto`, `local`, `farm` or `farm-first`,
with the layer the value comes from, as the other settings there show theirs.
It replaces today's on/off.

## What happens now

`gateslot.ChooseMachine` in `internal/gateslot/chooser.go` sends an `auto` run to the machine with the earlier expected finish,
from the median run times of the latest runs per host, tier and gate key, plus each queue's expected wait.
On 2026-12-11 under `auto`, tier1 calls split evenly between the two machines,
and every tier1 run the weighing kept on this machine had a free farm slot.
A small targeted tier1 run measured 13 to 16 s here against 18 s on the farm,
since the farm's run time includes sending the worktree.

## The change

- Add `farm-first` to the values of `beam.gate_host` in `internal/beamsetting`, its config validation and every help and doc text listing the values.
- Under `farm-first`, when the farm is a candidate and its queue report shows as many free slots as the run asks for, with no request queued ahead of it,
  place a tier1-or-above run on the farm without weighing finishes.
  When the farm has no such free slot, weigh as `auto` does, so a run never waits on a full farm while this machine is free.
- A run under `farm-first` that waits locally moves to the farm as soon as a farm slot frees, at the waiting loop's next re-weighing.
- The placement record names `farm-first` as what decided, so `lym gate report` and a run record show it.
- The Bolt README's Farm row shows `off` or the `beam.gate_host` value, with its layer, in place of on/off.
- `auto`, `local`, `farm`, pinned `--host` calls and the bars in `farmBar` are unchanged.

## Tests

One test of the placement under `farm-first` with a free farm slot and faster local medians, expecting the farm for tier1;
one with a full farm, expecting the `auto` weighing;
the README render test shows the Farm row as `off` with the farm disabled and as the `beam.gate_host` value with it enabled.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - gate-report-omits-farm-first (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
