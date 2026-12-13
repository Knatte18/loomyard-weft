# Gate fixer reply

Fixed both listed failures in one `fix:` commit.
`lym gate test --gate darn-write` passes with no failures, `lym loom lint-comments` is clean, and the worktree is clean.

- `TestEngineTests_StayWithinTheBuilderCallCap` (68 calls, cap 66): the cap is unchanged.
  The expiry and squash tests now share `newBroadOneRepoHub` in `broadrig_test.go`,
  and `seedFabricConfig` commits the config through the existing `commitFile` helper instead of `hubforge.SeedFabricConfig`.
- `TestDeleteRemoteTagsLeased/each_tag_in_one_call_is_answered_its_own_outcome`: `gitkit.Git` trims output, so the expected trailing newline could never match.
  The same trim let the "tag `a` deleted" check pass when `a` was the last line.
  One exact comparison of origin's tag listing replaces both checks, which is stricter.
