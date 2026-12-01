```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals this round's fixes carried out and name what they break.

1. **MEDIUM** · `internal/fabricengine/clone_adopt_test.go:201`, the doc comment of `TestCloneHub_AnchorAdoptPath` (F4).
   The comment still says "A re-clone with a matching --subpath succeeds", but F4 deleted that clone, so the test no longer runs it.
   Evidence: the comment at lines 198-203 against the removed `matchParent`/`matchRes` block. "Neither writes a marker on the board" (line 202) also still counts two re-clones.

2. **LOW** · `internal/fabriccli/cli_refusals_test.go`, the deleted `WarpPathWithNonPushVerb` row (F4).
   The row was not a duplicate: it alone drove the `injectedWarp != ""` half of `weft_verbs.go:83` with a non-push verb. With that half removed, `lym fabric status --warp-path x` would stop refusing and I found no test that would fail.
   Evidence: the other `--warp-path` uses are pushes passing both flags (`hubmutation_integration_test.go:42,99`, `roleguard_test.go:523`) or role-guard cases on `add` and `clone` (`roleguard_test.go:326`). I read this from grep and broke no code. The rewritten header still speaks of "the push-only path flags' gate", and only the weft flag is now tested there.

I found no breaking case for the F1, F2, F5, F6, F8 or F9 changes, or for F3's fallback text. F3's list of later commits matches the non-merge log of the fabric paths, and the helpers the cuts could have orphaned are still used.

Tool calls:
- grep of trimmed tests' doc comments: my context held only spans of those files.
- `git log` on the fabric paths plus helper use counts: needed to check the doc's commit list and orphaned helpers.
- grep for `--warp-path` and `injectedWarp`: other coverage of the deleted row was not in context.
