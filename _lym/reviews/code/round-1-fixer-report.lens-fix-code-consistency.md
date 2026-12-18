```yaml
lens: fix-code-consistency
outcome: reported
```

Task: checked that the fix change set agrees with its surroundings and covers each finding's full set (fix-code-consistency).

Sets left unchecked: none. I searched the sandbox admission sentences (F4) and the descriptions of the grant (F2) across `internal`, `cmd`, `pattern`, `PATTERN.md` and `docs/overview.md`, plus the studies (F1). F3 I judged from the file already in context, and F5 has a single site.

**LOW: `internal/sandboxhub/sandboxhub.go`, the `RunMayWrite` doc comment (`// RunMayWrite reports Permits for a write into the hub at hubPath.`)**
- F3 rewrote the sibling comments so they no longer describe themselves through another symbol, but left this one with the same defect.
- The fix also edited this function's body, and it now passes `Permits` to `mayWrite`.
- The comment predates the change, and the review named only `permits` and `mayWrite`. It can still be reworded to state its own contract: whether a run session may write the hub at `hubPath` as a sandbox.

Nothing else found:
- `PATTERN-strand-broker.md:31`, the twin of the F4 sentences, already names the orchestrator in the same sentence.
- The other descriptions of the grant agree with the fix, including `sandboxcli`, `docs/overview.md`, the judge's refusal text and the `Decide` doc.

Tool calls:
1. Grep for run session and task strand admission sentences: my context showed only the review's three F4 sites.
2. Grep for `sandbox_hubs` and `drift defer` descriptions: my context lacked the other places that describe the grant.
3. Read the lines at `PATTERN-strand-broker.md:31`, `grants.yaml` and the `sandboxcli` package doc: these files or lines were not in context.
4. Read `judgeCaller` in `judge.go` and grep the studies for the drift-defer finding: neither was in context.
