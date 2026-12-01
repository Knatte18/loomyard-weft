```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, I traced what reads, asserts or describes it, and checked whether the diff left any of those wrong.

**Per change, the set found and whether the diff covers it**

1. **`computeScope` card key now plans a guard step limited to `guardTiers`; `scanGuards` filters by it** (`internal/gatecli/scope.go`)
   - Readers: `run.go:123` (scan gate on `sc.guardStep`), `tiers.go:209` (plan gate on the same field), `scanGuards`, `listedPackages` and the `scope.guardStep` field comment.
   - Docs: `doc.go:163–168` and `doc.go:257–264`.
   - Tests: `scopes_integration_test.go` subtests at 543, 897 and 972.
   - Status: covered.
2. **The card call's stderr line changed text** (`scope.go:513`)
   - Asserted at `scopes_integration_test.go:584`.
   - A grep for the old "no guard step" text finds it nowhere else; the hits are only unrelated dotnet, none and whole-scope lines.
   - Status: covered.
3. **`--card` flag help and `Long` help** (`cli.go`)
   - No other reader or test asserts that text.
   - Status: covered.
4. **`gate.yaml` template comment for `card`** (`template.yaml:18`)
   - It matches the template's `card: {tiers: [0] ...}` row.
   - Status: covered.
5. **Plan spec per-card and per-batch bullets** (`loom-plan-spec.md:341–350`)
   - They match the code: the batch key's `guardTiers` stays nil, so it takes every guard test.
   - Status: covered.
6. **Weaver batch stencil** (`weaver-template-batch.md:127–128`)
   - The Weaver batch gate is the `card` key (`internal/weaverengine/render.go:106`, `strand.go:114`), so "guard tests of its own tiers" and "a higher tier's guard tests are not yours" are both true.
   - Status: covered.
7. **Webster implementer stencil** (lines 46 and 74–78)
   - Its own batch gate section (lines 122–125) is the rule the new text points to.
   - Status: not covered. That section still reads only for the batch gate, which is finding F1.
8. **`TestFslinkOnly_NoRawLinkCalls` moved to `internal/fslink`**
   - `osImportName` stays defined in `cmd/lym/baretemp_test.go:34`, so `cmd/lym` still compiles. The new copy sits in `package fslink_test` beside `package fslink`'s `testmain_test.go`, and those two can coexist.
   - `scankit.ModuleRoot` walks up from the package directory, so the scan still reaches the module root.
   - Outside `docs/research` (historical TSVs), no reference to `fslinkonly_test.go` is left.
   - `pattern/PATTERN-lym-files.md:115` was updated.
   - Status: covered.
9. **New `PATTERN-test-speed` bullets** (lines 129–137)
   - The `cmd/lym` guards that are always eligible to run (`uncontainedwrite`, `gitrepoboundary`, `remoterefslock`, `rawgitmutation`, `destructiveguard`, `cwdmutation`) each scan one package's source under `//lym:watch`. None is a whole-repository scan, so none conflicts with the new "never in `cmd/lym`" bullet.
   - The `PATTERN.md` index line for `PATTERN-test-speed` still holds as written.
   - Status: covered.
10. **Declared PATTERN changes**: the directive declares none, so this check has nothing to land.
11. **Commit messages**
    - `988d6284c` carries a `Root-Cause:` trailer that names the defect the diff removes: `guardStep` was false for the card key.
    - No `Pattern-Departure:` or `Loosened-Check:` trailer is present, and none is needed: the test changes add expected guard invocations and widen no assertion.
    - Status: covered.

**Findings**

- **F1. Severity LOW, class `consistency`, location `contracts/stencils/webster/webster-body-implementer.md:77-78`.**
  - Summary: the card-gate passage sends a guard failure to "the guard-test fix rule of the batch gate section below". That section was not updated and still scopes the rule to the batch gate alone. It says "The batch gate's runs … can fail on a file no card lists … When a `//lym:guard` test fails so, in either, fix it in a ` (fix)` commit of the card that caused it" (lines 122–123) and "Change only a file that guard test's failure names this way" (line 125).
  - Effect: at a card gate, before the card's commit, the rule the implementer is pointed to describes batch-gate runs and a ` (fix)` commit. That contradicts the new "fix it in this card's own change", and leaves the line 46 bound ("at a card gate or the batch gate") without a matching rule.
  - Fix: make lines 122–125 cover a guard-step failure at the card gate as well. Under it, the guard fix goes into the card's own commit; the ` (fix)` commit stays for the batch gate.
  - Evidence: `webster-body-implementer.md:46`, `:76-78` and `:122-125`, read in the tool output above.

**Tool calls**

1. Grep of `contracts/`, `docs/*.md`, `doc.go`, `PATTERN.md` and `pattern/` for guard-step wording that names card or batch. The manifest held no stencil or doc text beyond the diff hunks.
2. Read of `weaver-template-batch.md:108-132`, `webster-body-implementer.md:112-128` and Weaver's gate-key callers. I needed the batch gate sections the changed lines point to, and which key the Weaver batch gate uses.
3. Headers and watch markers of the always-run `cmd/lym` guard files. I needed them to test the new `PATTERN-test-speed` "never in `cmd/lym`" bullet against the guards already there.
