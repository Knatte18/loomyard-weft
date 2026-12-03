```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check that the fix covers every member of each set-premised finding.

Unchecked findings: none of the set-premised ones (F1, F3, F4, F5). F2, F6 and F7 have no set premise.

**MEDIUM: F1/F3 twin left unfixed in `docs/overview.md:2002-2003`.**
- The text still reads "Batten records the confirmation for itself and spawns nothing, so a second driver is never stacked." and "The bootstrap itself is idempotent against a driver already alive."
- This is the claim the fix removed from `Call`'s doc (`internal/battenshed/innerrun.go:353-356`) and from `InnerRunDeps.Spawn`'s doc (`internal/battenshed/deps.go:169-172`).
- Both of those now say a live Go driver holding no lock yet may get a second driver process started, and the loser exits. The overview contradicts them.
- The `driver_starting` sentences added for F5 at `docs/overview.md:1288-1290` sit in another section and do not correct it.

**LOW: F5 set misses `lym loom start`'s long help (`internal/loomcli/start.go:607-619`).**
- The help lists `start`'s refusal kinds: `merge_in_progress`, `driver_not_parked`, `owned_elsewhere` and `paused`.
- It does not mention `driver_starting`, which is a refusal of `start` only. The fix added it to `internal/loomcli/doc.go` and `docs/overview.md`.

F4: no other site claims `resume` returns `driver_starting`.

Tool calls (6):
1. Grep for idempotence and second-driver claims (F1/F3): my context lacked the sites outside the files the fixer read.
2. Grep for sibling refusal kinds `driver_busy` and `owned_elsewhere` (F5): my context lacked the other places that list kinds.
3. Grep for `driver_starting` and spawn-error claims (F1/F4): my context lacked the repo-wide mentions.
4. `git grep` of `docs/overview.md:1990-2015` and `internal/battenshed/doc.go`: my context had not shown either span.
5. Grep of `internal/loomcli/start.go` for refusal kinds: my context showed only lines 430-549 of it.
6. Read of `internal/loomcli/start.go:578-622`: my context lacked the command's long help.

No throwaway repositories created.
