```yaml
lens: fix-code-consistency
outcome: reported
```

Checked the fix-code-consistency lens over the change set for F1–F9.

**Findings whose set I left unchecked:** none. The sets behind F5, F1, F7, F8, F9 and F2 show no missed member in the paths searched.

**LOW: `PATTERN.md:49` and `pattern/PATTERN-action-scripts.md:3`, the rewritten entry text.**
The F7 rewrite dropped which dobby settles and reports an action. It now says "the dobby settles it, reporting each state once", where it said "the prime's dobby settles the entry". The background rules in the same file still say "the prime's dobby" (the run record and reports sections), and only that dobby is wired for actions (`internal/dobbyengine/doc.go`, "The action step": "Only the dobby wired with Deps.Actions, the prime's, runs it"). Restoring "the prime's" may need a few characters cut elsewhere to stay within the 280-character cap.

Nothing else found:
- **F5:** the three changed refusals were the only "wait until its script has ended" messages the search turned up.
- **F1, F6:** `autonomy-action-release.md` covers failed actions only, and `docs/overview.md` does not say who releases a forgotten draft.
- **F8, F9:** the searches showed no doc that names the `stopped_by` output key or the old start line.

Tool calls (no throwaway repositories created):
- grep for running-action wording in the board, action and hubview packages, contracts and the overview: my context held only the lines of `actionguard.go`, not sibling messages.
- grep for draft-release, stop, start-line and PATTERN references in docs, contracts and packages: the parent's search predated the edits and did not cover these terms.
- read of the sibling release stencils, the overview's action section and the closing-rule selection in `internal/relayengine/item.go`: none of these were in my context.
