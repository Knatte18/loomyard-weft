---
dispositions:
  - id: F1
    disposition: fixed
---

# Code review, round 2: fixer report

## Changes

- F1, commit `c6c29067c`:
  - `riseOrigins` (`internal/gatecli/ratchet.go`) no longer credits a count with no source of its own to `CountsLoweredBy`.
    Its doc comment says that such a count gives an empty source, and that a CPU time keeps its per-machine fallback.
  - `internal/gateslot/doc.go`: joined the broken sentence on `counts_source`, `cpu_source` and `landed`.
  - `_lym/landing/summary.md`: replaced the sentence on baselines recorded before this change; `lym loom validate-description` passes.
- F1 follow-up from the self-check, commit `03f07b9a9`, in `internal/gateslot/budgetrecord.go`:
  - The finding line now calls the lacked landing "a landing that lowered a cost baseline of this package",
    not the one that set the baseline the finding rose past.
  - The budget line's way forward and the `LackedCommit` field comment say the same.

No test assertion was added or changed, so no test was red-checked.
`lym gate test --guards ./internal/gatecli ./internal/gateslot` passed before each F1 commit.

## Gate repair

The verify gate refused the run because `//lym:only` markers named the gate key `webster`, which `gate.gates` no longer holds.
The hub's gate config dropped `webster` and `webster-fix`, and `main` already has the matching marker change.
Commit `636837b2b` gives the markers of `TestCLIForm_EveryCommand` and `TestOverview_RealFilePassesCheck`
the same line `main` has, with `weave` in place of the two removed keys.

The next verify run failed on the farm machine `septim`:
`go vet` reported `internal compiler error: panic: assertion failed`
in `internal/hubforge`, built for `internal/hubreconcile.test`.
It repeated on `septim` and did not reproduce on this machine.
The parent judged it a damaged entry in `septim`'s Go build cache, which I did not verify,
and had `main` (`7e06b0e0b`) merged into the branch (`7cdf69e5d`) so that the build no longer reads that entry.
The parent ran the merge; my session is refused `lym fabric merge-in`.

The merge had one conflict, in `internal/loomcli/wiring.go`.
I resolved it with `main`'s side, which removes Webster, and kept this task's slot wait for plan checks,
now on `weaverGeom`'s gate slots.
I dropped the mention of Webster's index from `_lym/landing/summary.md`, which validates.

`lym gate test --gate code-burler-fix --host farm` passed on `septim` over `7cdf69e5d`, with no compiler error.

`lackedBaselineCommit` still takes `CountsLoweredBy` for a rise in any count.
A branch can therefore be told to merge the parent for a landing that lowered another count than the one that rose.
The line no longer claims that the landing set the risen figure's baseline.

## Self-check

- fix-code-correctness, MEDIUM, the finding line credits the lacked landing with "that baseline": fixed.
- fix-code-consistency, LOW, the same defect: fixed, merged with the line above.
- fix-proposal, MEDIUM, the same defect: fixed, merged with the lines above.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
