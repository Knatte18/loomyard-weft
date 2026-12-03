# Gate fix reply

`lym gate test --gate darn-write` passes after the two commits below.
Nothing is left unfixed.

## Comment lines (`a105b3f63`)

Every line the report lists is rewrapped, one sentence per line, with the over-long lines split or shortened.
Only comments changed.

## `TestGateTest_UnsetDirFollowsTheAnchor` (`82d71e8c5`)

This failure showed once the comment check passed and the tests ran.
The plain-worktree call passed `-C <plain>` but expected each tier in its own dir under the plain root.
With explicit targets, `-C` sets the directory of every tier's run, so the product code behaves as documented and the test's call was wrong.

- The call that expects the tier dirs now runs from the plain worktree without `-C`, and its expected directories are unchanged.
- A second call keeps `-C <plain>` covered: it expects the build in its dir and every tier in the `-C` directory.

No assertion was loosened.
