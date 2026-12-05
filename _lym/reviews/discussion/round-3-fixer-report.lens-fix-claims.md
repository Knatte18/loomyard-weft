```yaml
lens: fix-claims
outcome: reported
```

Task: check that the claims in the fixer's changed text hold against the code at HEAD (fix-claims lens).

**Claims checked and found to hold:**
- **D5, guard runs after the draft rule.** `applyDraftRule`, then `stampReleases`, then `checkIntakeStrand` run in that order in the `Board` write path (`internal/boardengine/board.go:177-185`).
- **D5, the triage write passes no released slug.** Only a promote whose recipe is raddle passes one (`board.go:160-168`). The strand may set only recipe `darn`, so the guard refuses a raddle promote on its recipe anyway.
- **D5, "names no status, null or `""` passes, and the task reads draft".** A note loaded as a note is not a loaded task, so `applyDraftRule` drafts any empty status (`draft.go:34-45`). A draft task is not `Queued` (`queue.go:14-16`), so `stampReleases` stamps nothing.
- **D5, "another status, one `ApplyPatch` stores as the write names it".** `ApplyPatch` overlays the field as given (`task.go:588-594`), and `normalizeTask` has no status check, so a named non-draft status survives for the guard to refuse.
- **D4, "the orch's Releasing notes pass, which takes every draft task".** `contracts/orchrole/role-autonomy.md:188-190` says "and every draft task".
- **Constraints, `TestDraftStatus` row.** The row "a note upserted to a task with a null status reads draft" exists at `internal/boardengine/draft_test.go:62`.

**Findings:**
- **LOW.** Acceptance, boardengine refused list: "a release of a task the write made (a status other than `draft`)". Under the rule this round's D5 states, a create write cannot release its task, because an empty status is always drafted. The only refused case is a named non-empty, non-draft status, such as `done`, and that is not a release: `releases()` counts only a task left queued, meaning one with an empty status (`queue.go:95-100`). The row should say what D5 refuses: a create write that leaves its task a status other than `draft`.

Tool calls:
1. grep of `normalizeTask` status handling, `Queued`, and the `promoted` return sites in `internal/boardengine`. My context lacked `normalizeTask`, `Queued` and where a promote is built.
2. `sed` of `board.go:600-645` (`PromoteTo`). My context lacked when a promote returns `promoted`, which decides when a released slug is passed.

I created no throwaway repository.
