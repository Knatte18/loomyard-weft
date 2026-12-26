```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix for F1–F5 against its sibling docs, references and source sets.

**Sets left unchecked:** none in full. F3 was checked only by keyword search for stated bounds (the fixer's searches and my discovery-section search), not by reading every cited document whole.

**Findings**

1. **LOW**: `docs/security.md`, Secrets by name only ("the orch's session is exempt from the guard that refuses it"), and item 3 of the note `accept-open-security-risks`. Both name only one of the two exempt sessions.
   - Evidence: `pattern/PATTERN-fabric-boundary.md`, Weft commits, says "bar one whose launch spec sets `AllowPush`: the orch's, and a `lym shuttle run`'s when the operator's own shell or an orch starts it."
   - So a `lym shuttle run` that an orch starts can also run a raw `git push` with no secret check, and the operator is asked only about the orch's session.

2. **LOW**: `docs/security.md`, the config-write bullet ("A task session is also refused every other hub-wide config write, bar those to a sandbox hub"). The sandbox exception leaves out that the `creel` module stays refused there.
   - Evidence: `internal/configcli/hubwide.go`, `hubWriteRefusal`, refuses a task session a write of the `creel` config even when the hub is one its own hub owns as a sandbox (`module == creelconfig.Module`, "a write of the %s config is refused from the task session %s, which writes this hub only as a sandbox").
   - The page therefore says such a write goes through when it is refused.

No sibling is stale otherwise:
- `PATTERN.md`'s link, the study and its index line, and `_lym/landing/summary.md` hold no count or claim the fix changed.
- No other file under `docs` or `pattern` repeats the old config-write claim.
- The note's list and brief match the page's open risks.

**Tool calls**
- Read `_lym/landing/summary.md` and searched the markdown files for references to the page, the old commit and the note: the change description and those references were not in my context.
- Searched `docs`, `pattern` and two package docs for the old config-write claim, and the discovery section of `lymnet/peerservice/doc.go` for bounds: neither was in my context.

No throwaway repositories created.
