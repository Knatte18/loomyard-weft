```yaml
lens: code-affected-set
outcome: reported
```

Task: own what the diff's changes force outside the lines it touches (lens code-affected-set).

**Affected sets per change**

| Change | Set searched | Covered |
|---|---|---|
| `beam.autonomy` levels, `raddle` approval | `docs/overview.md` (Autonomy section, raddle keys), `loom`/`beam` templates | yes |
| `docs/logging-inventory.md` deleted | links, `vocabScanAllowlist` | yes, only recorded command lines in `docs/research/**/calls.tsv` name it |
| `lymcwd` corrections (`Getwd`, ban exemptions, anchor, ownership map) | `docs/overview.md`, `pattern/PATTERN-cwd-resolution.md`, `docs/shared-libs/lymcwd.md` | **no**, finding 1 |
| `gateslot` doc no longer said to list the non-tier holders | `PATTERN-gate-slot.md`, `PATTERN-test-speed.md` | **no**, finding 2 |
| A pass's panic halts the run and re-execs the dobby | `PATTERN-dobby-runs.md`, `docs/overview.md` | **no**, finding 3 |
| `Load`/`LoadOrTemplate` caller lists cut | `cmd/lym/configstrictness_test.go`, `PATTERN-config-layers.md` | **no**, finding 4 |
| `--host farm`/`upkeep` line added in `docs/typescript-hub.md` | the sentence after it | **no**, finding 5 |
| `tmuxkit.Main` renamed to `testmain.Main` | `pattern/`, `docs/` | yes; `docs/benchmarks/test-suite-timing.md` is a run report |
| `finalize` key and `code-burler-fix` base command | `pattern/`, `docs/` | yes; a code comment at `internal/landingshed/finalize.go:969` still says "the `landing` gate", outside a docs-only task |
| Tagged run replaced by `prebuilt_lym` | `PATTERN-test-speed.md`, `PATTERN-test-isolation.md` | yes; `gateslot` code comments remain, out of scope |
| Glossary: `cartoon`, weaver note, `shed-sub-run-block` | whole glossary | yes |
| `lym init`, `lym loom abandon`, `lym clone` | all docs, stencils | yes |
| `Land` notice | `docs/overview.md:2748` | yes, now consistent |
| Hub view panels | the sections Gate runs, Farm, Costs and Inbox | yes |
| Claude accounts | whole file; the `#the-orchs-account` anchor exists (line 357) | yes |
| PR-Review's off | recipes, testdata | non-doc comments, named in the description |
| fsnotify owner, `EndSubject`, force-add, claim settlement, seed push, denied forms, `baseUrl`, test-side directory | `pattern/`, `docs/` | yes |
| New anchors `#switches`, `#dev-mode` | `docs/hub-view.md` | exist |
| Declared PATTERN changes, stencils | none declared, none changed | n/a |
| Commit messages | three subject lines, no trailers | no departure needing one found |

**Findings**

1. **MEDIUM, `consistency`, `docs/overview.md:83`, `:108`, `:111`, `:116-118`.** The overview still makes the `lymcwd` statements the diff corrects in `docs/shared-libs/lymcwd.md` and `pattern/PATTERN-cwd-resolution.md`.
   - Line 83 calls `Getwd()` "the only permitted call to `os.Getwd` outside `cmd/lym/main.go`". Lines 116-118 say the scan fails the token anywhere outside "those two places". `enforcementAllowlist` also admits `scankit.go` and research probe areas.
   - Line 108 sends the reader to `PATTERN-cwd-resolution` for the "full per-token ownership map". The diff moved that same pointer in `lymcwd.md:139` to `internal/lymcwd/enforcement_test.go`. A grep of the background for the map's tokens finds only the reserved names at line 67.
   - Line 111 says `Resolve` "proves that cwd is the root of a git worktree". The diff corrected this in the background: cwd must equal the anchored directory, which can be a subdirectory (`checkCwdAnchorGate`, `internal/lymcwd/anchor.go`).
   - Fix: correct these sentences the same way, or cut them and point to `lymcwd.md`.

2. **LOW, `consistency`, `pattern/PATTERN-test-speed.md:113`.** It still says "the non-tier holders `internal/gateslot`'s doc lists each hold one". The diff corrected the same phrase in `PATTERN-gate-slot.md`, because that doc describes the holders and lists none (`internal/gateslot/doc.go:111`). Other lines of this section were edited.

3. **LOW, `consistency`, `docs/overview.md:427`.** The `internal/gopanic` entry says a panic in a dobby's pass "ends that pass alone". The corrected `PATTERN-dobby-runs.md:16` says the panic halts the run and the dobby re-execs, starting no pass meanwhile. `internal/dobbyengine/passes.go:668-705` records `PassPanic` and calls `panickedPassHalted`.

4. **LOW, `consistency`, `pattern/PATTERN-config-layers.md`, section Strictness.** The diff cuts both caller lists and leaves no pointer to where the sets are pinned.
   - `cmd/lym/configstrictness_test.go:18-56` pins them as exact sets, and no file under `pattern/` names that test (grep).
   - The test's comment (lines 21 and 48) and failure text send a reader to this background, which no longer says which policy a caller belongs under or where the sets are.
   - Fix: one clause naming `cmd/lym/configstrictness_test.go`, as the other cut lists got.

5. **LOW, `consistency`, `docs/typescript-hub.md:311-312`.** The new line "`--host farm`, and an `upkeep` gate call with no `--host`, override both." sits right before the old "Both are set from the prime". "Both" there meant the two settings, and now reads as the two overriding calls. Fix: move the new line after that sentence, or name the settings.

**Tool calls**
1. Grep over docs, `pattern/` and Go for the old wording of each correction: the context held the diff but no repository-wide search.
2. Headings, glossary, overview and reed-log greps: checks anchors and twin sentences the context lacked.
3. A second grep over docs and `pattern/` for the remaining corrections: same reason.
4. `docs/overview.md:96-124`, the hub-view sections, and greps for the ownership map, the strictness test and the gateslot phrase: only the diff hunks were in context.
5. The `gopanic` package doc, and overview greps on `Getwd`, red-first and prebuilt: confirms findings 1 and 3.

I created no throwaway repository.
