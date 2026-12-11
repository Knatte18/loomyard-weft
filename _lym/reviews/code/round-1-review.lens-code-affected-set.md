```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's changes force outside the lines it touches, and which of those it left wrong.

**Per change, the set found:**

1. **Signatures** of `relaunchOrch`, `relaunchStrand`, `launchOrch` and `resumeOrch` now take a `launchNote` or a note.
   - Callers: `startOrch` (start.go:697), `renewOrchAccount` (start.go:770), `restartForWatcher` (watch.go:229), `relaunch(fresh)` (watch.go:307) and `TestRelaunchOrch_RestartsOverTheLiveLimitedStrand` (start_test.go:879). All covered.
   - `remotecontrol_test.go` reaches these only through the harness, not the signatures. Covered.
2. **`relaunchAfterExit(asked, slug)`**: new parameter, and it now passes fresh=false with a note marked onResume.
   - Callers: the `exited` closure (watch.go:311-317) and the new test (start_test.go:932). Covered.
   - Its doc comment (watch.go:192-196) is updated. Covered.
3. **What exit relaunch does: it resumes now, where it used to launch fresh.**
   - Docs that describe it: orchengine/doc.go "A session ended in its pane", restart.go header and the `OrchRestart.Exited` field comment, and the orchcli/doc.go watcher section. All updated.
   - `RenderExitRelaunchNote` doc (prompt.go:345) and the `OrchTemplateExitRelaunch` embed comment (stencils.go:555) say "launch prompt" generically. Still true.
   - The stencil header (orch-template-exit-relaunch.md:1) says "adds to the launch prompt". Still true.
   - beamcli help (cli.go:347) covers `beam start`, not the watcher. Not affected.
   - No `docs/`, PATTERN.md or `pattern/` text describes the exit relaunch.
4. **Exit-relaunch stencil wording**: the "from your last handoff" phrase is dropped.
   - prompt_test.go:228-263 asserts only the beam-stop span and the one-line render. Covered.
   - The joined resume prompt ("Your session was resumed after a restart … continue the work you were doing." followed by "Your session was ended from its pane, and lym relaunched you. In your first reply, tell the operator…") reads as two compatible instructions. The rule the stencil carried, telling the operator how to end the beam and the hub, is kept.
   - Multi-line prompts already reach `StartSession` through `WithPresence` and the fresh path's join, so the "\n\n" join on a resume adds no new shape.
5. **File-length ratchet**: start.go is 1041 lines, matching the lowered entry in `cmd/lym/filelength_test.go`. Covered under PATTERN-file-length.
6. **New `launchnote.go`**:
   - It has a file header and doc comments.
   - `forResume` and `joinNote` are called from production code, so PATTERN-test-only-code holds.
   - The struct fields carry their comments above the line, not at the end of it.
   - Covered.
7. **Commit 380982a1e moves the slug read into the `exited` closure.**
   - Before this range, a failed slug read inside the old `relaunchAfterExit` returned `(asked, err)` to the watcher, which ended with "relaunch after the session ended failed".
   - The closure keeps that exactly. Commit 7eef36fca's intermediate version had failed the whole watch command at its start instead, and 380982a1e reverts that.
   - The change description was not updated to match (finding 1).
8. **Declared PATTERN changes**: the directive declares none. Nothing to land.
9. **Commit messages**:
   - 7eef36fca carries a `Root-Cause:` trailer naming the fresh=true pass and the fresh-only note join, both of which the diff removes.
   - 380982a1e needs no trailer.
   - No repository rule on the form of a commit subject was found in CLAUDE.md or PATTERN.md.
   - No `Pattern-Departure:` or `Loosened-Check:` trailer is present, and none is needed: the one changed test only adapts the call to the new type.

**Findings:**

1. **MEDIUM**, class `consistency`, location `_lym/landing/summary.md` (Changes, the `watch.go` bullet).
   - Summary: the change description claims that "The watcher resolves the beam slug once, at its start, and passes it in", but commit 380982a1e moved the slug read into the `exited` closure, so it is read at each relaunch.
   - Evidence: summary.md:17 against watch.go:310-317 and `git show 380982a1e`.
   - Fix: rewrite the bullet to say the slug is read when an exited orch is relaunched, so a watcher that finds another one running reads no worktree list.

No other member of the affected set is left wrong.

**Tool calls:**
- A grep across docs, contracts, internal, cmd, PATTERN.md and `pattern/` for exit-relaunch descriptions, to find docs, stencils and help the manifest did not hold.
- A read of the stencil header, line counts of start.go and watch.go, and a search for commit rules, to check the stencil comment, the ratchet value and the commit-message rules.
- A read of `WithPresence`, to confirm that multi-line prompts already reach the starter.

I created no throwaway repositories.
