```yaml
lens: code-affected-set
outcome: reported
```

I reviewed the code-affected-set lens: what the diff's changes force outside the lines it touches. It produced no findings.

**Change 1: `newPrimeOnlyHub` removed** (`ensure_integration_test.go`, old lines 234–238).
- Set: every caller in the package, plus any reference anywhere in the repository's Go, md or yaml files.
- Covered. All eight call sites in the diff now call `newStaleHub`, and the repo-wide search finds no remaining reference.
- The no-pair template came from `hubforge.CopyHub` with `Shape{Anchor: "."}`. Nothing else in the package used that shape: `accountletters_integration_test.go:77` and `ensure_crossmodule_integration_test.go:56` already used `newStaleHub`.

**Change 2: moved tests now copy the `pair-a` template** (lines 940, 1043, 1172, 1216, 1336, 1353, 1377).
- Set: helpers these tests share (`commitBoardBeamSettings`, `arrangeUnpushedHubWide`, `geometryOf`, `assertStamped`), the file-level header (lines 1–10), each moved test's doc comment, and the comment at lines 1335 and 1352 ("The copy is taken before the Bolt replayer is installed…").
- Covered. The helpers are shape-agnostic. The header and the doc comments describe no prime-only or no-pair hub. The comment at lines 1335 and 1352 holds for a `CopyRegistered` copy as it did for `CopyHub`.

**Change 3: new `staleHub` doc comment** (lines 222–223).
- Set: the registration's key, which is used only at line 225, and the hubforge docs on building templates (`doc.go:14`).
- Covered, as far as affected members go. Whether the comment's wording is accurate belongs to the handler's holistic review, not this lens.

**Docs and rules**
- `docs/benchmarks/test-package-cost-ranking.md:61` and `:131` still quote the 880 count and "about 14 hub copies over 15 integration tests". That file is a measurement report, which the prose rule exempts from staying current. It is not a finding.
- PATTERN rules touched (test-speed, test-isolation, test-only-code): the tests stay tier1, use hubforge, and leave no test-only function behind, since the removed helper had no other caller. There are no declared PATTERN changes for this round.
- Commit messages: commit `255ad03ae` has no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed.

I created no throwaway repositories.

Tool calls:
1. A grep of the whole repository for `newPrimeOnlyHub`, `PrimeOnlyHub` and `hubreconcile-stale`, plus the hubreconcile lines in the benchmark docs. My context had only searched the package, not the repository or its docs.
