---
round: 1
ledger:
    - key: viewcli-test-asserts-old-no-prime-text
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: hub-registry-route-not-built
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: viewcli-way-forward-stale-and-doubled
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: claimants-are-prime-names-not-children
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
---
Round 1 opened four keys.

- `viewcli-test-asserts-old-no-prime-text` (F1): the reworded zero-prime error of `PrimeOfHub` breaks `TestListHubs`; the card's verify gate covered only `internal/hubgeom`.
- `hub-registry-route-not-built` (F2): only the records-sibling route of the first Wanted bullet exists, so a prime without its sibling no longer resolves. The run's parent chooses between building the registry route and ruling that the sibling test is enough.
- `viewcli-way-forward-stale-and-doubled` (F3): the advice about an extra clone no longer matches the zero-prime cause, and the two-prime error shows two way-forward clauses.
- `claimants-are-prime-names-not-children` (F4): a child that is a linked worktree of an outside repository yields a name that is no directory of the hub.
