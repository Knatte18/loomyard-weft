```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the change set for F1–F8.

**Sets left unchecked:** none.
- I reran searches for F1, F6 and F7 (statements of the unprefixed exception), F2 (descriptions of `[creel]` lines), F3 (references to the removed match and its client method) and F4 (inject callers and docs).
- F5 and F8 each name a single site.

**Result: no findings.**

Calls made:
1. Searched the repository for references to `TypesInject` and the inject match, because my context held only the pre-fix search.
2. Searched for statements about the bare slash command and the sender prefix, to see the whole set after the edits.
3. Searched for inject callers and docs, because my context did not list who could pass a blank text.
4. Searched `contracts`, `internal` and `docs` for other descriptions of `[creel]` lines, which my context lacked.
5. Read the Messaging section of `orch-role.md` and the Slack siblings, including `wiring.go`, because I had not seen their text.
6. Searched for `NewStrandClient` users, to check that removing `Log` from the hook's interface left nothing dead.
