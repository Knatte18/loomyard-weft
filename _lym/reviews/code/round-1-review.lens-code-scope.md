```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I mapped every change in the diff to the goal point it builds, and every goal point to the changes that build it.

**Goal points.** The answer key is the decision record alone: the board entry under `## Goal`. The record holds no `Added after Discussion` entries.
- **G1:** on a SessionStart with source `resume`, lym's injection repeats nothing the session already read. That means no order to reread the role or the note, and no skill-load line.
- **G2:** at most one short line says the session was resumed and what changed since, if anything, such as a new handoff note.
- **G3:** a start with source `startup`, `clear` or `compact` keeps today's injection.
- **G4:** find which part of the resume injection is lym's, change only that, and say which part lym cannot change.

**Changes in the diff, each with what it traces to:**
- **C1** — `resumeOrch` sets `spec.SkipSkillLoadTurn = true` (`internal/orchcli/start.go:958`). Traces to G1 (no skill-load line). The `SessionHeldError` retry reuses the same spec, so it is covered too.
- **C2** — the new stencil `orch-template-restart.md` is registered in `stencils.go`, gets the `restartStencilName` const and `RenderRestartPrompt` (`prompt.go`), and `resumeOrch` types it in place of `RenderReloadPrompt`. Traces to G1 (no reread order) and G2 (one short "resumed" line).
- **C3** — `RenderRoleFile` now returns `changed`, and `writeFilled` leaves a file alone when it already holds the filled text and reports whether it wrote. `relaunchStrand`, `launchOrch` and `resumeOrch` thread `roleChanged` through, and the stencil uses the `role_changed` marker. Traces to G2 ("what changed since, if anything").
- **C4** — call-site updates in `watcher.go:211`, `resumecontext.go:32` and `renderFile`. Forced by C3's new signature.
- **C5** — doc updates in `orchengine/doc.go` (start prompt order, continuing after a reboot) and in the `orchSpec`, `launchOrch` and `resumeOrch` comments in `start.go`. Forced by C1 and C2, which made the old text stale.
- **C6** — test changes in `start_test.go` and `prompt_test.go`, including the new rows and the new test. Forced by C1 to C3.
- **C7** — the change description's "What stays outside this repository" section. Traces to G4.

**Each goal point, with the changes that build it:**
- **G1:** C1 and C2. lym's own SessionStart hook already adds nothing on `resume`: `nonCompactionMatcher` (`claudeengine/settings.go:90-91`) only records the event, and `buildSettings`' doc says so (`settings.go:520-522`). So the lym-side injection on a resume was the typed pointer and the skill-load turn, and C1 and C2 replace both.
- **G2:** C2 and C3. The line names a role change only. It never names a new handoff note; `summary.md:40-41` argues a resumed session wrote its own notes, so a note is never news to it. The Goal's "such as" is an example, not a requirement, so this is not a scope gap.
- **G3:** built by leaving those paths alone. Fresh and last-handoff launches still take the skill-load turn, and `start_test.go` asserts `!SkipSkillLoadTurn` on both. The clear and compaction pointers (`ResumeContext`, `watcher.go:1257`, `watcher_compact.go:46`) still use the reload and resume stencils.
- **G4:** C7, which has one inaccurate attribution (finding below).

No change lacks a trace. `writeFilled`'s skip-unchanged also changes the other `renderFile` callers: files that already hold their text are no longer rewritten. That is a side effect of C3's shared helper with no visible cost, so I filed no scope finding for it.

**Findings**

1. **LOW · consistency · `_lym/landing/summary.md:28-31`**
   - **Summary:** G4 asks the change to say which part lym cannot change, and the description puts "the appended system prompt it rebuilds at each launch" among the things outside this repository. That is wrong: lym writes that file and puts it on the resume line itself.
   - **Evidence:** `internal/shuttleengine/claudeengine/doc.go:427-433` says the engine writes `append-system-prompt.txt` (deny notice, creel trust sentence, subagent passage, heddle standing passages), and that "the launch and the resume line both name" it. `claudeengine/command.go:370-371` (`buildLaunchCmd`) adds `--append-system-prompt-file` whether or not the launch is a resume.
   - **Fix:** move the appended system prompt out of the outside-the-repository list. Say instead that lym rebuilds it as system prompt on every launch: it replaces the old one rather than piling up in the context, so leaving it alone does not repeat context.

No tool calls made; my context already held everything this lens needed. I created no throwaway repository.
