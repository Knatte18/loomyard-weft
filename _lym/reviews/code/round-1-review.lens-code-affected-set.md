```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. I traced every consumer of what the diff changes and checked whether the diff left any of them wrong. One finding: a sentence in the gate-slot pattern file.

**Per change, the set found:**

- **`tierlint.TestFunctions` / `FileFailure`, moved out of `cmd/lym`.** Callers are `cmd/lym/llmtier_test.go`, `cmd/lym/tierpurity_test.go` and `cmd/lym/tiertags_test.go`. All three are updated, and no remaining caller of `testFunctions` or `holdsTestFunction` exists. Covered.
- **`impactset.buildConstraint` renamed to `BuildConstraint`.** Its callers are `impactset.FileTier` and `tierlint.FileFailure`, and both are updated. `cmd/lym/tmuxisolation_test.go:115` keeps its own private `buildConstraint`. That copy already existed before the diff, and the export does not make it wrong. Covered.
- **New lint name `gateslot.LintTiers`.**
  - Config validation and its error text (`internal/gateslot/config.go:531-532`) are updated, and so is the refusal row in `config_test.go`.
  - The `runLints` switch and the `lintWayForward` map are updated.
  - The re-run hint in the failure report (`internal/gatecli/failurereport.go:289-290`) derives `lym loom lint-<name>`, so it yields `lym loom lint-tiers` without a change.
  - The `GateKey.Lints` doc, the `LintTiers` doc and the template comment are updated. The generic lints sentence in `gateslot/doc.go:86` names no lint, so it stays true.
  - `loomshed.NewVerifyGate` reads no gate-key lint list; it calls `patternlint` and `commentlint` directly (`internal/loomshed/verifygate.go:138,148`), so it has nothing to learn.
  - Covered.
- **New verb `lym loom lint-tiers`.**
  - Its registration in `cli.go` and the lightweight-wiring list are added, with rows in `wiring_test.go` and `arm_seed_test.go`.
  - The `docs/overview.md` verb list and the lint paragraph are updated.
  - The gatefix card stencil and the webster implementer stencil name it, and the existing assertion in `websterengine/template_test.go` is shifted to the new contiguous text.
  - Covered.
- **The lint-step description in `gatecli/doc.go`.** Updated. Covered.
- **Rule documents.** `PATTERN-test-speed.md` (enforcement line, `card` row, landing-guard bullet) is covered. `PATTERN-gate-slot.md`'s parity list is not; see the finding below.
- **Declared PATTERN changes.** The directive declares none, so nothing is checked here.
- **Commit messages.** Neither commit in the range carries a trailer, and the diff needs none: no departure, no loosened check, no bug-fix root cause.

**Finding:**

- **Severity:** MEDIUM
- **Class:** consistency
- **Location:** `pattern/PATTERN-gate-slot.md:69-70`
- **Summary:** The new parity bullet for `tierlint.Lint` sits between the `pattern` pair's bullet and that bullet's continuation sentence. The sentence "The Webster-Burler-Fix round gate (`loomshed.NewVerifyGate`) is the pair's third caller when it is told a merge base." now reads as part of the `tiers` pair. That is false, because `loomshed.NewVerifyGate` never calls `tierlint`.
- **Evidence:**
  - The base text, via `git show 8921358f0:pattern/PATTERN-gate-slot.md`, has the continuation sentence directly under the `patternlint.Lint over pattern.Headroom` bullet.
  - In the diff (`011-pattern.diff`, lines 7-10), the new bullet is inserted before that sentence.
  - `internal/loomshed/verifygate.go:138` calls `patternlint.Lint` only; there is no `tierlint` import.
- **Fix:** Move the new `tiers` bullet below the continuation sentence, so the sentence stays with the `pattern` pair.

**Tool calls:**
1. I grepped for leftover callers of `testFunctions`, `holdsTestFunction` and `buildConstraint`, and for files naming the lint list or lint labels. The context lacked repository-wide callers outside the diff.
2. I read the private `buildConstraint` in `cmd/lym/tmuxisolation_test.go`, the config readers of `lints`, and the remaining `lint-comments`/`lint-pattern` mentions. The context lacked those sites.
3. I read the failure report's re-run hint in `gatecli/failurereport.go` and the `lints` sentence in `gateslot/doc.go`. The context lacked how the hint derives the verb name.
4. I read the lint context in `docs/overview.md` around line 977 and the phrasings of the comment and headroom lints in stencils, specs and patterns. The context lacked the prose that describes the lint set.
