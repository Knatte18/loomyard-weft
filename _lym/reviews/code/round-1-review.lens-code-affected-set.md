```yaml
lens: code-affected-set
outcome: reported
```

Task: I reviewed what the diff's changes force outside the lines it touches (lens `code-affected-set`).

**Affected set per change**

| Change | Set found | Covered? |
|---|---|---|
| Deleted and renamed tests | `cmd`, `pattern`, `PATTERN.md`, `docs`, code comments | Yes. Only benchmark and research records still name them. `PATTERN-single-repo-hub.md:22` names `TestUpstreamSHA` and `TestRemoteFetchRefspecs`, and both stand. |
| Deleted test files | The same places | Yes. The two `pull.go` comments were the last live mentions. `PATTERN-gitrepo-client-boundary.md:48,79` name files that still stand. |
| `TestHoldRemoteRefs_…` moved to another file | `cmd/lym/testonlycode_linux_test.go:81-82` | Yes. The entries refer to the `HoldRemoteRefs` test, not its file. |
| `pull.go` comments | Both `//gitexec:raw` markers, `doc.go:170` | Yes. The markers are kept and the "no raw `fatal:`" statement still holds. |
| Dropped fixtures (`newPushedMainClone`, `commitOnUncheckedBranch`, `mergeHeadPresent`) and the remaining ones | All of the package's test files | Yes. No unexported top-level helper or method there is left without a use. |
| `export_test.go` constants | The package's external tests | Yes. All five are still used. |
| Methods whose tests were folded | Production callers of 17 of them | Yes. Each keeps at least one caller outside `gitrepo`. |
| `gitkit` helpers the deleted tests called | Every caller in the repository | **No**, see finding 1. |
| Removed checks | The `Loosened-Check:` trailers and the change description | **No**, see finding 2. |
| Declared PATTERN changes, `Pattern-Departure:` trailers, stencils | None declared, none used, none touched | Nothing to check. |

**Findings**

1. **LOW, `consistency`**, `internal/gitkit/query.go:179`
   - **Summary:** The diff deletes the last outside caller of `gitkit.CommitFileOnBranch` and leaves the helper behind. Only the kit's own test still calls it.
   - **Evidence:** At the base, `internal/gitrepo/pushbranch_integration_test.go:49` called it. At `HEAD` the only call is `internal/gitkit/gitkit_test.go:267`. The code-quality rule says to delete the code your change leaves unused.
   - **Against it:** D11 keeps a part inside its own package apart from named edits, and the dead-code guard treats `gitkit` as a root, so it will not report this. `ExcludeLines` was already in the same state at the base.

2. **LOW, `consistency`**, `_lym/landing/summary.md`, the line "The commit messages list every removed check with its reason."
   - **Summary:** The claim is false, because some removed checks have no `Loosened-Check:` trailer.
   - **Evidence:**
     - `TestRemoteRefsLock_ConcurrentFetchesAndPushes…` ran concurrent first pushes with `PushRebaseFree` from four linked worktrees, which also write upstream config. `fetchAndPushAtOnce` (`remoterefslock_integration_test.go`) now runs `PushBranch` from handles on one clone, which writes no upstream.
     - `TestCommitPathAllowEmpty` compared the unchanged-path commit's tree with its parent's, and checked the commit message. `writeCommits` (`localwrites_integration_test.go`) checks neither.
     - `TestCherryPick` checked the picked commit's subject. `writeCherryPicks` does not.
   - **Fix:** Add the missing checks to the description, or narrow the claim.

**Tool calls**
1. Use counts of test helpers, `export_test.go` constants and `gitkit` exports. My context had no caller counts.
2. Search of rule documents, guards and package comments for test mentions. The earlier search covered only a fixed list of names.
3. Production callers of the folded methods, and research index mentions. Neither was in my context.
4. Callers of three `gitkit` helpers at the base and at `HEAD`. This showed which one the diff orphaned.
5. `PATTERN-test-only-code` and its guard's `gitkit` entry. The earlier output was cut off before that text.

I created no throwaway repository.
