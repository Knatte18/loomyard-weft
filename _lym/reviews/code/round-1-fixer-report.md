---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed sentence says upsert and merge name entries by slug only, but merge's set_status takes slug, id or handle (merge --help in internal/boardcli/cli.go, parsed by resolveLookup). The sentence written limits the slug-only claim to upsert and to merge's upsert and remove_slugs."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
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

# Fixer report — code review round 1

## Changes

- F1, `contracts/specs/board-entry-types-spec.md`: chaining applies to overlapping tasks that wait on the same entry, and a role's own instructions decide which waits to set or leave out.
- F2, `plugins/ly/skills/board/SKILL.md`: the lead sentence covers merge and remove, and the pointers name `board policy operator-word` and the wait rules.
- F3, same file (fixed differently): the handle rule now names the verbs that take one.
- F4, `internal/boardcli/cli.go`: `set-deps --help` says a done `user` note meets the wait.
- F5, `_lym/landing/summary.md`: `## To check by hand` states which tests ran, the file-length test among them, which passed.
- F6, `internal/boardcli/cli.go`: the `list --text` usage says what the `P0` row is and when it shows.
- F7, `_lym/landing/summary.md`: the missing rules are listed, the `P0` row under `--help`, and the chaining line matches F1.
- F8, `contracts/specs/beam-triage-spec.md`: the overlap rule is cited as `lym board entry-types`.
- F9, `internal/boardcli/picklists.go`, `docs/overview.md`, `contracts/specs/specs.go`: the four descriptions cover paths and waits, or labels, waits and body.
- F10, `internal/boardcli/picklists.go`: `labels --help` names `user` and `sketch`.

No test was added or changed, so no red check applies.

All groups were edited in one round and passed one `lym gate test --guards ./internal/boardcli ./contracts/specs` run before the per-group commits.
The later F6 wording commit passed `lym gate test --guards ./internal/boardcli`.
`lym gate test --tier 1 ./internal/boardcli` and the file-length test in `cmd/lym` pass.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal, MEDIUM, the summary claimed tests pass that had not run at tier 1: fixed; the tier-1 run of `internal/boardcli` was made and passed, and the summary says what ran.
- fix-proposal, LOW, the `--text` usage read as if the `P0` row always shows: fixed.

## Disputed

## Deferred

## Handed to the parent

## Rulings
