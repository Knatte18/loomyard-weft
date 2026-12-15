```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: I checked what outside the diff reads or describes the changed `CardPackages` behaviour, and whether the diff leaves any of it wrong.

**Per change, the set found and whether it is covered**

1. **`planparser.CardPackages` now drops a directory the cards removed something from when it is gone from the worktree** (`internal/planparser/targetdirs.go:88-138`).
   - Production caller: `gatecli.cardPackages` (`internal/gatecli/scope.go:925-930`) is the only one. Its comment ("the Go packages of the named cards per module") is still accurate. Covered.
   - Downstream readers in `gatecli`:
     - The tier1 run over edited test files (`internal/gatecli/cardtiers.go:114,175`) only looks at packages already in scope, so a dropped package stays out of it too.
     - The scope messages at `scope.go:369,389` speak generically of "the cards' packages", which stays true.
     - Covered.
   - Tests: `TestCardPackages` (`internal/planparser/cardpackages_test.go:71-80`) gains a row for the new drop and a row for the kept case. `scope_test.go` covers how module main packages join the card packages and does not assert the drop rules. Covered.
   - Docs and stencils: `contracts/specs/loom-plan-spec.md:345,354,363-364`, `contracts/stencils/webster/webster-body-implementer.md:87,135`, `contracts/stencils/gatefix/gatefix-body-card.md:47` and `contracts/stencils/weaver/weaver-template-batch.md:138` all say only that the gate "computes the card's packages from the plan". None lists the drop rules, so none goes stale. Covered.
   - `internal/planparser/doc.go` and the `gatecli` package doc have no other `CardPackages` or drop-rule text besides the line this diff adds. Covered.
2. **New unexported helpers `removedRefs` and `isDir`** (`targetdirs.go:152-168`). Their only caller is `CardPackages`. `CardCovers` keeps its behaviour, and its other caller, `batcher/boundary.go:43`, is untouched. `CardTargetDirs` is unchanged, so `verifypackage.go:89`, `batcher/dag.go:188` and `batcher/estimate.go:368` are unaffected. Covered.
3. **`gatecli/doc.go:220`: a new sentence on the `--card` package selection.** No other doc or stencil states `--card` selection rules at this level of detail, so no twin needs the same sentence. Covered.
4. **Repository rules.**
   - `PATTERN-sole-parsers`: the ref-to-directory mapping stays inside `planparser`. OK.
   - `PATTERN-test-speed`: the change adds rows to the existing table test, not new tests. OK.
   - `PATTERN-code-conventions`: the `gatecli/doc.go` sentence documents that package's own `--card` flag. OK.
   - Declared PATTERN changes: this round's directive declares none, so there is nothing to check.
5. **Commit messages and departures.** The one commit, d017d1d8, carries a `Root-Cause:` trailer naming the defect the diff removes: a Move source kept an emptied, absent directory in the list. It has no `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed: no assertion is loosened.

**Findings**

None.

**Tool calls**
- A grep of `internal`, `contracts`, `docs`, `PATTERN.md` and `pattern/` for the wording on card packages and Delete-only drops, plus a read of `webster-body-implementer.md:80-95`. My context did not yet hold the docs and stencils that describe how `--card` picks packages.
- A grep of `internal/planparser/doc.go` and `internal/gatecli/doc.go` for `CardPackages` and drop-rule text. My context lacked those package docs. The first attempt also searched `docs/`, which flooded the output, so I narrowed it.

I created no throwaway repositories.
