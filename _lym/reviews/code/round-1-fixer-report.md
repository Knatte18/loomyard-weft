---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The status stays open rather than acted-on, since only gap 9 of the study is built; the preamble and index outcomes open with \"open; gap 9 is acted on\" and name the slug, as docs/research/README.md asks of an outcome and as it keeps other partly acted-on studies."
  - id: F2
    disposition: fixed-differently
    reason: "The proposed line also had to name another hub's board, where a run agent's note gets no default project, and docs/overview.md states the same default, so it got the matching sentence."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The proposed one-line sentence is over the comment line-length limit and a break inside it is refused by the comment lint, so the same fact is written as two sentences."
---

## Changes

- F1 (fixed differently): `docs/research/goal-driven-research.md` preamble outcome and `docs/research/README.md` index outcome now say the study is open and gap 9 is acted on (`4a00fec60`, `763de2b53`).
- F2 (fixed differently): `contracts/stencils/loom/loom-fragment-run-limits.md` and `docs/overview.md` say when a note stays in the root (`7e1f3d2db`, `8d6c540a9`).
  The overview sentence has no other-hub case, since its paragraph already speaks of the hub's own runs only.
- F3: the `notice` sentence in the help of `upsert-batch` and `merge` in `internal/boardcli/cli.go` names the chosen project (`1fb401d6c`); the help length guard passed.
- F4 (fixed differently): the `HubShortname` doc in `internal/boardengine/config.go` says the shortname also decides the default project (`59d1b3c80`).

F1 and F2 each have a second commit, made after the self-check.
No test was added or changed, so none was red-checked.
One `lym gate test --guards` call failed on the CPU cost budget of `contracts/stencils` (4.5 s against 4.3 s allowed); the same tree passed on the next call.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, `docs/overview.md` states the default without its exception: fixed as proposed.
- fix-proposal, MEDIUM, F1 status `acted-on` for a mostly unbuilt study: fixed as proposed.
- fix-proposal, MEDIUM, F1 outcome names no commit or slug: fixed as proposed.
- fix-proposal, LOW, F2 misses a note on another hub's board: fixed with own change, a shorter qualifier in the same sentence.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
