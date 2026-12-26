```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. I traced what each change forces outside its own lines.

**Affected set, per change**

1. **Stencil: cold-fixer paragraph in `weaver-template-batch.md`**
   - Batch gate: `RenderBatchPrompt` renders the batch gate with `CardGateKey`, as does `batchGateCall`. So "a card's gate or the batch gate" may hand off, even though `decodeGates` allows `fixer` on the `card` key alone. Covered.
   - `gatefix-body-card.md` and `gatefix-fragment-commit-subject.md` give the subject `fix: <summary>` and leave edits to the card's files uncommitted. They agree with the paragraph.
   - `detachfixer.go` (stray and lost card work) and `fixerformat.go` (separate formatting commit) agree.
   - `implementer-fragment-card.md`, "Fixes after a commit", governs the implementer's own fixes with ` (fix)`. No conflict.
   - `implementer-fragment-report-fields.md` reads `head_sha` last, so fixer commits are included.
   - Template header comment and markers: no marker was added, so nothing is stale.
   - `loom-plan-spec.md`, "Per card" and "Per batch", does not mention a fixer. It is incomplete on this point but not made false.
   - No rule of the stencil is dropped or weakened.
2. **`lym gate test` help and `--tier` flag text**
   - The dropped `--upto` range and bar on manual tiers: covered by the `--upto` flag text.
   - The dropped default: covered by the `--tier` flag text.
   - `gatecli/doc.go:31-34`, the usage in `docs/dotnet-hub.md:318` and the refusal text in `tiers.go:471` still hold.
   - The new sentence on manual tiers disagrees with `--gate`: finding 1.
   - `gatecli/doc.go`, `# Card fixer`: the subject was added, covered.
3. **`toolchainFrames` and `toolchainCrash`**
   - Callers and downstream: `runFarmAttempt`, `markToolchainCrash`, `runFarm`, `judgeRepeatedCrash` and the report's `toolchain_crashes` all say "a Go toolchain program", so they stay true.
   - Docs: `docs/gate-farm.md` was updated. `farmdoc.go:135` and `runlog.go:144` give the compiler only as an example, so they stay true.
   - Test: `TestToolchainCrash` was extended with rows. Covered.
4. **`transfer_seconds` and `sent_dependencies` in `tier_runs`**
   - Writer: `runFarmAttempt`. Reader: `tierRunFiguresOf`. The report's help, `doc.go` and `TestGateReport` are updated.
   - `docs/gate-farm.md:1091-1092` names report figures only for skipped tests, so nothing there is stale.
   - The JSON keys are additive with `omitempty`. My search found no other consumer that asserts the row shape.
5. **`RunRecord.TransferSec` comment**
   - It matches `sendTree`, which times the dependency archives and the tree. Covered.
6. **Rule documents and commits**
   - `PATTERN-gate-slot` ("Gate fixer"), `PATTERN-one-job-text` and `PATTERN-code-conventions`: no entry text is made stale, and no PATTERN change is declared.
   - Commit messages: the `Root-Cause:` trailer names the defect the diff removes. No departure trailer is needed.

**Findings**

1. **NIT, consistency, `internal/gatecli/cli.go:100`**
   - Summary: the new help line "A manual tier runs only when --tier names it." is false for a `--gate` call whose key lists a manual tier. The replaced line spoke of manual tiers only within `--upto`; the new one stands as a general rule, right after the `--gate` lines.
   - Evidence: `listedTiers` in `internal/gatecli/tiers.go` returns `cfg.Gates[request.gate].Tiers` with no manual filter. `internal/gatecli/stepsdoc.go:127-128` says a manual tier's marked tests run when the key lists that tier or one covering it.
   - Fix: say "A manual tier runs only when --tier or the --gate key names it", or drop the line, since the `--upto` flag text already states the exclusion.
   - `internal/gatecli/doc.go:34` has the same imprecise wording from before this diff.

**Tool calls**

1. `farmdoc.go` lines 105-175 and a search for descriptions of `lym gate report`: the manifest had only one grep line of the former and nothing of the latter.
2. `runlog.go` crash fields, `strand.go` batch gate judging, and searches for manual-tier texts and users of the batch template: none were in context.
3. `only.go`, `tiers.go` (`listedTiers`), `stepsdoc.go` and the manual setting: needed to check the new help sentence against `--gate`.
4. `docs/gate-farm.md` lines 1078-1100, `implementer-spec.md` and the report-fields fragment: not in the manifest.
5. `batchGateCall`, `RenderBatchPrompt` and the gate defaults: needed to see which key the batch gate call uses.

I created no throwaway repository.
