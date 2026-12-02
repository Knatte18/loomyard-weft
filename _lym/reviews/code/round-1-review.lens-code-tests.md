```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each behaviour the diff adds or changes, I looked for the test row that fails if it breaks.

**Per behaviour, the test that pins it**
1. The codex-file render no longer carries `CLAUDE.md`, whether it stands alone or beside `AGENTS.md`. Pinned by `TestRender/CodexFileOpensWithRootAgentsAndNeverCarriesClaudeMd`, rows `ClaudeMdAlone` and `BothFiles` (internal/heddleengine/render_test.go:399-400 in the new file). `codexFileWant("", …)` leaves out any opening text (render_test.go:91-95), so a re-added `CLAUDE.md` would fail the exact-equality check.
2. The codex-file render still opens with `AGENTS.md`, or with nothing when neither file exists. Pinned by rows `RootAgents` and `NeitherFile` in the same test. `show codex-file` with an `AGENTS.md` is also pinned, by internal/heddlecli/cli_integration_test.go:778-780.
3. `lym heddle show` returns the same text, since `Show` and the render share `fileText`. Only the render rows pin the `CLAUDE.md` exclusion. No show row has a `CLAUDE.md` present, but the shared code path makes a separate row redundant. No finding.
4. `CLAUDE.md` is gone from the codex-file target's re-render paths. Pinned by `TestSeam`, rows `ClaudeMd` and `AnchoredClaudeMd`, whose codex expectation changed to false (seam_test.go:118-119 new).
5. The import-driven re-render and the import record are deleted. Removing them takes their behaviour away, so no test is needed. The removed tests (`CodexFileRecordsItsImports`, `TookInRendersTheCodexFileOnAChangedImport`, `RenderRecordsTheImportsInsideTheWorktreeRoot`) asserted only the deleted behaviour. No other behaviour lost coverage with them, so I found no loosened check.
6. `RenderRequest.Root` is removed. The compiler enforces this, so no test is needed.
7. codexengine never points a session to the `CLAUDE.md` beside a heddle-rendered override. The behaviour did not change, and existing rows still pin it: `ClaudeFileBesideAHeddleRenderedOverrideIsNotNamed` and `ClaudeFileWithAnImportBesideAHeddleRenderedOverrideIsNotNamed` (instructionfiles_test.go:84-89, 110-115).
8. A Codex session in a heddle-rendered worktree now gets no `CLAUDE.md` at all, as its launch manifest records it. No test pins this, and the existing row asserts the opposite: see the finding below.
9. The help text in verbs.go and the doc comments are static prose, so they are exempt.

**Findings**
- **MEDIUM**, class `design`. Location: internal/shuttleengine/codexengine/manifest_test.go:111 (`TestPrepare_WritesTheManifest/AutonomousSpecWithSkills`).
  - This row writes a heddle-marked `AGENTS.override.md` beside the checkout's `CLAUDE.md` and still expects `CLAUDE.md` to be listed with `DeliveryNative`.
  - Codex reads only the first file in `codexReadOrder` (instructionfiles.go:37), so with the override present it never reads `CLAUDE.md` itself. Before this diff the render copied `CLAUDE.md` in; after it, the file is not delivered anywhere.
  - So the row pins a manifest claim the diff made false (manifest.go:337, `claudeFileCandidate`). No row checks that the manifest lists this `CLAUDE.md` as not delivered (`DeliveryOmitted` with a reason), which is what the decision now asks for.
  - Evidence: manifest_test.go:111, manifest.go:311-338, instructionfiles.go:37 and 119-120.

**Tool calls**
- One Bash grep of `codexFileWant`/`fileTargetWant` in render_test.go and of codex-file show tests in the heddlecli tests. My context did not have the helper's body, which I needed to confirm that an empty opening adds no text.

I created no throwaway repositories.
