```yaml
lens: fix-code-consistency
outcome: reported
```

Task: checked the fix's change set for agreement with its surroundings and for complete coverage of each finding's set.

**Sets left unchecked**
- F6: its set is every assertion the original change dropped. I did not diff the deleted `hubmutation`, `weftskippush`, `clonereinterpret` and `worktreeseam` test files, or the `cli_test.go`, push and sync, and add and reconcile rewrites, against their replacements.

**Findings**

1. **MEDIUM.** `internal/fabriccli/removelanding_integration_test.go:106`, the `TestCommand_RemoveScenario` doc comment.
   - It still says the test drives the teardown "over two landed-pair hubs". F4 restored the two-row loop, so there are now three.
   - The fix updated the later sentence ("teardowns each take a further copy") and the summary ("three copies"), but not this line. My grep confirms it is still there, and it is committed.

2. **MEDIUM.** `_lym/landing/summary.md`, `## Lookups still run through git`: "No board note was filed for them."
   - The decision record says: "file a board note naming the remaining remote get-url and config --list call sites, only if they remain after df347ad19". The summary itself lists sites that remain, and F7's `fix` asked for the note.
   - A run may write another board entry ("a write of another board entry" stays allowed, `review-format.md`), so the step can be carried out. File the note and have the summary say so, or record why it is left to the parent.
   - My grep of non-test Go found no spawn site beyond the three the summary lists. The `refscanner.go:587` hit is a `case` label, not a spawn.

3. **LOW.** `_lym/landing/summary.md`, opening paragraphs.
   - The intro still says the change drops re-tests of rules that `fabriccore`, `fabricengine` or `pairteardown` tests "already pin", and that "Each verb keeps its CLI contract: envelope keys, …".
   - The `## Dropped` list the fix rewrote now says that nothing holds the archive-tag behaviour, and that no other test holds clone's empty `seam_warning` envelope field. Both contradict the intro.

The F8 figure has no stale twin: `3,502` no longer appears in `docs`, `internal` or `_lym/landing`.

**Extra tool calls**
- Grep of non-test Go for `get-url` and `config --list`: the fixer's F7 search covered only `gitexec` and `gitrepo`.
- Grep for `3,502`, the copy-count wording and the task slug: my context did not show whether any other file repeats the old figure or count.
