```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, which traces the diff's changes to the board entry's goal points.

**Decisions.** These are the board entry's goal points under `## Goal`. The record has no `Added after Discussion` entries.
- **G1**: render the orch's whole system prompt, as an orch session of the hub would get it, into one file beside `HEDDLE.md` in the Bolt checkout (`ORCH.md`).
- **G2**: the file holds the role, the glossary and every `orch-prompt` entry, in the order the orch gets them. Each part has a heading naming its source, and a list gives each `role-*.md` side file with its event.
- **G3**: re-render at every heddle render and when a new lym is installed.
- **G4**: Bolt's sync commits the file as it commits `HEDDLE.md`.
- **G5**: the file is read-only, and its header says how each part is changed (`lym heddle set` for entries, a task on lym for the role).

**Per change**
- **C1**, `internal/heddleengine/orchprompt.go` (`OrchPromptFileName`, the intro, `OrchRole`/`OrchSideFile`, the reader seam, `RenderOrchPrompt`, `orchPromptText`): traces to G1, G2 and G5.
- **C2**, `cmd/lym/orchrolereader.go` and the `InstallOrchRoleReader` call in `cmd/lym/main.go`: forced by C1's reader seam (G1, G2).
- **C3**, `internal/orchengine/prompt.go` (`HubRole`, `listedSideFiles`, `SideFile`, `everyRequest`, the `roleValues` extraction) plus its `doc.go` lines: traces to G2 (the role text and the side files with their events). The `roleValues` extraction is forced by sharing it with `HubRole`.
- **C4**, `internal/heddlecli/verbs.go` `saveLocked` calling `RenderOrchPrompt`: traces to G3 (heddle write) and G4 (the pusher stages the dirty Bolt tree, as for `HEDDLE.md`).
- **C5**, `internal/heddleengine/replayer.go` (`Claims` takes `ORCH.md`; `Apply` re-renders and counts it toward `Empty`): traces to G3 and G4. It is forced so a replayed commit's copy never conflicts, the same handling `HEDDLE.md` gets.
- **C6**, `internal/hubreconcile/walk.go` (`renderHeddleFiles`, snapshot and restore of `ORCH.md`): traces to G3 ("when a new lym is installed").
- **C7**, `writeChanged` extracted from `RenderOverview` in `overview.go`: forced by C1 sharing the compare-and-write.
- **C8**, help and doc text (`heddlecli/cli.go`, `heddlecli/verbs.go` remove Long and `storeFile` comment, `heddlecli/doc.go`, `heddleengine/doc.go`, `replayer.go` comments, `main.go` comment, `docs/overview.md`, `pattern/PATTERN-heddle-instructions.md`): forced, since C1, C4, C5 and C6 made these stale.
- **C9**, the allowlist rows in `contracts/stencils/engineterms_test.go`: forced by C1's "system prompt" wording.
- **C10**, `TestRenderOrchPrompt` and `TestHubRole_ListsEverySideFileWithItsEvent`: forced tests of C1 and C3.
- Unrequested scope: none.

**Per decision**
- **G1**: C1, C2, C4. Built only in part; see finding 1.
- **G2**: C1 and C3. The order is system-prompt entries first, then the role its first message points to, then the side-file table. That matches what a session gets: the system prompt at launch, the role through the first message's pointer.
- **G3**: C4 (heddle write), C5 (replay), C6 (new build's reconcile walk). "Every heddle render" is read as every `HEDDLE.md` render, which these three points match.
- **G4**: C4 and C5. Commits go through the same dirty-tree stage as `HEDDLE.md`; no file allowlist names `HEDDLE.md` (`recordsgit.go` `commitWeftAt` runs `StageAllAndCommit`).
- **G5**: C1 (`orchPromptIntro`, the role section's "Shipped with lym; change it through a task on lym.").

**Findings**

1. **MEDIUM, scope.** Location: `internal/heddleengine/orchprompt.go` `orchPromptText`, at the `reachesFileTarget(OrchPromptTarget, …)` filter.
   - Summary: G1 asks for the orch's *whole* system prompt as an orch session would get it, but `ORCH.md` shows only the `orch-prompt` entries. A repository entry aimed at `agents-prompt` or `claude-prompt` also reaches an orch Claude session's system prompt, and it is left out. The intro only points the reader to `HEDDLE.md` for those entries.
   - Evidence:
     - `internal/heddleengine/target.go:101-104`: the `claude-prompt` target applies to every Claude session, and `agents-prompt` renders into `claude-prompt` and `codex-prompt`.
     - `internal/heddleengine/target.go:184-198`: `promptTargetsFor` gives an orch session all three.
     - `orchprompt.go:115-118` filters to `OrchPromptTarget` alone.
     - `orchprompt.go` intro line 45: "The system prompt also carries the entries `HEDDLE.md` shows…".
     - `_lym/landing/summary.md:45`, design decision "only the `orch-prompt` entries, as the change asked", reads G2's list as the whole scope.
   - Fix: either list in a further section every entry that reaches an orch session on the hub's orch engine (`promptTargetsFor(engine, orch)` order), or defer to the parent for a ruling that G2's list bounds G1.
   - Note: G2 enumerates the contents explicitly, so the entry is ambiguous here.

Tool calls:
1. Read `internal/heddleengine/target.go` lines 85–125 and grepped `shipped.go` for `Targets:`. My context lacked the prompt target table, which decides which entries reach an orch session's system prompt beyond `orch-prompt`.

No throwaway repositories created.
