```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the review-fix change set (docs only, so no functions, callers or tests to run).

**MEDIUM**: `docs/research/bench-tier-times-neve-septim.md`, the new `lymnet` bullet under "The comparison is weak" and the sentence added to Findings item 2.
- **Summary:** both overstate what the 2026-12-08 call left untested.
- **Text:** the bullet says the earlier call held the four `farm*` packages "but not the rest of `lymnet`". Finding 2 calls the added work "`lymnet` packages the earlier call did not test".
- **Evidence:**
  - Commit `56809e88b` (2026-12-17) renames much of `internal/farmlisten` into `lymnet/farmcaller` (`provision.go`, `node.go`, `npmlock.go`, `uvlock.go`, `rust.go` and their tests).
  - It also renames `internal/farmwire/dependency*.go` into `lymnet/farmlang/layout*.go`.
  - Those files existed at the last commit before the 12-08 call, and that call tested `./internal/farmlisten` and `./internal/farmwire`.
  - So at least part of `farmcaller` and `farmlang` was tested then, under the old package names.
- **Narrower wording:** say the earlier call held some of this code in main-module packages such as `farmlisten` and `farmwire`, and that how much of `lymnet`'s tests are new was not measured.

The other figures I checked agree with the records shown: 44527, 559.3, 1275.9, 1518.9, 139.6, 826.9, 159.5, 1144.2, the 54 and 55 gaps, and the load range. I found no other findings. I created no throwaway repositories.

Tool calls (4 of 6):
- `git log` of renames into `lymnet`: my context had no move history.
- `jq` and `grep` on the 12-08 run record's command: to see the related package names in full.
- `git log` and `git ls-files` for `lymnet`'s other packages: to find where they came from and when.
- `git ls-tree` at the pre-12-08 commit and `git show` of the two move commits: to see whether the moved files existed then.
