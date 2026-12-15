# Raddle picks arras only past four darns; discussed tasks run light

Seven landed `arras` runs on profile `solid` averaged $53.02 and 17.19 hours each, against $7.17 for a `darn` run on `light` and $14.07 for a `darn` run on `solid` (`lym report cost --since 2026-12-13`).
Two causes sat in the code.
The raddle template kept a part `arras` whenever it shared one interface or data shape, which almost any multi-file part does.
It also gave an `arras` part no profile rule, so every such part took the recipe default, `solid`.

## What changes

- The raddle template states the new rules, and the raddle checks enforce them in `internal/raddleparser/check.go`:
  - `darn` is the recipe of every part that can run as darns.
    A bug fix, or an enhancement inside frames and patterns the code already has, is a `darn` part.
  - A part is `arras` only when it cannot be cut into at most four chained `darn` parts.
    Its `cost_line` states why as `not four darns: <why>`; a part without that reason is refused (`arras-unreasoned`).
  - Every part takes `light`.
    The one exception is an `arras` part whose change crosses a trust or process boundary, such as tenting, the broker, release or the farm.
    It may take `solid`, and its `cost_line` names the boundary as `crosses the <name> boundary` (`profile-boundary-unnamed`).
    Any other profile is refused (`profile-not-allowed`).
  - Filing runs skip these checks, as they skip the other approval-time checks.
  - The template drops its old `docs`, `research` and `driver` profile lines, since the checks now refuse those profiles on a part.
- A discussed task that names no profile resolves to `light` when `light` holds a block for its recipe, else to the recipe default.
  The rule lives in the new `runprofile.Profiles.TaskProfile`.
  Run seeding, the usage record, the driver-run matcher and the role-request settings (`profileRunSettings` in `internal/orchcli/rolerequests.go`) all resolve through it.
  Seeding passes the task's discussed flag through `battenshed.RunSettings.Discussed`.
- A write that releases a task of recipe `arras` with no stored record is refused (`internal/boardengine/arrasrelease.go`).
  The run start refuses it the same way.
  Both refusals name a `motif` run as the way forward; the start refusals formerly named `tapestry`.
- `internal/heddleengine/board-policy.md` says `motif` is for building something new whose scope needs real planning, never for a bug fix or a light enhancement inside existing frames.
  It also says never to set `recipe: arras` on an entry, since arras runs only on a part a raddle run files from a motif's stored record.
- `contracts/specs/raddle-proposal-spec.md` documents the profile rule and the `not four darns` reason.
  The study `docs/research/arras-second-plan-review-worth.md` is marked acted-on, and its index entry in `docs/research/README.md` matches.
  Doc comments and `docs/overview.md` that said a task naming no profile takes its recipe's default now state the discussed-task case.

## Design decisions

- The `solid` exception for boundary-crossing `arras` parts follows `docs/research/arras-second-plan-review-worth.md`, which finds the second plan review pays off on tenting, broker, release and farm runs.
- `profileRunSettings` passes the discussed flag to `TaskProfile` only for a recipe with no Discussion of its own.
  A `tapestry` or `motif` run is seeded with its recipe default and gets flagged discussed mid-run by its own Discussion approval, so resolving it to `light` afterwards would judge role keys against a block its pair never held.
  An `arras` task is seeded `light` and keeps resolving to `light`.

## To check by hand

- Merge danger: the grading is explained under its heading; confirm it at `internal/runprofile/runprofile.go` (`TaskProfile`) and `internal/boardengine/arrasrelease.go`.
- Template profile rule: confirm `contracts/stencils/raddle/raddle-template-agent.md` offers raddle no profile that `sketchProfiles` in `internal/raddleparser/check.go` refuses.
- No raddle proposal was run end to end against a stored decision record; only the unit tests exercise the new checks.
  Run `lym loom raddle-propose` on one and confirm it files `light` parts and an `arras` part carrying a `not four darns:` reason.
- Release an `arras` task with no stored record and confirm the refusal names `motif`.

## Merge danger

A revert does not undo the new meaning of the `defaults` entry for runs already seeded or for refused writes,
and the change reaches board releases (`internal/boardengine/board.go`), seeded run profiles (`TaskProfile`) and raddle approval checks (`sketchProfiles`), not the board alone.

**Door:** one-way
**Blast radius:** hub
