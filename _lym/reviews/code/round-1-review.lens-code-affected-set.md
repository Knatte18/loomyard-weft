```yaml
lens: code-affected-set
outcome: reported
```

Task: review the diff through the code-affected-set lens, meaning everything the changes force outside the lines they touch.

I ran no test or build. The output of my sixth call was cut to its first 2 KB, and reading the rest would have been a seventh call. Findings marked (inherited) therefore rest on the reading I inherited, not on a fresh check.

## Affected sets, per change

1. **`GoExtras()` now means "any hub language's row takes Go's extras", with `ExtrasView` and `TakesGoExtras`.**
   - Set: `gatecli/only.go`, `testcounts.go`, `scope.go`, `tiers.go`; `hubgeom.go`; `beamcli/dobbyprime.go`; the comment-lint readers in `loomcli`; `gatecore/marked.go`; `docs/overview.md`; `PATTERN-language-table.md`.
   - Code is covered. Rule text, docs and refusals are not: findings 2, 3, 4 and 5.
2. **Scope is derived per tier language, no longer through the hub's row alone.**
   - Set: the scope-kind files, `tierFailedRun`, `failuretrace/trace.go`, `weaverengine/verify.go`, the hub docs.
   - The gatecli readers and hub docs are covered. The two module-path readers are not: finding 6.
3. **`inertLine` text.** Set: `gatecore/scope.go:71` and the asserters in `gatecore/scope_test.go`. Covered. No old wording turned up in the Go, Markdown or YAML files I searched.
4. **`gate.tiers.<tier>.input_paths`.**
   - Set: `template.yaml`, `tiers.go`, `keynames.go`, `docs/languages.md`, `docs/overview.md`, package docs. Covered.
   - `tierFingerprint` in `green.go` does not hash it. That is no finding: a carry over history rests on inert paths, which are judged before `input_paths`.
5. **`counters` row key and `CounterOwner`.** Set: `docs/languages.md`, `PATTERN-language-table.md`, the langtable doc. Covered.
6. **`PathRules` signatures and the `inert` parameters.** Set: `scope.go`, `changereach.go`, `rustscope.go`, `dotnetscope.go`, tests. Covered.
7. **`CardSeeds` seeds a plan of another language.** Set: the caller at `scopekind.go:147`, `seed.go`, its doc, `docs/languages.md`. The caller is covered; one comment is not (finding 5).
8. **`Config.AllInert` removed.** Covered. The remaining `AllInert` hits are a gatecore facts field and a test name.
9. **`literalExemptions` widened.** Not covered: finding 1.

## Findings

1. **MEDIUM, consistency: `internal/langtable/literalscan_enforcement_test.go:49`.** The diff adds an exemption for `internal/rustimpact/` to an existing enforcement test, with no `Loosened-Check:` trailer.
   - Evidence: commit 04489d02f, which I inherited as the one adding the entry, has no body. The three trailers in 349d84157 name `TestConfig_Inert`, `TestScopeDerivations_LeaveEveryOtherLanguagesTierWhole` and `TestCardSeeds` only.
   - The entry matches its sibling scope-kind exemptions, so the fix is a trailer in a new commit, naming the test and the `Cargo.toml` constant in `internal/rustimpact/derive.go` as the cause.

2. **MEDIUM, consistency: `pattern/PATTERN-language-table.md`** (inherited; line number not confirmed). The rule still says "A choice about one tier reads that tier's row, through `Config.LanguageOf`, and any other choice the hub's own."
   - The guard step, `//lym:only`, the comment lint and the module tier are call-wide choices that now read `ExtrasView`/`GoExtras`, which is neither.
   - Evidence: `internal/gateslot/language.go`. Fix: name this third case in the rule.

3. **LOW, consistency: `docs/overview.md:2193`.** It says `lint-comments` reads the source files "of a hub whose language row takes Go's gate extras, and none on any other hub". A Go tier under another `gate.scoper` now turns it on too. Evidence: `CommentLintExtensions` in `internal/gateslot/language.go`.

4. **LOW, consistency: `internal/gatecli/tiers.go:317,319` and `internal/gatecore/marked.go:101`.** The refusals say `--guards` and scope `marked` need "the go scoper", and the config refusal advises setting `gate.scoper` to go. A tier with `scoper: go` now suffices, so the advice asks for more than is needed. `tiers_test.go:857` and `marked_test.go:95` pin the wording and must change with it.

5. **LOW, consistency: comments and help that still state the hub-row rule.** One finding, with these places:
   - `internal/gatecli/only.go:28`
   - `internal/gatecli/testcounts.go:31`
   - `internal/gatecli/scope.go:77`
   - `internal/gatecli/tiers.go:141,147`
   - `internal/gatecli/cardtiers.go:28`
   - `internal/gatecli/cli.go:150,292`
   - `internal/hubgeom/hubgeom.go:260`
   - `internal/beamcli/dobbyprime.go:62`
   - `internal/gatecli/gomodule.go`, `errNoGoModule` (inherited)
   - `internal/planparser/plankind.go`, `planKinds` (inherited)

6. **LOW, scope: `internal/failuretrace/trace.go:345` and `internal/weaverengine/verify.go:400`** (inherited). Both pass the hub's own row to `impactset.HubModulePath`. With a Go tier under a non-Go `gate.scoper` they get an empty module path, so failed Go tests are not placed on their packages or cards. The Goal limits the extras to `internal/gatecli`, so the handler may rule this a follow-up.

7. **LOW, design: `internal/gateslot/language.go:78`, `HubLanguages`** (inherited). It lists `gate.scoper` even when no tier is of that language. A hub with `gate.scoper: go` and only non-Go tiers therefore still has `GoExtras()` true and accepts `--guards`. `docs/dotnet-hub.md:35` says `--guards` "is refused in a hub with no Go tier".

## Leads I could not settle

- **Dropped assertion:** `checkOtherLanguagesBeside` in `internal/gatecli/scopekind_test.go` lost its check that tiers of other rows run whole when no base is readable. No trailer names it. I did not confirm whether another test still holds that behaviour.
- **Tmux-tier rule:** `internal/gateslot/startedlines.go:18`, `loom-fragment-run-limits.md:35`, `loom-run-calls-spec.md:42` and `loomcli/decisioncmd.go:65` tie it to "a hub under the `go` scoper". I did not see the full condition at `internal/gatecli/run.go:423`, so I cannot say whether they are stale.

## Tool calls (6 of 6)

1. Grep for the old inert line, "go scoper" and hub-row wording across Go, Markdown and YAML: the manifest held no repository-wide search.
2. Grep for `watch_paths` and `inert_paths` outside the gate packages: to find key lists that lack `input_paths`.
3. Read spans of `green.go` and `docs/overview.md`, plus a grep for guard and tmux-tier readers: to check the fingerprint and the overview text.
4. Read spans of the template, run-limit stencil, run-calls spec, `decisioncmd.go`, `startedlines.go` and `docs/languages.md`, plus a grep for `CardSeeds`/`DeriveCards` callers: these lie one hop beyond the manifest.
5. Grep for extras and scoper wording in contracts, docs and pattern files: to find stale descriptions.
6. Commit bodies, the enforcement-test diff and spans of the cited files: to confirm trailers and lines. Only the commit bodies and the start of that diff were visible.

I created no throwaway repository and changed no file.
