---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The proposed text was applied and then narrowed to a route that allows only GET, since the message as proposed let an operator add a route that writes to GitHub."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "The comment says what the proposed text says, reworded because the comment lint refused the proposed line breaks."
  - id: F8
    disposition: fixed
---

# Code review round 1: fixer report

## Changes

- F1: `pattern/PATTERN-tent-exits.md` has the `deny_body` rule of the shipped `anthropic` route again,
  and the Network section's `Held by` names `TestAgentPolicy_MatchesTenterLymAgentTestData`.
- F2 (fixed differently): `ErrNoTentRoute` in `internal/githubclient/transport.go` names a host shell,
  or a GET-only route in the hub's tenter policy followed by `lym tenter approve`.
- F3: `_lym/landing/summary.md` has a `Test executables` section.
- F4: the summary's `Not run` section names only the smoke test, and its `deny_body` sentence matches the pattern file.
- F5: the two stale lines are gone from the package comment of `internal/tenting/tenting.go`.
- F6: the GitHub writes rule and its PR-Review bullet word the two routes as a hub's own,
  and the section says no test holds their `allow` lists.
- F7 (fixed differently): the comment on `docsLinkAllowlist` fits the entry it holds.
- F8: the summary's blast radius is `lym`.

`lym loom validate-description` passes on the summary.
No test was added or changed, so none was red-checked.
The summary is left uncommitted, as a record under `_lym`.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, the PR-Review bullet still stated the `github` route as existing: fixed.
- fix-proposal, LOW, the F2 way forward did not limit the route to GET: fixed.
- fix-proposal, LOW, the same PR-Review bullet: merged with the consistency finding, fixed.

## Disputed

## Deferred

## Handed to the parent

## Rulings
