```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I traced each changed signature, output, key, message and file shape to what reads, asserts or describes it.

## Per change: what reads it, and whether the diff covers it

- **`NewVerifyGate` gains a `recordsUnrun` parameter.**
  - Production callers: `entries_gate.go` (verify rows) and `entries_gatefixer.go` (the guard pass). Covered.
  - Test callers: the four loomshed integration tests and `webstercli/verify_parity_integration_test.go`. Covered.
- **The unrun-test line now opens with `gateslot.UnrunTestsPrefix`.**
  - Producer: `cardtiers.go`.
  - Literal assertions in `cardtiers_test.go:212-262` and `scopes_integration_test.go`. These still match the same text. Covered.
- **New record `unrun-tests.txt`, with `verifytree.WriteUnrunTests` and `ReadUnrunTests`.**
  - Package doc `verifytree/doc.go` updated. Covered.
  - Reader: `reviewRubricNotes`. The `seam_enforcement_test.go` import comment is updated. Covered.
- **New `RubricNotes.UnrunTests` field and `unrun_tests` marker.**
  - `ReadRubric` fills it, `TestReadRubric` has a row for it, and the `rubric_test.go` allowlist includes it. Covered.
  - The Bouncer's `rubricNotes()` (`shedadapters/bouncer.go:1864-1875`) and its config wiring (`entries_bouncer.go:341-342`) do not fill it. Not covered (finding 1).
  - The header comment of `loom-rubric-code-review.md` still says the rubric carries no top-level markers. Not covered (finding 3).
- **New rubric dimension "Changed tests left unrun".**
  - The full rubric gets the dimension and the record section.
  - The brief rubric gets the dimension name only, with no record section and no marker. Not covered (finding 1).
- **The dead-code guard's marker becomes `//lym:only darn-guards upkeep`.**
  - `PATTERN-test-only-code` and `PATTERN-test-speed` background files are updated. Covered.
  - The `PATTERN.md` index line names no marker, so it needs no change. Covered.
  - This hub's `gate.yaml` declares `darn-guards`. Covered.
  - The `template.yaml` comment says a hub without `darn-guards` "runs no such pass". With this marker in the tree, such a hub instead refuses every `--gate` call. Not covered (finding 2).
  - `docs/research` reports mention the old marker. They are point-in-time studies, so not flagged.
- **Edited tier and unrun lines for a key of scope `own`.**
  - `doc.go`, `stepsdoc.go`, `cardtiers.go` comments, the `scope.go` field and function comments, the `template.yaml` keys line, and the `changereach.go` warnings are all updated.
  - Test: the new step in `TestGateTest_ScopeFlows`. Covered.
- **`cardPackages`, `readCards` and `cardMatches` move to `scopecards.go` unchanged.**
  - Callers are in the same package. Covered.
- **Commit messages.**
  - No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and none is needed.
  - The messages agree with the diff. Commit `56f2530` says a key of scope `own` "takes what the card scope already does". The high-risk widening path falls outside that claim; the correctness lens owns it.

## Findings

1. **MEDIUM, consistency.** `contracts/stencils/loom/loom-rubric-code-review-brief.md:43` and `internal/shedadapters/bouncer.go:1864`.
   - The brief rubric that the Code-Bouncer seed and judge read now lists the dimension "Changed tests left unrun".
   - It has no `## Changed tests left unrun` section and no `unrun_tests` marker, and the Bouncer's `rubricNotes()` never reads the record.
   - So a Bouncer focus entry or judge ruling on that dimension cannot see which tests were left unrun.
   - Evidence: the brief stencil (full text read, `## Dimensions` list); `bouncer.go:1866` builds `RubricNotes{GateTiers, Amendment}`, then WebsterRecord and ReviewBase, and nothing else; `entries_bouncer.go:341-342` wires only `WebsterRecord` and `ReviewBase`.
   - Fix: either give the brief form the record section with `{{.unrun_tests}}` and have the Bouncer config read `verifytree.ReadUnrunTests(env.VerifyDir)`, or keep the dimension out of the brief.
2. **LOW, consistency.** `internal/gateslot/template.yaml:38`, with `cmd/lym/testonlycode_linux_test.go:105`.
   - The template comment says a hub without the `darn-guards` key "runs no such pass".
   - The repository's own dead-code guard now names `darn-guards`, and `gatecore.PartitionOnlyTests` refuses every `--gate` call whose module holds a marker naming an undeclared key (`internal/gatecore/marked.go:62-75`).
   - The template's default `gates:` declares `upkeep` (`template.yaml:61`) but not `darn-guards`. So a hub of this repository built from the template refuses every `--gate` call instead of skipping the pass.
   - This hub's `_bolt/_lym/config/gate.yaml:81-83` declares the key, so this hub is unaffected.
   - Fix: say this in the template or pattern text, or add `darn-guards` to the template's defaults.
3. **NIT, consistency.** `contracts/stencils/loom/loom-rubric-code-review.md:7`.
   - The header comment still says the rubric "carries no top-level stencil markers".
   - The diff adds a `{{.unrun_tests}}` marker beside the existing `{{.amendment}}`, `{{.review_base}}` and the rest, so the comment is now further from the truth.
   - Fix: name the markers `ReadRubric` fills.

Not mine to judge, noted for the correctness lens: the rubric's own definition of `none` is contradicted by a darn tree-scoped verify call. That call is `keyCall` plus explicit targets (`loomcore/treescope.go:32-33`), so it takes the targets scope, prints no unrun lines, and clears the record on a pass.

Tool calls:
1. Grep for docs naming the dead-code guard or its marker, the `PATTERN.md` index entry, and the head of the full rubric stencil. My context lacked the readers of the marker change and the rubric's header comment.
2. Grep the gatecli docs for unrun-test wording, and the Bouncer config wiring in `entries_bouncer.go`. My context lacked how the Bouncer rows get their rubric notes.

No throwaway repositories created.
