Both listed failures are fixed and committed in one `fix:` commit; both were defects in test helpers, and no assertion changed.

- `TestMergePrimitives/Files_answers_as_git_does_for_plain_and_glob_pathspecs`: `writeFile` in `internal/gitrepo/gitrepo_test.go` now creates parent directories.
- `TestTakeOverRun_LandsTheEntryOnATipPushedWhileItsPushWasRejected`: `refAt` in `internal/fabricengine/broadrig_test.go` looked up `refs/heads/<branch>~1` as a ref name and answered empty; revision expressions now go to the commit resolver.

The two tests pass when run by name. `lym loom lint-comments` is clean.

**Left, so `lym gate test --gate darn-write` still fails** (not in the report, and not caused by this fix):

- `internal/lymcwd` `TestEnforcement_FabricVocabulary/tree-scan`: "bare weft/warp token outside the owner set" in `internal/gitrepo/parity_test.go`.
  Commit `86b8cb90f` introduced it: the branch name `pair-weft` at lines 376 and 419.
  The likely fix is another branch name with the same `pair` prefix, which keeps what the assertion tests.
