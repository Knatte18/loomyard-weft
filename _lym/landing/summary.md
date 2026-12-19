# Fold cleanupcli's subpath scratch test into the main cleanup flow

The tests of `internal/cleanupcli` rank among the costliest by the processes and git calls they start.
The package's two hub-backed tests each used a hub of a different shape.
The main cleanup flow now runs over the subpath-anchored hub, and `TestCleanupVerb_ScratchSegmentSweepsTheAnchorOfASubpathHub` is deleted.
Only test code changes.

What the deleted test checked is now checked by the flow:
`--apply` removes an old child of `.scratch` at the prime's anchor and leaves the `.scratch` link pointing where it did.
Because the hub is anchored at a subpath, the flow calls the verb from each worktree's anchor rather than its root.

| Measure | Before | After |
| --- | --- | --- |
| Processes started | 640 | 549 |
| Git calls | 638 | 547 |
| Top-level tests | 6 | 5 |

The drop is modest because the package had only these two hub setups to fold into one.

## Merge danger

**Door:** two-way
**Blast radius:** tests
