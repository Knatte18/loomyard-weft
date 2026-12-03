```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens, checking that the fix covers every member of each set-premised finding.

**Findings left unchecked:** none.
- **F1/F5:** both former `runLints(..., commentLintBase(...))` sites now call `runKeyLints`.
- **F2:** `commentLintBase` is reached only through `runKeyLints`.
- **F4:** my search found no remaining text saying the `comments` step reads from HEAD inside a hub.
- **F6/F7:** no further "stop there" instance of this rule remains. The other "time budget runs out" line is in the darn body, which only the cold fixer reads, and its frame states the budget.
- **F8:** the review named one assertion. F3 is not a set.

**Findings:**
- **LOW**, the `comments` base that F2 and F4 are about: two re-run instructions still name bare `lym loom lint-comments`, which compares only with HEAD. After a commit, it passes over findings that the key's step reports from the merge base.
  - `contracts/stencils/gatefix/gatefix-body-card.md:51` says "A `lint comments` failure: `lym loom lint-comments`". The shared frame of that same prompt says to give it the `--base` the report names.
  - `cutLine` in `internal/gatecli/failurereport.go` says "lint comments has no log, so re-run `lym loom lint-comments` for its findings". `internal/gatecli/failurereport_test.go:226` pins that text.
  - Both predate this round's edits: the branch's earlier base change made them stale, and the review named neither.

**Tool calls:**
1. `git grep` for text saying lints read from HEAD: the context had no repo-wide search for it.
2. `git grep` for descriptions of gate-key comment lints: the context had no list of those sites.
3. `git grep` for "stop there" and time-budget wording: the earlier search predated the edits and did not cover `docs` and `pattern`.
4. Read spans of `docs/overview.md` and `gatefix-body-card.md`: the context held only truncated or single matching lines.

I created no throwaway repositories.
