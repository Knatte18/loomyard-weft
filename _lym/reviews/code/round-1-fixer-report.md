---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

## Changes

- F1 (commit 226427fd6): `RunMayWrite` now says to run `lym creel inbox` once in a worktree of the kept hub.
  Red-checked: `TestRunMayWrite/SecondCloneOfAListedSandbox` failed against the old message.
- F2 (commit 600fcf347): added `hubregistry.ErrSharedShortname`, matched only by the several-hubs refusal, which still matches `ErrUnresolved`.
  `Judge` passes through on it alone, so a target no hub records keeps the judge's way forward.
  Red-checked: `TestLookup/SharedShortnameRefusedNamingBothPaths` failed with the `ErrSharedShortname` match removed.
  No `Judge` test was added.
- F3 (commit 2b727bbd5): the keeper's hub-held refusal now names this hub's path too.
- F4: the change description's blast radius is `refusals`.
  Its account of the judge pass-through, the F1 step and the new sentinel was brought in line with F1 and F2.
  `lym loom validate-description` passes.

Each code commit passed `lym gate test --guards` over the packages it changed.

## Self-check

The forks of `fix-code-correctness`, `fix-code-consistency` and `fix-proposal` each returned no findings.

## Disputed

## Deferred

## Rulings
