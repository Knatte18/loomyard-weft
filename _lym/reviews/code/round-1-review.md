---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/codexengine/codexengine.go:293
    summary: On Codex the cap is the token count at which compaction fires, so a capped session reaches the cap; the piecer's 100k cap does not keep a Codex piecer below 100k as the entry and the piecer's own comments claim
    fix: "In package codexengine, declare a named constant for the share of the cap at which Codex compacts, for example `autoCompactShareOfCap` with a doc comment saying Codex compacts at its limit, so the limit sits below the cap to keep the context under it. At codexengine.go:293 set `autoCompactTokens` to `spec.ContextCap * <share numerator> / <share denominator>` (for example nine tenths), leaving 0 at 0. Reword the `Prepare` doc line at codexengine.go:151 to say the launch line carries a compaction limit below the spec's context cap. In docs/overview.md, replace `Codex compacts at that token limit` in the added piecer lines with wording that Codex compacts at a limit below the cap. The `command_test.go` row builds `launchLine` directly and needs no change. Unverified: whether Codex's own compaction check, which runs between turns, can still let one turn carry the context past the lowered limit."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:729
    summary: The shuttle section documents each per-run launch option and each engine's launch-line settings but never names the new launch cap, how each engine realizes it, or Claude's refusal below 100k
    fix: "In docs/overview.md, after the `--advisor` sentence ending `and the codex engine refuses one.` (line 730), add a sentence: a launch spec's context cap bounds the session's context in tokens; the claude engine writes it as Claude Code's `autoCompactWindow` setting and refuses a cap below 100k, the smallest window Claude Code enforces, and the codex engine passes it as `model_auto_compact_token_limit` on the launch line. Keep it consistent with whatever value rule F1's fix leaves on the Codex side."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/shuttleengine/claudeengine/settings_test.go:905
    summary: TestPrepare_ContextCapReachesSettings is a narrow new test of the same shape as TestPrepare_AdvisorReachesSettings, a spec field run through Prepare and read back as one settings.json key, present or absent; one table test can hold both
    fix: "Fold TestPrepare_ContextCapReachesSettings into TestPrepare_AdvisorReachesSettings (settings_test.go:872): give its table `cap int` and `wantErr bool` columns beside `advisor`, add rows CapAtTheFloor (100000) and CapBelowTheFloor (99999, wantErr), set `ContextCap: tt.cap` on the spec, check the refusal text and the empty run directory for the wantErr row, and assert `autoCompactWindow` present with the cap or absent at 0 next to the `advisorModel` check. Rename the test to name both keys reaching settings.json, update its doc comment and its `//testtiming:keep` reason to cover `autoCompactWindow` too, and delete TestPrepare_ContextCapReachesSettings. Unverified that the folded test still fails once the floor check or the key write is broken; confirm by reading the merged assertions."
---

## Findings

### [MEDIUM] A Codex piecer's context reaches 100k instead of staying below it

**Location:** `internal/shuttleengine/codexengine/codexengine.go:293`, with `internal/shuttleengine/codexengine/command.go:126` and `internal/dobbyengine/piecer.go:46-48`.

**Issue:** The board entry asks for a launch cap that the piecer sets below 100k.
On Claude the piecer meets that ask.
The Claude Code binary (2.1.337) says auto-compact "summarizes the conversation as the context nears this size", and 100k is its floor ("Expected 'auto' or at least 100k tokens").
So `autoCompactWindow: 100000` compacts before the context reaches 100k, and the refusal of a smaller cap is right.
On Codex, `model_auto_compact_token_limit` is the token count at which compaction fires.
The diff passes the cap through unchanged, so a piecer whose `beam.piecer` names a Codex model compacts only once its context reaches 100k.
The diff's own `docs/overview.md` line says as much: "Codex compacts at that token limit".
That contradicts `Spec.ContextCap`'s contract at `spec.go:77-79`, "the provider compacts the session before its context grows past it".
It also contradicts the piecer's claims at `piecer.go:47` and `piecer.go:210` that the piecer stays under 100k whatever model `beam.piecer` names.
The code-scope lens raised the same defect against `piecer.go:48`.
It is merged here at the engine site: lowering the piecer constant below 100k would trip Claude's floor refusal.

### [LOW] The shuttle section of the overview leaves the launch cap out

**Location:** `docs/overview.md:729`

**Issue:** The overview's shuttle section names each per-run launch option, such as the `--advisor` line and the codex engine's refusal of it.
It also names each Codex launch-line setting, such as `project_doc_max_bytes` and `agents.max_concurrent_threads_per_session`.
The new `Spec.ContextCap` appears only in the piecer paragraph (`docs/overview.md:2192-2193`).
So a reader of the shuttle section learns neither that a launch can cap its context, nor how each engine realizes the cap, nor that Claude refuses a cap below 100k.

### [LOW] The new Claude cap test duplicates the advisor test's shape

**Location:** `internal/shuttleengine/claudeengine/settings_test.go:905`

**Issue:** `TestPrepare_ContextCapReachesSettings` and `TestPrepare_AdvisorReachesSettings` (`settings_test.go:872`) both run `Prepare` with one spec field set.
Both then read one key back from `settings.json`, present or absent.
The repository keeps few broad tests, and the floor-refusal row fits in the same table.
So the new behaviour belongs as rows of the existing test, not as a test of its own.

## Rejected

- code-correctness F2, a negative cap written as a negative `autoCompactWindow` through the attach path: no production path sets a negative cap. `PiecerSpec` passes a positive constant, and a started run's spec passed `Spec.validate`, which refuses a negative cap. Guarding an internal caller against a value no caller produces is defence against misuse the code's own guarantees rule out.
- Handler check, the Claude settings path for an uncapped spec: `omitempty` drops the key at 0, and every pre-existing `buildSettings` call passes 0. So `TestBuildSettings_MatchesGolden` holds the document byte-identical. No finding.
- Handler check, an operator's `CLAUDE_CODE_AUTO_COMPACT_WINDOW` overriding the settings key: the claude engine's scrub list strips every `CLAUDE_CODE_` variable from the reed server's environment (`claudeengine/scrub.go:10`), so the cap is not silently overridden that way. No finding.
- Handler check, merge danger: the diff adds an optional settings key and launch-line setting per run. It changes no record or board format another binary reads, no config meaning, deletes nothing and pushes nothing, so `two-way` holds. The blast radius `shuttle` covers the launch path, and the piecer's change rides that path. No finding.
- Handler check, tooling names: the new prose in `docs/overview.md` and `internal/dobbyengine/doc.go` names Claude Code, Codex and the piecer, the repository's own subjects, and names no tooling that wrote the change. No finding.
