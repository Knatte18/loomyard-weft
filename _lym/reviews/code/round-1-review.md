---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/configsync/configsync.go:582
    summary: readHubBaseFile reads the template base of every seed-only module before the decision's early return, so an unreadable models.template-base beside an absent models.yaml without SeedDefaults now fails the whole hub reconcile, a behaviour change the test-speed board entry does not license
    fix: "Give readHubBaseFile a seedDefaults bool parameter, passed opts.SeedDefaults from its one caller at internal/configsync/configsync.go:546. Inside it, right after computing absent, return in (existing nil, present false) without reading the prime's copy or the template base when `!m.HubWide && absent && !seedDefaults`, the same condition decideHubBaseFile returns early on (internal/configsync/hubbase.go, its first if), so the read order matches the base's continue before readTemplateBase. Then delete the bullet in _lym/landing/summary.md's Design decisions section that says an unreadable models.template-base beside an absent models.yaml now fails the run, and reword the bullet's first sentences so they no longer claim every seed-only module's template base is read. Unverified: that no test asserts the new failure; the shell test's unreadable-base subtest uses profiles, which is hub-wide and stays failing."
  - id: F2
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:60
    summary: The CPU-profile claim under Measurements names no command and compares one test's CPU before (19.8 s) with the whole package's CPU after (3.9 s), so it cannot be reproduced and is no like-for-like before and after figure
    fix: "In _lym/landing/summary.md's Measurements section, either delete the paragraph opening \"CPU profiles show the same drop independently of load\", or rewrite it to name the profiling command and give the same scope before and after: the whole package's CPU before and after, or TestReconcileHubWideAt_SeedOnlyFileFollowsItsTemplate's before against TestDecideHubBaseFile_SeedOnlyFileFollowsItsTemplate's after. A before figure needs a build of b7fffd259, which the fixer cannot make, so deleting the paragraph is the fix that holds without it."
---

### [MEDIUM] The shell's template base read widens when a hub reconcile fails

**Location:** `internal/configsync/configsync.go:582` (`readHubBaseFile`)

**Issue:**
In the old loop, a non-hub-wide module whose file was absent, run without `SeedDefaults`, hit `continue` before `readTemplateBase` ran.
The new `readHubBaseFile` reads the template base whenever `m.SeedOnly` is set, and only after that does `decideHubBaseFile` return early.
`models` is seed-only and not hub-wide (`internal/configreg/configreg.go:183`).
So an unreadable `models.template-base` beside an absent `models.yaml` now fails both the dry run and the apply.
That reaches the callers that pass `Apply` alone, among them `internal/fabriccli/fabric.go:702` and `internal/fabriccli/clone.go:73`.
The board entry asks for a test-speed rewrite that keeps behaviour.
It licenses no new failure path, and the change description's own disclosure of the change does not license it either.
The extra prime read for every absent file changes nothing, because `primeConfig` never fails.
The fix restores the base's order for both reads.
Three lenses raised this: code-scope at MEDIUM, code-affected-set at MEDIUM and code-correctness at LOW.
It is kept once, at MEDIUM, as unrequested scope.

### [LOW] The CPU-profile claim carries no command and compares unlike scopes

**Location:** `_lym/landing/summary.md:60` (Measurements)

**Issue:**
The `lym gate test` figures in the table answer the board entry's measurement request and bear out the claim: 12.36 s and 14.23 s before, 1.94 s and 1.62 s after, at tier0, the package's only tier.
The added paragraph says CPU profiles show the same drop, but it names no profiling command.
Its two figures also cover different scopes: one test's 19.8 s of CPU before, and the whole package's 3.9 s after.
The same applies to the opening claim that 82% of the time sat in `configreg.MoveSettings`.
As written, this is an improvement claim no one can reproduce or compare.

## Rejected

- code-tests, LOW, tautological `wantFiles` in `TestReconcileHubWideAt_WritesOnlyOnApply`. Rejected because the assertion's subject is that the shell writes the decided bytes, and the reader of the template base compares it against `templateBaseContent` by `bytes.Equal`, so equality with that helper is the contract.
  Asserting the header's wording as a literal would pin static prose, which the rubric also flags.
  The base's own follow test already built `currentBase` the same way.
- Naming the tooling in `docs/research/README.md` and the report preamble through `` (`ts-configsync`) ``. Not flagged: the index's outcome lines already cite task slugs such as `ts-fabriccli`, so the repository holds these names as its own subject.

## Focus departures

None.
I drove every focus entry and give a verdict on each:
- `SettingsMover.Move` matches the old per-block `MoveSettings` on every input traced.
  This holds for the skip rule, the whole-key prefix walk (pinned by the dotted-profile row at `internal/configsync/configsync_test.go:979`) and the expansion of only the areas the object holds.
- `decideHubBaseFile` keeps every seed, follow, move and prune rule and the split between dry run and apply.
  The shell writes exactly the returned bytes, and writes nothing when they are nil.
- The new failure on an unreadable models base is not licensed (F1).
  The merge-danger call of `two-way` and `config` fits, because the diff changes no record format, no setting's meaning and no data.
- Every removed assertion is held again, by a row or by the shell test, and no assertion is loosened.
- No new test computes its expected value through `decideHubBaseFile`, and no new test duplicates another.
- `appliedHubBase` reproduces what the next read sees after an apply, so the second decision runs over the same bytes the old test's second apply read.
- The measurement table uses the command the entry names, two runs each, at the package's one tier. The CPU-profile claim is F2.
- The `doc.go` line and the research outcome lines describe what the diff does.
