```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency lens over the round-1 fix change set.

Findings whose set I left unchecked: none (F1, F2 and F4 searched; F3 and F5 are single sites already in context).

LOW: `_lym/landing/summary.md`, "Design decisions": the bullet "The attribute scanner is hand-written rather than a Rust parser. It needs only the end of the leading `#[ … ]` groups" is stale.
The fix made the same scanner (`internal/planglyph/rust_attributes.go`) also find where a restricted `pub(…)` visibility ends and balance nested block comments. The fixer updated the `## What changes` bullet to say so, but not this one.

Nothing else disagrees:
- F1: no other doc or comment still describes the `testdata` skip as Go-only, and nothing still references the removed `skip` field.
- F4: `skipSpaceAndComments` is now called only from `typescript_decorators.go`, and its comment still holds.
- F5: `rustVisibilityEnd` has one caller, whose doc comment matches it.

Tool calls (no throwaway repository created):
1. `git grep` for formatter/`testdata` mentions: the F1 set reaches past the files in context.
2. `git grep` for study wording and skipper names: needed the other callers and cross-references for F2 and F4.
3. `git grep` for format-step docs: needed to check other descriptions of the step for F1.
4. `git grep` for references to the Rust rename rule: needed other descriptions and callers for F5.
