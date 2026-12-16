```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix agrees with its surroundings and covers each finding's full set.

Findings whose set I left unchecked: none.

No findings. The searches turned up no doc, comment or caller that still states the old behaviour for F1 to F4, and F5 has no set to search.

Outside my scope: `sandboxhub` itself still permits a beam's piecer, so the board and config writes it covers stay open to that piecer. The review and the fix concern only the tender verbs.

Tool calls:
1. Searched the repository for sandbox-reach statements (F3), because my context held only the tender and overview sites.
2. Searched for piecer reach and `PiecerRun` statements (F1, F4), because my context held only part of the docs and callers.
3. Searched for tender caller-rule statements (F2), because my context showed only one span of `docs/overview.md`.

I created no throwaway repositories.
