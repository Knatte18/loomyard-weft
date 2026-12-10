```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, which traces each change in the diff to the board entry's goal points.

**Decisions** (the record holds no `Added after Discussion` entries, and its other sections are empty):
- G1: `ORCH.md` stays the orch's system prompt, as `orch-prompt-in-bolt` builds it.
- G2: one file for what a worktree's `CLAUDE.local.md` and `AGENTS.override.md` receive.
- G3: one file for the board-policy skill as rendered, with lym's text and the hub's rules.
- G4: one file for the Claude settings entries.
- G5: `HEDDLE.md` becomes a short index naming each file and the heddle entries that feed it, by slug, layer and order.
- G6: each file is rendered again whenever its sources change, as `HEDDLE.md` is now.
- The operator decision (promote the note and release it) asks for no code.

**Per change:**
- `AGENT-FILES.md` view (`targetviews.go:48-54`, `placesBody`) → G2.
- `BOARD-POLICY.md` view (`targetviews.go:68-74`, `boardPolicyBody`) → G3. `fileText` emits lym's shipped heading and text, then the repository heading and the hub's rules.
- `CLAUDE-SETTINGS.md` view (`targetviews.go:75-82`) → G4.
- `ORCH.md` as a view row with `RenderOrchPrompt` unchanged → G1. Its intro pointer moving to `SessionPromptsFileName` (`orchprompt.go:24`) is forced by the `SESSION-PROMPTS.md` change below.
- `overviewText` rewritten as an index (`overview.go:119-148`) → G5. The rows carry order, source (repo, lym, lym overridden, derived: the layer) and slug.
- `BoltFile` and `BoltFiles` (`targetviews.go:84-104`), plus the writers that now loop over them (`heddlecli` `saveLocked`, `Replayer.Apply` and `Claims`, `hubreconcile` `renderHeddleFiles` and its snapshot) → G6.
- `SESSION-PROMPTS.md` view (`targetviews.go:55-61`) → traced to the idea's lead rule ("Render one file per thing a reader looks for"), not one of the four listed files. G5 makes `HEDDLE.md` an index that renders no entry bodies. Without this file, the bodies of entries aimed at `claude-prompt`, `codex-prompt` and `agents-prompt`, which the old `HEDDLE.md` showed, would appear in no file. The board entry's "What was seen" list also leaves those targets out, so the four-item list is not exhaustive by intent. No finding.
- `claudePromptTarget` and `codexPromptTarget` constants (`target.go:59-62`) → forced by the `SESSION-PROMPTS.md` view, which names those targets; `PATTERN-code-conventions` requires named constants.
- `readBoltLayers` extraction, `warningNotes` helper, `tableTargets`, and the `shown` parameter on `overviewPlaces` and `reachedTableRows` → forced by the views sharing the overview's rendering.
- Comments and docs (`cmd/lym/main.go:363`, `docs/overview.md:378`, `heddlecli` `cli.go`, `doc.go` and `verbs.go`, `heddleengine/doc.go`, `replayer.go` and `walk.go` comments, `pattern/PATTERN-heddle-instructions.md:47-55`) → forced by G5 and G6 making the two-file wording stale.
- Tests (`overview_test.go`, `replayer_test.go`, `cli_integration_test.go`, `boltreplay_integration_test.go`, `ensure_integration_test.go`) → forced by G2–G6.

**Per decision:**
- G1: the `ORCH.md` view row and the intro pointer.
- G2: the `AGENT-FILES.md` view.
- G3: the `BOARD-POLICY.md` view.
- G4: the `CLAUDE-SETTINGS.md` view.
- G5: the `overviewText` index.
- G6: `BoltFiles` and the three writers.

Each file has the same render triggers `HEDDLE.md` has: heddle writes, Bolt replay, and the reconcile once per build. Derived and override inputs are covered exactly as before.

**Findings:** none. Every change traces to a goal point or is forced by a traced change. No goal point is left unbuilt. The commit has no `Pattern-Departure:` trailer, and none is needed.

**Tool calls:** none made. The inherited context already held the record, the board entry, the commit message and the full diff.

**Throwaway repositories created:** none.
