```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's changes force outside the lines it touches.

**Affected set, per change**

- **`clean` gate added ahead of `description` on the Describe rows** of the darn, hardener, jacquard and sampler recipes, and in the tapestry fixture `testdata/tapestry-rows-before-motif.yaml`:
  - Every YAML that declares `engine: Describe` is covered. My grep found only those five files, and the beam describer is a separate path that does not use this row.
  - Construction is covered. `describeEntry` resolves gates through `resolveGateSpec` (`internal/shedrecipe/entries_describe.go:34`). The `clean` case needs an absolute `env.WorktreeRoot` (`entries_gate.go:194-198`). The loom wiring sets it at `internal/loomcli/wiring.go:438` and the darn wiring at `darnwiring.go:352`, so construction does not fail.
  - Tests are covered. `TestDarnVerifyBudget` (darn and sampler `want`) is updated, the new `TestRecipe_DescribeRunsTheCleanGateFirst` was added, and `TestEscalation_PerchBudgetOneWithAutoAccept` swaps Describe for `fakeAlwaysDoneProducer`.
  - Docs are covered. `docs/overview.md:1168` and `:1449` name the `description` gate without claiming it is the only gate, so they stay true. `pattern/PATTERN-gate-slot.md:63` is about the description validator only and is unaffected.
  - The package doc is covered: `internal/landingshed/doc.go` `DescribeTable` is updated.
  - **The re-prompt message is not covered.** The Describe row gets the clean gate's generic findings text from `verifytree.UncommittedFindings` (`internal/verifytree/verify.go:356`), described in `internal/loomshed/doc.go:51-53`. That text tells the session "Commit each one that belongs to the change". The Describe stencil, which the diff keeps, says "Never commit". `describeEntry` sets no Describe-specific `Reprompt`. Compare `entries_darnwrite.go:41`, which does set one for its row.
- **Describe stencil gains the "Change no file but the description" bullet** (`contracts/stencils/landing/landing-template-describe.md:85-87`):
  - It agrees with the existing "Never commit" and `validate-description` rules. The stencil's header comment needs no change. Covered.
  - It contradicts the gate's own findings text, as above. This is the same defect as Finding 1 seen from the stencil's side.
- **Doc comment change in `internal/landingshed/doc.go`:** it matches the order `describeEntry` builds, the row gates ahead of the table gate (`entries_describe.go:56`). Covered.
- **Commit messages and departures:** there is no `Pattern-Departure:` trailer, and none is needed. A `Root-Cause:` trailer is present. No PATTERN changes are declared, so nothing had to land. The escalation test's swap removes no assertion: `describeDone` is still asserted, so no `Loosened-Check:` trailer is needed.

**Findings**

1. **MEDIUM, consistency.** Location: `internal/shedrecipe/entries_describe.go:34`, which feeds the Describe lead the message from `internal/verifytree/verify.go:356`.
   - Summary: when the clean gate holds a Describe turn end, it re-prompts with "Commit each one that belongs to the change, delete the rest". The Describe prompt forbids committing and asks for the change to be undone. The session gets two contradictory instructions, and only the stencil's pre-emptive bullet steers it right.
   - Evidence: `verify.go:356` (the findings text), `landing-template-describe.md:84-87` (the "Never commit" rule and the new undo instruction), `loomshed/doc.go:52` ("It asks the session to commit what belongs to its change"). The Describe row sets no `Reprompt` override; compare `entries_darnwrite.go:41`.
   - Fix: give the Describe row's clean gate entry a Describe-specific re-prompt or findings text that says to put changed files back and delete created ones, never to commit.

**Tool calls**

1. A grep across the repository for other `engine: Describe` YAMLs, for docs and patterns naming Describe gates, and of the beamcli Env wiring. My context lacked whether other Describe rows or Env builders exist.
2. A grep of docs, stencils and Go comments naming the clean gate. My context lacked which documents describe the clean gate's rows or message.
3. Reads of `loomshed/doc.go:46-58`, the Describe mentions in the recipe docs, and the `Reprompt` overrides in `shedrecipe`. My context lacked the clean gate's package-doc wording and whether any row overrides the re-prompt.

I created no throwaway repositories.
