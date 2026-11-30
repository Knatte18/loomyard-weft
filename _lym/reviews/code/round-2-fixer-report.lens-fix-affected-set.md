```yaml
lens: fix-affected-set
outcome: reported
```

Task: affected-set check of the F1 fix (commit de9176cde), covering the constructors and callers of the changed deps and every site that describes the over-cap behaviour or the record's keys.

**Unchecked findings:** none. F1 is the review's only finding.

**Covered:**
- `loomcli`, `envkit` and the `loomshed` test fixture fill `StuckCount`, and battencli's `intentionallyNil` lists it.
- The other `DependencyAwaitDeps` literals (`shape_test.go`, `entries_dependencyawait_test.go` and `shedrecipe/fixture_test.go`) set no re-align seams that this fix would require.
- Both callers of `dependencyAwaitDeps` pass a run id.
- No contract spec or doc outside the changed files names `realign_over_cap`.
- The over-cap sentence in `contracts/stencils/landing/landing-template-ahead-align.md:55` still holds.

**Findings:**
1. **LOW**: the `overCapShown` comment in `internal/loomshed/dependencyawait_test.go`, "returned the over-cap Stuck after an earlier pass lost it". Two of the three rows using it lose no Stuck: "after the aligned tip failed once" and "after the commit before its Stuck failed once" have a first pass that ends in an error before returning one. Only the `lostFirst` row loses a Stuck. The evidence is those rows' `failsFirst: true`, which requires `err != nil` from the first call.
2. **LOW**: the comment at `internal/loomcli/wiring.go:1090-1091`, on the line the fix changed: "it opens the board and the records checkout on a call, never at wire time". The deps now also read the run's status on a call. `dependencyAwaitDeps`'s own comment was updated to say "the board, the status, the code checkout and the records checkout", and this twin was not.

Tool calls:
- `git grep` with an `:!_lym` exclusion: it failed on the pathspec syntax and read nothing.
- `git grep` over `internal`, `docs`, `contracts`, `cmd` and `*.md` for the record keys, deps literals, callers and over-cap wording: my context held only the parent's earlier, partial pre-fix searches.
