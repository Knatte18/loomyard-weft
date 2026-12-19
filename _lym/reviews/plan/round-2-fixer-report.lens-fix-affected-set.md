```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the F15 and F16 changes.

Unchecked findings: none (F15 and F16 both rerun).

1. **MEDIUM.** Card 23 step 3, the new sentence "so the builder call lines of `TestPush` and `TestOwnBranchPlumbing` stay byte for byte".
   - `TestOwnBranchPlumbing` also calls `newRepo(t)` at `internal/gitrepo/ownbranch_integration_test.go:31`, not only the three bound builders at lines 287, 288 and 292.
   - Step 3 still lists `newRepo` among the builders to replace with the rig's. Card 18's `NewRigRepo` returns only a `string`, while `newRepo` returns `(dir, repo)`, so that line cannot stay byte for byte. The implementer gets two contradicting instructions.
   - The line lies far from `7fb00112a`'s hunks, which start at 281, so it can safely change. The sentence should cover only the calls of the three bound builders.
   - `TestPush` (`push_test.go:128-365`) calls only the three bound builders. The `newRepo` call at line 480 is in another test.

2. **LOW.** Overview, staged-facts decision, the "In `landingcore` that covers …" list.
   - The list omits names that the moved rules of cards 2 and 4 use:
     - `LandHaltPrefix` (`finalize_land.go:15`, used by `LandHalt`)
     - `fabricRemoveCommand` (`stuck.go:189`, used by `reentryAfter` and so `ReconcileStop`)
     - `fixerHaltSpent` and `fixerHaltReviewCapped` (`fixerattempts.go:55-56`, used by `NextFixStep` and `FixReviewAcceptance`)
   - The general sentence before the list already covers them, so an implementer is not misled unless they read the list as complete.

Tool calls:
- Grep of foreign-package names in `landingshed`: my context had only a partial set of the names the moved texts use.
- Grep of string constants declared in `landingshed`: my context did not list them.
- Grep of builder calls in `push_test.go` and `ownbranch_integration_test.go`: my context showed only calls to the three builders, plus the function list.
- Grep of users of the unlisted names: my context did not show where they are used.

I created no throwaway repository.
