```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change, I listed what calls, reads, asserts or describes it, and whether the diff covers it.

**Per change: the affected set and whether it is covered**

- **`PassageReader` signature gains `anchor`** (`internal/shuttleengine/passages.go`).
  - Callers: `StandingPassages` in claudeengine `claudeengine.go:371` and codexengine `codexengine.go:203`, and the `heddlePassageReader` install in `cmd/lym/main.go`.
  - Test stand-ins: claudeengine `manifest_test.go` and `prepare_test.go`, codexengine `manifest_test.go` and `prepare_test.go`, shuttleparity `seats_test.go`.
  - Docs: claudeengine `doc.go:491` and `pattern/PATTERN-engine-parity.md:12` name no signature.
  - Covered.
- **`readHeddleStanding` becomes `heddlePassageReader`** (cmd/lym).
  - The one caller, `main.go`, and `passagereader_test.go` are updated.
  - The test is still named `TestReadHeddleStanding`, but the name describes the behaviour, not the symbol.
  - Covered.
- **`Renderer.Passages` and `FileEntries` gain `anchor`.**
  - Production caller: `cmd/lym/passagereader.go`. Tests: `render_test.go`, every call updated.
  - Covered.
- **`ReadLayers` gains `operatorDir`.**
  - Callers: `overview.go:85`, `render.go:211`, `verbs.go:164` and `verbs.go:200`.
  - Covered.
- **`Renderer.OperatorDir` and `NewRenderer`.**
  - Production Renderer and Seam values are built only in `cmd/lym/main.go`, and in heddlecli through `wire`.
  - `heddlecli.ChangeStore`, which `lym orch rules` uses (`cli.go:158`), goes through `wire` and renders no worktree.
  - Zero `Seam{}` values appear only in tests: `fabriccli/worktreeseam_integration_test.go`, `hubreconcile/testmain_integration_test.go` and heddleengine's `seam_integration_test.go`.
  - Covered.
- **`Entry` gains the `when` key** (`store.go`), and the replayer field table gains `when`.
  - Readers: `list` and `get` through `entryView`, and the overview's `conditionNote`.
  - Tests: `store_test.go`'s unknown-key fixture and the CLI integration test.
  - Covered.
- **Shipped `lym-notebooks` gains a condition.**
  - `store_test.go:194` checks only the slug, target and heading, which still hold.
  - `render_test.go`'s `fileTargetWant` skips entries that carry a condition.
  - `heddleengine/doc.go:21` names the condition.
  - Covered.
- **`refuseShipped` and `checkWriteLayer` message text.**
  - No test or doc asserts the old texts: a grep for "no repository entry can be created" and for the old way-forward found none.
  - Covered.
- **Help (`Long`) text of the heddle group, `set`, `remove` and `list`.**
  - `docs/overview.md` is the only doc that quotes `heddle set`, and it is updated.
  - Covered.
- **The heddle layer set: description of heddle's layers.**
  - Covered: `heddleengine/doc.go`, `heddlecli/doc.go`, `docs/overview.md`, `PATTERN.md` and `pattern/PATTERN-heddle-instructions.md`.
  - Not covered: `docs/reference/weaving-glossary.md:49` (see the finding below).
- **`fabricengine.TracksMatching`, which is new.**
  - Its comment and name are generic and name no heddle file.
  - That fits `PATTERN-heddle-instructions` ("fabric names no heddle file") and `PATTERN-fabric-boundary`.
  - Covered.
- **Operator file and lock in the per-user config dir.**
  - `PATTERN-lym-files`:
    - Its `lymdirs`-only naming covers `_lym`, `.lym` and the state-dir subdirectories; this file sits in the config dir.
    - Its tracked-file lock rule covers tracked files only, and this file is untracked.
    - Its temp-root rule forbids creating temp files directly under `os.TempDir()`. heddlecli's `testmain_test.go` only names a path there and never creates it.
  - Covered; no violation.
- **Commit messages and departures.**
  - No commit in the range carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed.
- **Declared PATTERN changes.**
  - The directive declares none, so there is nothing to check.
- **Stencil wording.**
  - No stencil changed. The stencils and orch-role text that mention heddle (`contracts/orchrole/orch-role.md:5`, `role-findings.md:30`) stay correct.

**Findings**

1. **LOW, consistency** — `docs/reference/weaving-glossary.md:49`
   - The glossary's `heddle` row still says the module delivers text "from two layers: the entries lym ships in its binary and the repository's own `heddle.json`". It leaves out the operator layer this diff adds.
   - The diff updated `docs/overview.md`'s module line but not this doc, which describes the same module.
   - Fix: name the operator's `heddle.json` in the per-user lym config directory as a third layer.
   - Evidence: grep hit at `docs/reference/weaving-glossary.md:49`.

I created no throwaway repositories.

Tool calls:
1. Grep for stale layer wording, `readHeddleStanding`, `PassageReader` in docs, and heddle docs and skills: the manifest held no repo-wide doc search.
2. Grep of the glossary, skills and stencils mentioning heddle, `lym-notebooks` references and `list` output docs: these consumers were outside the manifest.
3. Read of the `store_test.go` shipped-row table and the stencil heddle mentions: to check whether the `lym-notebooks` change breaks an assertion.
4. Grep for consumers of the changed messages, `orch rules`' heddle path, and CLI reference docs: these callers were outside the manifest.
5. Read of `heddlecli.ChangeStore`: to check that `lym orch rules`' write path goes through `wire` and sets the operator dir.
6. Grep of the shuttle doc.go files and the engine-parity and provider-seam patterns for the passage reader's signature: they were not in the manifest.
