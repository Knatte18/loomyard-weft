---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "Rewritten as asked, except for four parts the proxy events file does not bear out. It names no hub, so the page names none. It records bytes and no requests, so the page does not say a tunnel's 1.9 KB preceded its first package request. 6 of the 27 cut starts ended with status 1, so the page does not say the restores ended with status 0. The 4.2 KB maximum is not on 2026-12-18 or 2026-12-19, so it carries its own date range."
---

## Changes

- F1: the outcome clause in `docs/research/trial-step3-rer-1b9c97-decisions.md` and in its `docs/research/README.md` entry now states what was done and names `tent-session-bytes-overrun`.
  Commit `de8c4fba1`.
- F2 (fixed differently): the restore bullet under "What the block bounds" in `docs/tenter-network.md` now states the dated measurement, its source and what is only expected.
  Commits `d3310425e` and `019a3f8fa`.
- F2: `_lym/landing/summary.md` no longer states the claims removed from the page; `lym loom validate-description` passes.
- No test added or changed, so none was red-checked.
- `lym gate test --guards` passed before the fix commits and again before the self-check commit.

What the events file `~/.local/state/tenter/lym-agent-events.jsonl` showed for F2's unverified part:
what makes a restore open 16 tunnels rather than one could not be shown, so the page names no condition.

## Self-check

- fix-code-correctness, MEDIUM, 4.2 KB given the wrong dates: fixed as proposed.
- fix-code-correctness, LOW, stated cause false for the one-tunnel restore: fixed as proposed.
- fix-code-consistency, MEDIUM, change description still carries the removed claims: fixed as proposed.
- fix-code-consistency, MEDIUM, 4.2 KB given the wrong dates: fixed as proposed (same as the first line).
- fix-code-consistency, LOW, "then in force" implies the budget changed: fixed as proposed.
- fix-proposal, MEDIUM, 4.2 KB given the wrong dates: fixed as proposed (same as the first line).
- fix-proposal, LOW, page suggests the budget made six starts fail: fixed with own change, since the finding proposed none.
  The page says the six began during the test runs the trial records as failing on a refused loopback bind.
- fix-proposal, LOW, stated cause false for one restore: fixed as proposed (same as the second line).

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
