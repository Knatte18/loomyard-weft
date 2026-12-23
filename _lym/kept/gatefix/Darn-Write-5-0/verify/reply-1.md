Fixed: `cmd/lym.TestCLIForm_EveryCommand`, where the `lym machine start` help page was over its 2000-byte cap.
I moved the sentence on launcher names out of the `Long` text in `internal/machinecli/cli.go`; its shortname rule now stands in `internal/machinecli/doc.go`.

Commits: two `fix:` commits (the move, then a rewrap of the moved sentence that the comment lint asked for).

Checks on the final tree:

- `lym gate test --gate darn-guards` passes.
- `lym loom lint-comments --base dd1c69214041a9ba88eccc6588bbecfcf1faf69a` passes.
- `lym gate test --gate darn-write` passed before the rewrap commit, which changes only a package doc comment; it was not run again after it.

Nothing was left unfixed.
