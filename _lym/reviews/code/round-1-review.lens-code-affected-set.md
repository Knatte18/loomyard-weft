```yaml
lens: code-affected-set
outcome: reported
```

Task: lens `code-affected-set`. This covers what the diff's changes force outside the lines it touches, for `3410eeaf..HEAD`, read-only.

## Affected set, per change

1. **New 10 KB cap on background files** (`maxBackgroundBytes`, `KindOversizeBackground`, `orphans` renamed to `checkBackgrounds`): covered.
   - All callers are in `internal/pattern/check_test.go` (lines 63, 112, 116). No reference to the old name is left.
   - `internal/pattern/doc.go:72-78` describes both the content rule and the cap.
   - `docs/overview.md:2878` ("a format checker for `PATTERN.md`") is general and still true.
   - These texts tell authors to move detail into background files:
     - `internal/patternlint/lint.go:21`
     - `internal/heddleengine/patterntarget.go:60`
     - `loom-plan-checks-spec.md:240,250`
     - `loom-discussion-spec.md:48`
   - They serve any repository, while the cap binds only this one's test, so they need no change.
2. **Headings and links into pattern files**: covered. The one real cross-file heading link, to `PATTERN-test-speed.md#test-economy`, resolves.
3. **`PATTERN-cwd-resolution`**: covered.
   - The file still holds the tiers, the told-geometry exceptions, the Bolt junction rule, the per-segment join rule and the bound packages.
   - That satisfies `docs/overview.md:115,241,2891,3323`, `docs/shared-libs/lymcwd.md:189`, `docs/shared-libs/configengine.md:180`, and the `battenshed`, `battenrecipe`, `preflightshed`, `hubreconcile` and `shedbuild` package docs.
   - The entry's "bar the three the background names" still matches.
4. **`PATTERN-leaf-packages`**: covered for citations.
   - The `leaf_enforcement_test.go` headers for `secretpath`, `stopclass`, `gocmdenv`, `sleepjournal`, `claudeimports`, `consoletitle`, `durfmt`, `dotgit` and `toolfloor` cite an "import cap", and each package is still listed under its class.
   - `internal/gitkit/callerset_enforcement_test.go:56` still finds the `CopyRepo` rule.
   - The `dotgit` reason stands in `internal/dotgit/doc.go:8-10`.
   - Not checked: whether the dropped reasons for `gopanic`, `consoletitle`, `agentconfig`, `lenses`, `reviewbudget` and `pauserecord` stand in their own `doc.go`.
5. **`PATTERN-cli-cobra`, `-shed-driver`, `-github-auth`, `-owner-machine`, `-sole-parsers`, `-lym-files`, `-language-table`, `-reed-panes`, `-child-processes`, `-run-records`**: covered. The statements that docs and Go comments cite are still there.
6. **`PATTERN-gitrepo-client-boundary`**: the checked-call rule and the review duty (`gitexec.go:15`, `gitrepo/doc.go:12`) are covered. The "Repository programs" citation is not (finding 2).
7. **`PATTERN-test-stand-ins`**: the citation in `finalize_queue_bisect_test.go` is not covered (finding 3).
8. **`PATTERN-test-speed`, `-test-isolation`, `-config-layers`, `-refusal-way-forward`**: covered for the citations read in docs, specs and `cmd/testtiming/redundancy.go:208`.
9. **Comment removed in `internal/lymcwd/enforcement_test.go`**: covered. The weftname-import rule is still stated in `PATTERN-fabric-boundary`, and `weftnameImportOwners` still enforces it with `hubforge` included.
10. **`(test)` markers on `PATTERN.md` entries**: not covered (finding 1).
11. **Commit messages**: they match the diff where checked, and the range has no departure trailers. The directive declares no PATTERN changes, so that rubric item raises nothing.

## Findings

**1. LOW, `consistency`: `PATTERN.md`, entries `config-layers`, `leaf-packages`, `owner-machine`, `loom-core`, `child-processes`**
- **Summary:** these entries carry no `(test)` marker, although their rewritten backgrounds name a test that enforces at least one member rule.
- **Rule:** `internal/pattern/doc.go:65-67` says the marker on a cluster entry "means at least one member rule is test-enforced".
- **Evidence:** the backgrounds name these tests:
  - `config-layers`: `TestConfigStrictness_PinnedCallSiteSets` and `TestModules_EveryTemplateKeyClassified`
  - `leaf-packages`: its section "Sets held by a test"
  - `owner-machine`: `TestSoleSource_NoOtherProductionFileReadsTheHostname`
  - `loom-core`: `TestLoomcliTests_StayWithinTheBuilderCallCap`
  - `child-processes`: `TestSpawnObservability_ProductionSpawnsAreLogged`
- **Origin:** the missing markers pre-date the diff. For `config-layers`, `owner-machine`, `loom-core` and `child-processes`, the diff adds a test name the base background lacked, and it edited the `config-layers` and `leaf-packages` entry lines.
- **Also check:** `fabric-core` and `autonomy-module` have the same mismatch, unchanged from the base.

**2. LOW, `consistency`: `internal/gitexec/confine_unix_test.go:20`**
- **Summary:** the comment says the test enforces "the Repository programs rule of `PATTERN-gitrepo-client-boundary`", but a case-insensitive search for "repository programs" finds nothing in that file now.
- **Evidence:** the comment line, and the search of `pattern/PATTERN-gitrepo-client-boundary.md`.
- **Unconfirmed:** I did not check whether the base file had that name, or whether the rule now stands under other words. If the rule is there, fix the comment. If it is gone, a rule was lost and this is BLOCKING.

**3. NIT, `consistency`: `internal/loomcli/finalize_queue_bisect_test.go:35`**
- **Summary:** the comment calls its stand-in "a stated exception to PATTERN-test-stand-ins", but the only exception my search found there is the network module's.
- **Evidence:** the comment line, and `pattern/PATTERN-test-stand-ins.md:42` (search for "exception", "bisect", "recorded session" and "finalize").
- **Unconfirmed:** I did not check the base file, and "stated" may mean stated in the comment itself.

## Tool calls (6)

1. Read the passages of `docs/overview.md`, `lymcwd.md` and `configengine.md` that cite pattern files; my context had only the line numbers.
2. Searched Go comments that cite pattern entries, with context; the earlier list was cut off.
3. Searched contracts, docs and code for text describing background files, the cap or the checker; this had not been searched.
4. Read the new `PATTERN-cwd-resolution.md`, the removed lines of it and of `PATTERN-leaf-packages.md`, `docs/overview.md:2868-2884` and the entry markers; the unchanged sections and markers were not in my context.
5. Filtered call 2's saved output to citations of specific content; it was too large to display.
6. Read the new `PATTERN-leaf-packages.md`, searched 15 backgrounds for the cited statements, and compared the test names in backgrounds of unmarked entries with the base; needed to settle calls 4 and 5.

I created no throwaway repository and changed nothing.
