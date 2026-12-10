```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I traced what each change in the diff forces outside its own lines.

**What each change touches, and whether the diff covers it**

- **`heddleengine.ReadLayers(boltDir)`, which lost its `operatorDir` parameter.** Callers: `heddlecli/verbs.go` (list and get), `orchprompt.go`, `overview.go` (`readBoltLayers`) and `render.go` (`Renderer.read`). All are updated. No caller outside the two heddle packages. Covered.
- **`NewRenderer` and `Renderer.OperatorDir` removed.** Callers: `cmd/lym/main.go:362` is updated. `cmd/lym/passagereader_test.go:33` and `heddlecli/cli_integration_test.go:859` already build `Renderer{}` with no operator field. Covered.
- **`operator.go` removed** (`OperatorDir`, `LoadOperator`, `SaveOperator`, `OperatorLockPath`).
  - The repo-wide grep finds no remaining reference.
  - `standalonestate.AbsoluteUserConfigDir` keeps other production callers (`hubgeom/areaboot.go`, `areaengine/area.go`, `machinename`, `areacli`, `cmd/lym/main.go:205`), so nothing is left dead.
  - Covered.
- **`LayerOperator`, `operatorHeading` and `Layers.Operator`/`OperatorWarning` removed.**
  - `render.go` `fileText` and the warning loop are updated.
  - `heddlecli` `layerWarnings` is updated.
  - No test or doc names them; grep finds no hit.
  - Covered.
- **`--layer operator` is gone from `set`/`remove`, and the refusal text changed.**
  - `layerFlagUsage`, `checkWriteLayer`, the set and remove help and examples, the `heddlecli/doc.go` verbs section and the cobra Long text are all updated.
  - No test asserts the old refusal text.
  - Every repository `.md` that mentions `--layer` belongs to `lym config`, not heddle.
  - Covered, except for the alignment defect in finding 1.
- **Area grant `operator-instructions` removed.** It was the only grant for `{lym_config}/heddle.json`, and nothing else reads that file now. Covered.
- **The `HEDDLE.md` and `ORCH.md` intro lines about the operator layer removed** (`overview.go`, `orchprompt.go`). The `targetviews.go` and `orchprompt.go` doc lines are updated too. Covered.
- **Rule documents:**
  - `placement-rules.md` §1 drops the operator layer, and §2 now allows `orch-prompt` as a shipped orch carrier.
  - `pattern/PATTERN-heddle-instructions.md` updates the Rule line, the layer bullets and the "decides its layer" bullet.
  - The `PATTERN.md` index line for the entry names no operator layer, so it needs no change.
  - The background's carrier bullet already lists "a heddle target, the orch role", which agrees with the edited §2.
  - Covered.
- **Docs and other text:**
  - `docs/overview.md` heddleengine line, `docs/reference/weaving-glossary.md` heddle row, `contracts/orchrole/role-findings.md` and `heddlecli/testmain_test.go` header are updated.
  - The `docs/overview.md:30` "three layers" is about other names, not heddle.
  - Covered.
- **New shipped entry `lym-orch-rules`** (`orch-prompt`, order 200):
  - `store_test.go` `ShippedEntriesArePinned` has a row for it, in render order before `lym-glossary` at 300. That holds the `glossaryOrder` comment, "after every entry of shipped.json", true.
  - The `render_test.go` orch passage and Show expectations are updated.
  - `cmd/lym/passagereader_test.go` checks only the `writer` role, so it is unaffected.
  - `internal/orchcli/rules.go` uses slug `repo-orch-rules`, so there is no slug collision.
  - `orchengine/doc.go:56` and the orch role's "A repository's own orch rules arrive appended" are still true, since they say nothing about shipped entries.
  - Covered.
- **New shipped entry `lym-quotes`** (`agents-file`, order 50): it has a `store_test.go` row. The render tests that use `claudeFileWant` and `shippedStore.Ordered()[0]` stay stable, because index 0 is still `lym-batching`. Covered.
- **Commit messages and departures:** the `Pattern-Departure:` trailer on 5db5d3324 names `PATTERN-heddle-instructions`. That entry's "A rule names no count, model or bound" forbids the Haiku bound, the trailer gives the operator decision as its reason, and the record's Added-after-Discussion entry rules the same. The trailer is valid and excuses only the Haiku line. The commit bodies match their diffs. Covered, apart from finding 2.

**Findings**

1. **LOW, consistency, `internal/heddlecli/verbs.go:233`.** In the `set` help, the `--layer lym` description now starts one column left of every other flag's description. The diff dropped a space when it removed the `--layer operator` lines. Evidence: `verbs.go:229-236`. `--when-tracks &lt;glob&gt;` plus 3 spaces puts the text at column 23; `--layer lym` plus 11 spaces puts it at column 22, while its continuation lines stay at column 25. The base had 12 spaces.
2. **NIT, consistency, commit 21c738790.** Its subject opens with `fix:`. It is the only commit in the repository's history with that prefix; the others, including the two other commits in this range, are plain imperative sentences. Evidence: `git log --format=%s` shows exactly one subject starting `fix:`.

Tool calls:
1. Grep for tests outside heddleengine that read the orch glossary, for repo `.md` files naming `--layer` or `heddle.json`, and for the `PATTERN.md` heddle index line. Context lacked external readers and the index line.
2. Grep heddle tests for the word operator, for `shippedStore` index use and for `claudeFileWant`, plus plugin and skill directories. Context lacked which tests depend on shipped entry positions.
3. Grep for external users of `Renderer`, `ReadLayers` and `orch-prompt` across Go files. Context lacked callers outside the two heddle packages.
4. Read `cmd/lym/passagereader_test.go` expectations and the orchcli and orchengine docs on orch rules. Context lacked whether those pin orch passages.
5. Grep tests for the old unknown-layer refusal text, and read the `orchprompt.go` intro. Context lacked the intro lines above the diff hunk.

I created no throwaway repositories.
