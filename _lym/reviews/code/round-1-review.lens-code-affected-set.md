```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens on the diff `e779db993..HEAD` (`0586f84a4`).

## List: per change, the set found

1. **`make_change` list: `makeChangeList` signature, and the new `measurements` and `names_empty_invocations` values.**
   - The only caller is `DarnTable` (covered). Both head fragments' leading comments are updated.
   - `markers_test.go:78-79` pins their top-level markers as nil. `{{if}}` conditions are no top-level markers, since `.measure_call` already sits there with nil expected (covered).
   - `TestDarnSpec` rows cover both conditions.
   - `darn-fragment-docs-and-commits.md:2` is not covered (F3).
2. **`darn-fragment-measurements` now conditional.**
   - Updated: its own comment, the `stencils.go` doc, the template comment, `spec.go` and `doc.go`.
   - `jobtexts_test.go:91` names it as the owning text and is unaffected.
   - The ungated item 2 pointer to "item 3's rule" is dropped together with it (covered).
3. **Test economy and loosened check moved from `{{template}}` to `test_rules`.**
   - `Optional`, `Values`, `ConditionalPassageStencils` and the template comment are updated.
   - The bug passage points at "`## Test economy` below" (`darn-fragment-bug-entry.md`). It stays valid: a `bug` type label defeats `onlyWritesReport`, and a dossier run renders no bug passage.
   - All other briefs still include both fragments by name (unaffected). `loom-fragment-loosened-check.md`'s comment is updated.
   - The Go doc of the loosened-check fragment is not covered (F2), nor is the test-economy fragment's comment (F3).
4. **`namesEmptyInvocation` moved from `gatecli` to `langtable.Counter`, with new `gateslot` readers.**
   - `noTestNotice` was its only reader (covered). The `tierrun_test.go` notice texts are unchanged. The `Counter` type doc is updated.
   - `docs/languages.md:59-60,248` stays true.
   - `internal/langtable/doc.go` and `pattern/PATTERN-language-table.md` are not covered (F1).
5. **`DarnInputs` fields `NamesEmptyInvocations`, `EntryLabels` and `Vocabulary`.**
   - The builders are `wireDarn` and `shuttleparity.buildDarn`. The second sets the .NET flag and leaves the labels empty, so it compares the prompt with every passage whose case is unknown (covered).
6. **`wireDarn` now loads `gate.yaml` for ungated writers and also reads the board config.**
   - `PreflightStencils` builds the same table. `hubLocation` already seeds the `board.yaml` that `entryLabels` needed (covered).
   - `preflightTableError`'s config clause fits both new errors.
7. **Research study acted on in part.** The preamble and the index entry are both updated, and the status stays `open` in both (covered, `PATTERN-research-preamble`).
8. **Declared PATTERN changes:** none declared. **Commit trailers:** none, and the diff removes no assertion.

## Findings

**F1: LOW, consistency, `internal/langtable/counters.go:65`**
- The new `NamesEmptyInvocation` fact makes two descriptions of a counter declaration incomplete.
- `internal/langtable/doc.go` says "Beside each it declares the results format the kind's tier sets and the facts for tier validation and farm placement."
- `pattern/PATTERN-language-table.md`, under "Kinds and registries", says that "Its declaration states the results format its tier sets, whether it may keep a test cache, and the facts farm placement reads".
- The new fact is none of these: the gate's notice and the writer's prompt read it. The diff updated only the `Counter` type's doc. The writer's own Step 4 rule asks for the package doc and the PATTERN text to change in the same commit.
- Fix: add the fact to both sentences.

**F2: LOW, consistency, `contracts/stencils/stencils.go:274`**
- `LoomFragmentLoosenedCheck`'s doc still says the rule is "for every brief of a session that commits code".
- The diff made that false for a darn study run, which commits a report without the rule. It corrected the same claim in the fragment's own comment (`loom-fragment-loosened-check.md:2-4`) but not here.
- Fix: carry the same exception, or drop "every".

**F3: NIT, consistency, `contracts/stencils/darn/darn-fragment-docs-and-commits.md:2` and `contracts/stencils/loom/loom-fragment-test-economy.md:5`**
- The first comment says `makeChangeList` joins it "after the writer's test items and darn-fragment-measurements", with no "where it applies". The diff added that qualifier in both head fragments.
- The second says the fragment ships "for a brief to include by name, with no pipeline, and for a review rubric to point at". `darnengine` now also reads it from Go (`internal/darnengine/spec.go:59`), a route the diff noted in the loosened-check fragment only.
- Fix: one clause in each comment.

## Tool calls (5 of 6)

1. `markers_test.go` and a search for users of the template and the test-economy fragment: the marker pins and other includers were not in context.
2. Counter-kind mentions in `gatecli`, `gateslot`, `langtable`, `docs` and `pattern`, plus the head of `counterkinds.go`: docs describing the moved fact were not in context.
3. A search for prose saying what the darn writer's prompt carries: docs outside `darnengine` were not in context.
4. Users of `test_rules` and its sibling markers, the `shuttleparity` doc, and the preflight tests with `hubLocation`: fixtures and assertions for the changed wiring were not in context.
5. `stencils.go` docs, `docs/languages.md`, `PATTERN-test-speed.md`'s test-economy section, and the `gateslot` and `langtable` package docs: to check the exact sentences that calls 1 and 2 pointed to.

No throwaway repository was created.
