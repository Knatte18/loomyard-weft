```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes with one concrete input.

**Per function / branch**

- `writeIncludesInPlace`, top stencil at levels 2: it includes F1, F1 includes F2, and F2 includes an engine block. All three are written in place and the leading comments of F1 and F2 are dropped. Correct; the row `FragmentIncludesOneMoreFragment` pins it.
- `writeIncludesInPlace`, a plain include met at levels 0: the stencil `toodeep` with the chain outerdeep → middle → inner. It is refused, naming `middle` and `inner`. Correct.
- `writeIncludesInPlace`, an engine block met at levels 0: the call `readInclude(levels -1)` takes the engine-block branch, which never reads levels. Correct.
- Cycle, A includes A: the chain is levels 2 → 1 → 0, then refused as past the depth. It stops and returns an error. Correct, though the message speaks of depth rather than a cycle.
- `readInclude`, missing fragment two levels down: the error names the direct includer and wraps `os.ErrNotExist` with `%w`. The outer levels pass `readErr` up without wrapping it again. Correct.
- `readInclude`, a read error other than not-exist: passed up unchanged. Correct.
- `ReadSet`, a fragment carrying its own fragment: `readInclude(levels 1)` gives the same depth as `ReadForEngine`. The returned block keeps that fragment's header, as before. Correct.
- `ReadSet`, missing fragment: now wrapped with the includer's name, as the summary says. Correct.
- Post-expansion check, an engine block left unresolved inside a fragment: it runs on each level's `expanded` text and refuses the block. Correct.
- `ReadRubric` for engine "e", a fragment carrying `{{.specs_dir}}` and an engine block: expanded, then the banner is stripped, then the markers are filled. Correct; the new row pins it.
- `RenderSeedPrompt`, `RenderJudgePrompt`, `RenderVerifyPrompt`, `renderParentReviewBlock`: the engine comes from `Shuttle.EngineName` of the seed or judge choice. That is the same engine the spawn uses. Correct.
- `renderEscalation`, `renderDecisionDetail` with `parentTextEngine` "": no shipped bouncer stencil holds a template action, so the bytes are unchanged and so is the failure path. Correct. See finding 1 for the latent refusal.
- `shedarbiter.Prompt` and `editScope` with the engine of the prompt: the arbiter stencils hold no template action, so the output is unchanged. Correct.
- `BurlerReviewProducer.Call`, empty Review list: `Pick` returns the zero choice. `seatEngine` then gives `env.DefaultEngine`, which is the non-empty `shuttle.engine` that `LoadConfig` enforces. That is the same default the runner launches on. Correct.
- `BurlerReviewProducer.Call` at round 3 with a single-entry list: `Pick` clamps to the last entry, which matches `opts.Review` at `burlerreview.go:257`. Correct.
- `burlerReviewEntry` build-time read: it uses `Pick(1)`, the first round's engine. Every Call replaces it. Correct.
- `seatEngine` with an empty Engine and an empty `DefaultEngine` (the envkit or battencli Env): it returns "". A rubric with no engine block reads fine; one with an engine block is refused with an error. No silent wrong result. Correct.

**Findings**

1. LOW, design — `internal/shedadapters/escalation.go:262`, with the refusal at `internal/stencilstore/engineblock.go:164`.
   A text for the parent is read for the hard-coded empty `parentTextEngine`. If such a text gains an engine block, the refusal's way forward says to name the seat's engine in its model spec or to set `shuttle.engine`. Neither change helps, because the Bouncer passes "" whatever is configured, so the refusal misreports its fix. No shipped escalation stencil carries an engine block today, so the case is latent.

Out of my lens, one sentence: `contracts/stencils/rubric_test.go` checks the marker allowlist with `TopLevelMarkers(tt.def)` on the raw rubric, so markers inside an included fragment are not checked.

Tool calls:
- `internal/shuttleengine/config.go` 212–232 and the `wiring.go` `shuttleCfg` lines: to confirm that `shuttle.engine` cannot be empty, so `seatEngine`'s fallback matches the runner's default engine. The manifest did not cover how the default is resolved.

No throwaway repositories created.
