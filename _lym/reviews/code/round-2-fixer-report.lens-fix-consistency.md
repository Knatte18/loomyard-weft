```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the F1 fix (the level renamed to `full` in `docs/research/`, plus the summary bullet dropped) agrees with its surroundings.

1. **LOW**: `docs/research/orch-unattended-rules.md`, line 3 against lines 7, 12, 21 and 32.
   - **Problem:** the header still says `Date: 2026-11-29. Read at commit 51f7afe85.` The body now reports what was read there as `beam.autonomy: full`, `full` and "full autonomy".
   - **Evidence:** at that commit the level was named `unattended`; this change set is what renames it. Nothing in the document says the name was updated afterwards, so a reader who checks `role-autonomy.md` or the glossary at `51f7afe85` finds the other name. `docs/research/README.md:7` also says "Each report records its own runs at a point in time and is not rewritten when the code changes."
   - **Scope of the objection:** the rename itself was ruled in scope. The gap is only the missing note, for example "the level was later renamed from `unattended` to `full`" beside line 3.
   - `bolt-readme-settings-study.md:57` has the same tension, but it cites no commit.

No other disagreement found:
- The `README.md:12` gloss matches the retitled document, and the filename link still resolves.
- No cross-reference to the old heading exists.
- The `unattended` at `contracts/orchrole/role-autonomy.md:16` is deliberate.
- Dropping the bullet leaves no other line of `_lym/landing/summary.md` contradicting the research edits.

Tool calls (1 of 6): a `git grep` over non-Go files for the old level name, the old heading and links to the document, because my context held only a `docs/research/` search.
