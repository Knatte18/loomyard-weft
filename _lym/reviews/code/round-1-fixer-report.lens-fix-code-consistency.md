```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the F1/F3/F4 change set.

Finding sets left unchecked: none. F1 (old error texts) and F3 (advice text and `PrimeOfHub` callers) were searched. F4 has no set beyond `PrimeOfHub` itself and its two docs, both covered below.

1. **MEDIUM**, `_lym/landing/summary.md:15` and `:19`, which the fix left unchanged.
   The change description contradicts the fixed code.
   Line 15 says `The test for "a worktree of this hub" is the records sibling alone.`, but `mainWorktreeInHub` now also requires the named main worktree to be a child of the hub.
   Line 19 says `` `PrimeOfHub`'s signature therefore stays as it is, and none of its callers change. ``, but `internal/viewcli/hubs.go` changed: `refuseWithoutPrime` was removed.
   The fixer's write rules treat this file as the change description, and editing it requires `lym loom validate-description`.

2. **LOW**, the new `way forward:` clauses in `internal/hubgeom/primeofhub.go` (zero-prime and read-hub errors).
   `internal/machinesetup/report.go:240` wraps the `HubNeeds` error, which is the bare `PrimeOfHub` error from `internal/machinecli/setup.go:74-76`, as `... went unchecked; way forward: %v`.
   The warning for a hub with no prime now reads `way forward: no worktree of the hub ...; way forward: restore ...`.
   This is the doubling F3 reported, at a sibling it did not name; the two-prime error already doubled there before the fix.

3. **LOW**, `internal/hubgeom/doc.go`, the `PrimeOfHub` paragraph.
   It still gives the records sibling as the only condition (`It asks only a worktree with its records sibling beside it`).
   It omits the new rule that an answer counts only when the main worktree lies in the hub, which the function's own comment now states.

4. **LOW**, the zero-prime text `no worktree of the hub %s with a records sibling resolves`.
   It is now also returned when such a worktree does resolve but its main worktree lies outside the hub (the F4 case standing alone).
   In that case the message states a cause that did not happen.

No throwaway repository was created.

Tool calls:
- grep for the old and new refusal texts across the repository: my context only had a Go and Markdown search for a narrower pattern.
- the `PrimeOfHub` call sites and the `doc.go` paragraph: my context had only the matching lines, not the error wrapping.
- the outer `HubNeeds` wrapper and `_lym/landing/summary.md`: neither had been read.
