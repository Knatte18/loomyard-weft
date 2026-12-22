```yaml
lens: code-affected-set
outcome: reported
```

Task: the affected-set lens. I looked for anything the revert leaves wrong outside the lines it touches.

**List: per change, the set found**

HEAD equals `50a312b15`, the first parent of `77ef2fb2f`, in every file but the three reflowed ones, and no later commit lies in the range. So nothing outside the diff can depend on `77ef2fb2f` unless it already stood in that parent.

| Change | Set found | Covered |
|---|---|---|
| `internal/landingcore` deleted | Importers, seam and leaf guards, `pattern/PATTERN-leaf-packages.md`, `docs/overview.md`. The only name left is `docs/benchmarks/test-package-cost-ranking.md:37`, which predates `77ef2fb2f` and which the record keeps. | yes |
| Rules moved back from `internal/fabriccore` into `fabricengine` and `fabriccli` | Callers in both packages, `fabriccore` tests, `pattern/PATTERN-single-repo-hub.md`, package docs. The packages build and vet clean. | yes |
| Pure functions in `pairteardown` and `gitrepo` removed | In-package callers and tests. Both packages build and vet clean. | yes |
| `docs/benchmarks/test-cut-landing-fabric.md` deleted | Links to it: none left. | yes |
| Research docs under `docs/research` | `README.md` index entry, `no-fake-other-modules.md` and its two sub-reports, all back at the parent's text. | yes |
| Builder caps and file length cap | `finalize.go` has 1546 lines, equal to its restored cap. No doc names the removed caps. | yes |
| Shortened `//gitexec:raw` line, `internal/gitrepo/pull.go:43` | `pattern/PATTERN-gitrepo-client-boundary.md:43` asks for a marker at the site, and it is there. `Pull`'s doc comment still says `pull_test.go` enforces the rule, and `internal/gitrepo/pull_test.go:80` does. "Same justification as the plain fetch above" at `pull.go:100` points at `Fetch`'s own marker, which is unchanged. | yes |
| Two reflowed doc comments | `endOwnedBeforeSession`'s body and `TestSettleClaim_DraftEntryOfFinalizeLessRun`'s rows still match their comments. | yes |
| Stencils, declared PATTERN changes, `Pattern-Departure:` trailers | None in the diff, and none declared. | n/a |
| Commit messages | `d9548d69e`: its figures hold, 6,164 net production and 3,644 net test lines. `0dcef2050`: see the finding. | one finding |

**Finding**

1. NIT, `consistency`, commit `0dcef2050`, `Loosened-Check:` trailer.
   - Summary: the trailer says `77ef2fb2f` "raised test lines from 59900 to 63546", but those totals were not measured on that commit as it landed.
   - Evidence: over the same seven packages, its first parent holds 60172 test lines and `77ef2fb2f` holds 63816. The trailer's totals are copied from `77ef2fb2f`'s own message, which measured on its branch before the landing. The rise is nearly the same, 3,646 against 3,644, so the stated cause stands.

**Tool calls**
- `internal/gitrepo/pull.go`, `pull_test.go` and the `//gitexec:raw` rule text: the earlier output of `pull.go` was cut off, and the test and rule had not been read.
- A search of HEAD for top-level names the revert removed: my context held only a search for selected names. The output was cut at 60 lines and its name list was imperfectly sorted. The hits shown were ordinary names other packages also declare, so the conclusion rests on the tree comparison and the build. I made and removed three scratch lists under `.scratch/`.

I created no throwaway repository.
