```yaml
lens: code-affected-set
outcome: reported
```

The lens: what the diff's changes force outside the lines it touches (callers, tests, docs, stencils, specs, rule documents) and whether the diff covers each.

**Per change: the affected set, covered or not**

- **New package `internal/notebooklint`** (`LintCommitRange`, `StripChanged`, `WayForward`, `StripVerb`, `Finding`).
  - Callers are `loomshed.NewVerifyGate` (covered) and the `stripnotebooks.go` verb (covered).
  - The loomshed told-geometry import allowlist (`seam_enforcement_test.go`) is covered.
  - The `docs/overview.md` module table is covered.
  - `PATTERN-gitrepo-client-boundary`: git runs only through `gitrepo`, so it is covered.
  - `PATTERN-sole-parsers` does not list the notebook format, so it forces nothing.
  - `PATTERN-test-only-code`: the export lives in `export_test.go`, so it is covered.
- **Verify gate: notebook lint added before the comment lint** (`verifygate.go`).
  - The `NewVerifyGate` doc comment, the `loomshed` doc.go and the overview verb paragraph are covered.
  - The round scenario integration test is covered.
  - `contracts/specs/shed-recipe-spec.md:166-167` is **not covered**. It still says `Env.VerifyMergeBase` is "the base of the headroom lint, which runs before the comment lint", and under the darn form "the base of both lints". It is now the base of three lints, the notebook lint included.
  - `pattern/PATTERN-gate-slot.md` pairs list: covered by the new bullet, but the bullet breaks the section's own rule (finding 2).
  - Stencils describing the verify gate's lints: a search for "headroom lint" or "headroom and comments" found none.
  - `gatefix-frame-cold.md` explains the comment finding's self-check, while the notebook finding carries its own way forward in its text. Nothing is forced.
- **New loom verb `strip-notebooks`.**
  - `verbUsesLightweightWiring` and the `wiring_test.go` row are covered.
  - The `AddCommand` list is covered.
  - The overview loom verb list is covered.
  - `arm.go` `resolveRunID`: the verb is not a generic shed verb and takes no arguments, so it reaches no seed refusal. No change is forced.
  - `arm_seed_test.go`'s "never refuses" table lists the other lint verbs but not this one. That is a missing row for one case, so it is no finding.
  - `contracts/stencils/webster/webster-body-implementer.md:126` lists the loom verbs "always allowed from any strand" and omits `strip-notebooks`. The sandbox ban covers mutating `lym fabric` verbs only, so the loom verb is not refused, and the shipped agents-file entry names the verb to every session. No finding.
- **Shipped heddle entry `lym-notebooks`, order 40.**
  - The `store_test.go` pinned row is covered.
  - The order slots after the existing 10, 20 and 30 agents-file entries without a collision.
  - The other references to sibling slugs are research data snapshots, which are measurement records and not affected.
- **Commit messages.** The range carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and no trailer is needed.
- **Declared PATTERN changes.** The directive declares none, so nothing is checked.

**Findings**

1. **LOW, consistency**, at `contracts/specs/shed-recipe-spec.md:166`. The recipe spec still names `Env.VerifyMergeBase` as the base of the headroom lint alone, running before the comment lint, and under the darn form as "the base of both lints". The diff makes it the base of the notebook lint too, which runs between those two.
   - Evidence: `shed-recipe-spec.md:166-167`, and `verifygate.go`, where the hunk at `@@ -155,6 +159,14` passes `headroomBase` to `notebooklint.LintCommitRange`.
   - Fix: say the base serves the headroom lint and the notebook lint, which run before the comment lint, and under the darn form all three lints.
2. **LOW, consistency**, at `pattern/PATTERN-gate-slot.md:73-75`. The new Pairs bullet sits under the rule that "a mechanical gate's closure and its CLI self-check verb call the same package function". The bullet pairs the gate's `LintCommitRange` with `strip-notebooks`' `StripChanged`, which are different functions. `strip-notebooks` is a fixer verb and no self-check, so the entry contradicts the section's own rule.
   - Evidence: `PATTERN-gate-slot.md:45`, and the new bullet in the diff at `006-pattern.diff`.
   - Fix: either drop the bullet and name the shared check elsewhere, or reword it so it claims no closure/self-check pairing.

**Tool calls**

1. Grep for the `lint-tiers` mentions and the "headroom lint" wording, plus the shipped.json orders: to find the docs, stencils and tests that list the sibling lint verbs, which the manifest lacked.
2. Read the `arm_seed_test.go` table and the stencil lines naming the lint verbs: to see whether the verb lists force a `strip-notebooks` row.
3. Read `resolveRunID` in `arm.go` and grep the other `lint-tiers` verb lists: to check whether the new verb hits the seed-presence refusal.
4. Read the context of `webster-body-implementer.md`, `gatefix-frame-cold.md` and `gatefix-body-card.md`, and grep for references to shipped slugs and overview verify-gate text: to judge which stencils and docs are affected.
5. Read overview lines 1296-1306, grep the contracts for "headroom", and grep PATTERN for `notebooklint`: this found the stale `shed-recipe-spec.md` line.
6. Read the `PATTERN-gate-slot.md` rule line and `shed-recipe-spec.md` lines 160-170: to confirm the wording of both findings.

I created no throwaway repository.
