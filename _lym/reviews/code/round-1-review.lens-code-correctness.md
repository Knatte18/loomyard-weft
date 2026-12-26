```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens, round 1, over `git diff 0d5342253d8f51c1a2ada235d12ed57198135aac..HEAD`. I traced everything by reading; I ran no test, build or gate.

**Cases run (function or branch: case, result)**

`internal/gateslot/language.go`
- `ViewOf`, `OfHubLanguage`, `CountsAnotherLanguage`: unnamed tier, tier with another row's counter, view of a view. Correct.
- `HubLanguages`: in the hub config and in a view. Correct.
- `OtherLanguageFile`: row with no source extensions, fixture and tool dirs, runner extensions. Correct.
- `InputChange`: inert path, empty path list. Correct.
- Covers-language check (`tierchecks.go`): unnamed tier with another row's counter. Not correct, finding 5.

`internal/gatecli/scopekind.go`, `tierlanguage.go`
- `passesOverFiles`, `noneScope`: empty diff, read error. Correct.
- `deriveWholeScope`, `cardSeeds`: Go symbol target read by a `none` tier. Not correct, finding 1.
- `cardSeeds`: all seeds dropped, dotnet and import rows. Empty share, correct for true symbols.
- `withCardInputTiers`: file target correct; symbol target not correct, finding 2.
- `miscountedScope`: card, diff and single-part forms. Correct.
- `joinShares`: zero, one, all-whole and mixed parts. Correct.
- `inputTiers`: read failure. Declaring tiers run whole and it is logged; correct.

`internal/gatecli`, the rest
- `diffBaseGroups`: all or some tiers input-touched. Correct.
- `tier0BaseScope`: tier0 of another language, miscounted, or input-touched. Correct.
- `narrowOwnDiffOnlyTiers`, `narrowTiersByDir`: another language's source at `finalize`. Runs nothing, finding 4.
- `withWatchPathTiers`: unread change, input touched. Correct.
- `withoutCode`, `rowsWithoutCode`: failed listing, no rows, `none` row. Correct.
- `planTierRuns`, guard scan, vet, `guardScanDir`, `goModuleOf`: Go and non-Go tiers. Correct.
- green `carriesPackages`, `nestedOf`; `outsideGoModules`, `UnderManifest` loop end. Correct.
- `goPackagesScope`, card form: a card naming only a file no Go package places. Not as documented, finding 6.

`internal/planparser/seed.go`
- `seedOfOtherLanguage`: file ref, symbol glyph, handle, slashed directory path without `#`. Correct.
- `seedOfOtherLanguage`: extensionless file. Not correct, finding 3.

Derivations and table
- `impactedFor`, `embedAssetTestPackages`, rust prefilter and owners check, dotnet and import derivations. Correct.
- `decodeTier` pattern loop. Correct.
- `checkCounterOwners`: shared counter correct; same counter twice in one row, finding 7.

**Findings**

1. **BLOCKING, design.** `internal/gatecli/scopekind.go`, `cardSeeds` and `deriveWholeScope`.
   - Summary: a `none` tier runs nothing for a Go card that names only a symbol.
   - Case: a hub with a `go` and a `none` tier and `gate.inert_paths` set, and a Go plan whose card targets `internal/x#Run`. The seed gets `Language: "go"`, `cardSeeds` deletes it, the seed list is empty, and every `none` tier gets an empty share. A target of `internal/x/x.go` runs the same tier whole. Before the diff, this path always ran whole for `--card`.
   - Contradicts: "A row that lists no source extension, such as `none`, skips none, since its tests may be of any language."
   - Fix: keep other-language symbol seeds when the row lists no source extension.
   - Evidence: `scopekind.go:107-115`, `:146-154`; `planparser/seed.go:89-92`; `gateslot/language.go:66-71`; `docs/languages.md:25`.

2. **MEDIUM, design.** `internal/gatecli/tierlanguage.go:175`, `withCardInputTiers`.
   - Summary: `input_paths` (rule 2) is not applied to a card target that names a symbol.
   - Case: a Python tier with `input_paths: ["cmd/export/*.go"]`, the docs' own example, and a Go card targeting `cmd/export#Write`. `RefFile` gives no file, so nothing matches, and the seed is then dropped as Go's. The tier runs nothing.
   - Fix: match the symbol's package directory against the patterns, or match the change's files too.
   - Evidence: `tierlanguage.go:177-190`; `planparser/targetdirs.go:299-307`; `scopekind.go:152-154`; `docs/languages.md:39`.

3. **MEDIUM, design.** `internal/planparser/seed.go:79`, `seedOfOtherLanguage`.
   - Summary: an extensionless file is taken for a symbol of the plan's language, so rule 5 (any other file runs the tier whole) is missed.
   - Case: a Go plan's card targets `Makefile`. Normalization turns it into `Makefile#`, `RefFile` rejects it for having no extension, `ParseRef` accepts it, and the seed becomes `Language: "go"`. The other language's tiers drop it and run nothing. `internal/foo/Makefile#` takes the same path.
   - Fix: give a self glyph with no member no `Language`, unless it is known to be a package.
   - Evidence: `seed.go:81-92`; `normalize.go:114-120`, `:141-145`; `glyphref.go:22-35`; `targetdirs.go:304`. I read only quarry's `Parse` dispatcher, not `parseGo`; that `LICENSE#` resolves is the comment's claim at `normalize.go:115`.

4. **MEDIUM, decision.** `internal/gatecli/scope.go:727` and `:806`, `narrowOwnDiffOnlyTiers` and `narrowTiersByDir`.
   - Summary: at `finalize`, a `diff_only` tier, or any tier on a low-risk change, now skips another language's source and can run nothing.
   - Before the diff, other-language tiers ran whole here. The decision record says "Landing still runs every tier whole", while the docs add "bar a tier it narrows". The operator should confirm that exception covers rule 4.
   - Evidence: `scope.go:702-806`; `_lym/discussion/decision-record.md:14`; `docs/languages.md:43`.

5. **LOW, design.** `internal/gateslot/tierchecks.go:28`, covers check.
   - Summary: the check compares `scoperOf` only, so it misses a tier whose counter belongs to another row.
   - Case: in a Go hub, an unnamed tier1 with the pytest counter and `covers: [0]` passes this check, since both read as `go`. `dropCovered` then drops tier0, and no Go test runs. It needs a misdeclared hub.
   - Fix: also refuse when `CountsAnotherLanguage` differs between the two tiers.
   - Evidence: `tierchecks.go:23-29`; `language.go:37-42`, `:95`; `gatecli/tiers.go:552-567`.

6. **LOW, consistency.** `internal/gatecli/scope.go:269-273`, `computeScope` comment.
   - Summary: the comment says any other file runs the tiers whole in every form, but the Go `--card` form does not.
   - Case: a card naming only `schema.sql` gives empty `CardPackages`, so the Go tiers run nothing. The behaviour predates the diff; the claim is new.
   - Evidence: `scope.go:269-273`, `:362`; `scopekind.go:119-125`; `targetdirs.go:147`.

7. **NIT, design.** `internal/langtable/counters.go:126`, `checkCounterOwners`.
   - Summary: a row listing one counter twice is reported as `rows "x" and "x" both list the counter`, which misnames the fault.
   - Evidence: `counters.go:128-133`.

**Tool calls (6 of 6)**
1. quarry's `glyph.Parse` and `UnitPath`: a dependency one hop out, needed for finding 3.
2. `HandleBody`, `hasFileExtension` and canonicalization in `internal/planparser`, plus the plan spec's lines on extensionless paths: callees not in context, needed for finding 3.
3. `tierFingerprint`, `Config.Tier`, `Inert`, `matchesPattern`: callee bodies not in context; no finding came from them.
4. `seed.go`, `RefFile`, `ParseRef`, `PathEntryPath`: the summarized context had lost the text and line numbers.
5. The covers check and `dropCovered`: the validation had not been read, needed for finding 5.
6. `scopekind.go`, `withCardInputTiers`, `OtherLanguageFile`, `checkCounterOwners`, and the docs and decision-record lines: exact lines and quotes lost in the summary.

I created no throwaway repository and changed no file.
