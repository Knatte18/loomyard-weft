```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. I traced what the diff's production, test and file changes force outside the lines they touch.

**Set found, per change**

| Change | What depends on it | Covered? |
|---|---|---|
| Moved rules: Bouncer, producer outcomes, `loomshed`, `shedengine`, `shedverbs`, `sheddriver` | Callers of each new or re-signed function (`rerouteStuck`, `unmarkedExitCause`, `redFirstGate.verify`), comments naming the old rule lists, guards that watch files by name | Covered. Signatures have no other callers. No comment in the six packages points at a removed rule list. |
| `holdsForCommitOrRecord` deleted, `isConditionReason` moved | Every reference in the tree | Covered |
| `status.go` comment about pinning tests removed | Other mentions of that pinning | Covered |
| Removed test functions, helpers and test files | Names in Go code, comments, `doc.go`, `pattern/` and `docs/` (`docs/benchmarks` and `docs/research` excluded) | Covered: no stale name among names of 8 or more characters. The hits are unrelated same-named symbols in other packages. |
| Tests PATTERN backgrounds name | `PATTERN-run-fsm` (the two takeover tests), `PATTERN-shed-driver` (`step_test.go`, `steprecord_test.go`, seam tests) | Covered |
| File headers of test files that lost or gained tests | Headers against the remaining test lists | One gap (finding 1) |
| `bouncer.go` shrunk; `drive.go` and `loop.go` | `fileLengthRatchet` and the 1000-line cap | Covered: 2208 matches, 1035 is unchanged, `loop.go` is 992 |
| Figures file | Its own figures against each other | One mismatch (finding 2) |
| Declared PATTERN changes, `Pattern-Departure:` trailers, stencils, landing summary | None declared, none present, no stencil changed, no `summary.md` | Nothing to check |

**Findings**

1. **NIT, consistency.** `internal/shedverbs/step_test.go:1`. The file header still describes only the step body's envelope key set, kinds and `AfterStep`. The file now also holds `TestVerbsFlow`, the package's flow over run, step, status, pause and goto, and the `TestStepRefusal` and `TestDecideChildStop` rule tables. A reader cannot find the verb flow from the header. Evidence: the header and test list from the final shell call.
2. **NIT, consistency.** `_lym/landing/test-cut-figures.md:139`. The `shedrecipe` section says "After the cut: 8098 test lines", while the After table says 8107 for `032493c3d`. A later comment-wrap commit made the section's figure obsolete. Evidence: figures file lines 27 and 139.

Outside my lens, one sentence: the new table-test files `implementerrules_test.go`, `reworkrules_test.go`, `redfirstrules_test.go`, `shedengine/steprules_test.go` and `shedengine/resumerules_test.go` carry no file header in the diff.

No throwaway repository was created.

**Tool calls (5)**
1. Shell grep for removed declaration names: the manifest had no tree-wide reference search (that run failed on a pathspec and listed only the removed test files).
2. The same search, corrected: needed the hits themselves.
3. Shell grep for comments naming test files or moved functions: comments in unchanged lines were not in context.
4. Read of the saved output of call 3: it was too large to show inline.
5. Shell dump of test-file headers, remaining test names and `wc -l`: the diff pieces for those test files had not been read.
