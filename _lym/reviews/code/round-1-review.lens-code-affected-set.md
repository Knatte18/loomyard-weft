```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each behaviour the diff changes, I found what calls, reads, asserts or describes it, and checked whether the diff leaves any of it wrong.

**Per change, the affected set:**

1. **What `CardPackages` returns** (`internal/planparser/targetdirs.go:150`): a directory missing from disk that a higher-numbered card in the set removes now drops out.
   - Only caller: `internal/gatecli/scope.go:937` `cardPackages`, reached from `internal/gatecli/scopekind.go:101` `deriveGoPackagesScope` for `--card` under the `go` scoper. It passes the result straight on, so nothing there goes stale. Covered.
   - Test: `internal/planparser/cardpackages_test.go` `TestCardPackages`, which gains two rows. That is the only test asserting the output; no gatecli test asserts the card package list. Covered.
   - Doc comment of `CardPackages` (`targetdirs.go:144-147`): updated in the diff. Covered.
   - Package doc `internal/gatecli/doc.go:227-230`: a line was added. Covered, with the wording NIT below.
   - `docs/overview.md:1347`: says only that a `--card` scope takes the cards' packages and every package that reaches them. It never lists the drop rules, so nothing goes stale. Covered.
   - `docs/languages.md:32,35,205`: describe the scope kinds and plan kinds, not Go package selection. Not affected.
   - Stencils: `_bolt/_lym/stencils/webster/webster-body-implementer.md:125` names `--card` only as a scope form. Not affected.
2. **New unexported helpers `removedByLaterCard` and `refRemovesDir`** (`targetdirs.go:226-259`): `CardPackages` is their only caller. They reuse `RefMember`, `RefScope` and `removedRefs` without changing them. Covered.
3. **Repository rules:**
   - `PATTERN-sole-parsers` (`pattern/PATTERN-sole-parsers.md:56,75-79`): ref-shape decisions stay inside `internal/planparser` through `RefScope` and `RefMember`. Complies.
   - `PATTERN-code-conventions`: the `doc.go` line documents only its own package. Complies.
   - `PATTERN-file-length`: `targetdirs.go` is 575 lines, under 1000. Complies.
   - `PATTERN-test-speed`: the new rows run in the existing test at `tiergate.Require(t, 0)`. Complies.
   - Declared PATTERN changes: the directive declares none, so there is nothing to land.
4. **Commit message** (0811d65): it has no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and makes no claim of agreement or improvement. What it says matches the diff.

**Findings:**

- **NIT · consistency** · `internal/gatecli/doc.go:230` · The new line says "a later named card", but the code means a card with a higher number (`targetdirs.go:233`, `card.Number &lt;= number`), not one later among the ids given. `readCards` returns cards in the order of the ids (`internal/gatecli/scope.go:940`), so a reader of `--card` can take "later named" to mean the order of the flags. The `CardPackages` doc comment (`targetdirs.go:145`) and `_lym/landing/summary.md:22` both say numbered after. Fix: say "a named card numbered after it" in `doc.go`.

Tool calls I made, all to items the reading manifest did not cover:
1. A grep for `CardPackages`/`cardPackages` callers, docs naming the named cards' packages, and `--card` in `docs/overview.md` and `docs/languages.md`. The manifest had the definition and `scope.go` but not the `scopekind.go` caller or which docs touch this.
2. A grep of `pattern/PATTERN-sole-parsers.md` for the planparser rule, and of the stencils for `--card` package wording. The manifest named the pattern file but had not read it, and had no stencil search.
3. `sed` of `docs/overview.md:1344-1352` and `internal/gatecli/scopekind.go:90-110`, to read the doc sentence and the call site the greps pointed to.

I created no throwaway repositories.
