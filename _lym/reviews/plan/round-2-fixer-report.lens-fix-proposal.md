```yaml
lens: fix-proposal
outcome: reported
```

**Task:** challenge the proposals for F15 and F16 that the fix carried out.

- **LOW**, `00-overview.md`, decision "the push tracking writes of `7fb00112a`": the new text says "those whose call lines the commit meets keep their old names as bindings", but card 23 step 3 binds all three of `newBareRemote`, `newRepoWithRemote` and `cloneFromBare`.
  - **Evidence:** the `7fb00112a` diff of `ownbranch_integration_test.go` rewrites only the `cloneFromBare` call. The `newBareRemote` and `newRepoWithRemote` call lines above it are unchanged context, so a reader of the overview could bind `cloneFromBare` alone.
  - **Possible wording:** "the builders `TestPush` and `TestOwnBranchPlumbing` call keep their old names as bindings".

I could not build a breaking case for anything else:

- **F16 bindings:** `push_test.go` is in `gitrepo_test`, so it can see the exported names from `broadrig_test.go`, and `gitkit` does not import `gitrepo`. `*testing.T` call sites compile against the `testing.TB` signatures. The commit's `cloneRepo` keeps the type `*gitrepo.Repo`. Its `push_test.go` hunks do not touch the builder definitions that are removed. The one builder call that changes in the failed-record test is several lines clear of the commit's hunk.
- **F15 facts rule:** the general sentence is limited to homes that cannot import the declaring package, so cards 10 to 13, 15 and 17 are not forced to pass facts for names they can reach. It agrees with card 2's `Stop` bullet, with the rows' literal expected values, and with the reason prefixes and `beamsetting` values used in cards 3 to 6.

Tool calls made: none.
