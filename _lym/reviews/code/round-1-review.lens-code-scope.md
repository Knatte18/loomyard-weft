```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the operator's goal points and checked which goal points no change builds.

**Decisions** (goal points from `_lym/discussion/decision-record.md` under `## Goal`; the record has no `Added after Discussion` entries):

- **G1** — lym formats a run's changed files in every supported language, with no agent turn.
- **G2** — formatters only, never linters or lint fixes.
- **G3** — formatting is a step of its own where a row ends, before the row's gate and before the row's commit.
- **G4** — an agent's own `lym gate test` call does not format.
- **G5** — only the files the worktree changed are rewritten.
- **G6** — formatting never fails the gate, and the gate never checks formatting.
- **G7** — a tree that differs from a green tree only by formatting keeps that green result, with no tier run again.
- **F1–F4** — the formatters: ruff (Python), gofmt with no goimports (Go), prettier or biome from `package.json` (TypeScript), `dotnet format whitespace` (C#).
- **E1** — each tool comes from the worktree's own environment and is never downloaded.
- **E2** — a missing tool skips its language and says so in the row's output.
- **E3** — the repository's own config decides the style.
- **L1–L3** — left to the run: where the step hooks in, which calls skip it, and whether the edit directive still names `lym loom fmt`.

**Changes, each mapped to a decision:**

- **C1** — `langtable` gains the formatter kinds; `languages.yaml` and `langtable_test` change with them → G1, F1–F4.
- **C2** — `sourceformat` `Format`, the formatter registry, `nodepackage.go` and `registry_test` → G1, G2, F1–F4, E1, E2 (only as notes), E3.
- **C3** — `sourceformat.Step` and the formatted-trees record, with their tests → G3, G5, G7.
- **C4** — `loomshed.WithFormatStep`, `shedrecipe` `Env.FormatStep` and `entries_gate`, `loomcli.formatStepOf` and the wiring → G3, G4, L1, L2.
- **C5** — `gatecli` `formattedCarries`, `openGreen`, the gatecli doc and `green_test` → G7.
- **C6** — the `lym loom fmt` verb, its help text, `loomcli/doc.go` and `fmtverb_test` → forced by C2 moving the registry.
- **C7** — deleting `gofmt_test.go`, the `testkit/doc.go` lines, and the edit-directive line in both stencils and in `editdirective/doc.go` → G6 ("the gate never checks formatting") and L3. The commit carries a `Loosened-Check` trailer.
- **C8** — `docs/languages.md`, `docs/overview.md` and `PATTERN-language-table.md` → forced by C1, C2 and C4.
- **C9** — the `literalscan` exemption → forced by C2's `nodepackage.go`.
- **C10** — the `wiring.go` `WebsterRecord` closure collapsed to one line, and the `filelength` ratchet 1667→1666 → forced by `PATTERN-file-length`: the added `FormatStep` line may not grow the file past its ratchet entry.

No change traces to no decision.

**Decisions, each mapped to the changes that build it:**

- **G1** → C1, C2, C3, C4, but not for every recipe (finding 1).
- **G2** → C2.
- **G3** → C3, C4 (finding 1).
- **G4** → C4.
- **G5** → C3.
- **G6** → C2, C4, C7.
- **G7** → C3, C5, with Finalize left out (finding 2).
- **F1** → C1, C2.
- **F2** → C2.
- **F3** → C1, C2.
- **F4** → C1, C2.
- **E1** → C2, with `dotnet` taken from PATH (finding 4).
- **E2** → C2, C3, but only built as far as the log (finding 3).
- **E3** → C2.
- **L1–L3** → C4, C7.

**Findings:**

1. **BLOCKING · scope · `internal/shedrecipe/entries_gate.go:307`** — In the arras and sampler recipes, the build row ends without a formatting step, so a run whose code review approves at once never formats anything (G1, G3).
   - The step wraps only the shedrecipe `verify` gate.
   - arras `Weave` ends with Webster's own verify gate, which is not wrapped (`contracts/recipes/arras-recipe.yaml:365-376`). sampler `Sampler-Session` has no gate (`contracts/recipes/sampler-recipe.yaml:104-107`).
   - In both recipes the only wrapped gate is on `Code-Burler-Fix`. `Code-Bouncer`'s `on_done` goes to `Drift-Recheck` (`arras-recipe.yaml:403`), so a clean approval never reaches `Code-Burler-Fix`.
   - With `gofmt_test.go` deleted, unformatted Go can now land through arras.
   - The landing summary's claim that "the row's own verify gate already formats the branch" holds only for darn and hardener.

2. **MEDIUM · scope · `internal/gatecli/green.go:450`** — G7 is built only partly: Finalize's gate key does not take a carried pass, so Finalize runs every tier again on a tree that formatting alone changed.
   - Carried copies set `RanOnTree=false`, and `covered(..., exactTree)` skips them (`green.go:302`).
   - `recordPass` records only the invocations that ran, never the carried ones (`green.go:655-663`). So a format commit's tree never gains a pass marked as run on it.
   - The goal says "keeps that green result, with no tier run again", and makes no exception for the landing gate.

3. **MEDIUM · scope · `internal/loomcli/fmtverb.go:71-74`** — E2 is built only partly: a skipped language is never reported in the row's output.
   - `formatStepOf` throws the `Report` away (`_, err := step.Run(...)`).
   - `Step.Run` sends its notes only to `logger.Warn` (`internal/sourceformat/step.go:731-733`).
   - Nothing reaches the gate's result, its findings or the row's step output.

4. **LOW · decision · `internal/sourceformat/format.go:271-276`** — E1 says each tool comes from the worktree's own environment, but `dotnet` is looked up on PATH with `exec.LookPath`.
   - The goal's example ("such as `.venv` … or `node_modules`") and its ban on downloads may allow a system SDK.
   - The parent should rule on whether PATH counts as the worktree's environment.

Tool calls:
1. `arras-recipe.yaml` lines 449–460 and its `on_done` edges, to see whether `Code-Burler-Fix` runs when `Code-Bouncer` approves. My context held the recipe's row list but not the Bouncer and Review edges.

No throwaway repositories were created.
