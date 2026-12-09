```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's changes force outside the lines it touches.

**Per change, the set found:**

1. **`internal/agentconfig/template.yaml`: triage, board-tidy and raddle get `board-policy`.**
   - Readers of the role lists are the parity fixtures `seats_test.go:283` and `producers_test.go:675`. They are covered by the `addSkills` change.
   - `tidy_test.go:498` and `raddletable_test.go:74` assert that the spec carries no skills of its own. Role skills come from config, so they are unaffected.
   - `claudeengine/scope.go:97` turns `board-policy` off unless preloaded. With the skill now preloaded, it is on for these roles, as intended.
   - Heddle renders the skill into every worktree (`heddleengine/shipped.go:69`, `target.go:100`). Covered.
   - Rule docs: `placement-rules.md:23` is now satisfied, and `pattern/PATTERN-heddle-instructions.md:45,62` stays correct.
   - **Not covered:** `docs/overview.md:564-565` still lists the sessions that follow `board-policy` as only the orch and the prime's board agent.
2. **`contracts/orchrole/role-triage.md`: retired name fixed.** A grep for `ly:board-policy` leaves only these:
   - the retired-name handling: `agentconfig/reinterpret.go:21`, `reinterpret_test.go`, `reedengine/reinterpret_test.go`;
   - test fixtures that pass arbitrary skill strings: `claudeengine/command_test.go:577`, `shuttlecli/cli_test.go:981`;
   - research reports.

   No live prompt, stencil or doc still names it. Covered.
3. **`darn-template-write.md:100` and `loom-template-plan.md:68`: the `depends_on` rule.**
   - `lym board set-deps` exists, works on a note (`boardcli/cli.go:1283`), and is not refused to run agents. Only serve and open are refused (`serveopen.go:46`).
   - The wording agrees with `board-policy.md` ("A note waiting for another entry … names it in `depends_on`").
   - The two stencils' lines agree with each other.
   - **Not covered:** in darn, the new sentence sits between the run-lock and no-promote rules and the line "When the board entry or the decision record asks for such a step", which refers back to them. "such a step" now follows the `depends_on` sentence and reads as pointing at it. The loom line ends its paragraph and has no such problem.
4. **`internal/shuttleparity/seats_test.go` `addSkills`: a bare name becomes a project skill.**
   - Codex looks for it at `projectSkillPath`, from the anchor up to `.git` (`codexengine/skillload.go:175-197`).
   - Claude scans `workDir` up to `repoRoot` (`claudeengine/usersetup.go:295-302`).
   - The fixture writes to `env.Dirs.Anchor/.claude/skills/<name>/SKILL.md`, which both engines read. Covered.
   - The doc comment's opening still reads "each skill of names, written `<plugin>:<name>`". A later line of the comment does describe the bare-name case. That opening is outside this lens; the handler owns it.
5. **Commit messages.** `31ba23874` claims triage, board-tidy and raddle, the triage role text and the two stencils, which matches the diff. `e6fc7890c` matches its hunk. There are no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and none is needed. No PATTERN changes are declared, so nothing is owed there.

**Findings:**

- **LOW, consistency, `docs/overview.md:564`.** The overview still lists only the orch and the prime's board agent as sessions that follow the `board-policy` skill. The diff makes the triage, board-tidy and raddle roles load it too, so the list is now incomplete. Fix: name the group ("every role that picks an entry's recipe, profile or bundle") rather than listing roles, per the prose rule against enumerated consumers. Evidence: `docs/overview.md:564-565` and `internal/agentconfig/template.yaml` in the diff.
- **LOW, consistency, `contracts/stencils/darn/darn-template-write.md:100`.** The new `depends_on` sentence sits between the no-own-entry and no-promote rules and "When the board entry or the decision record asks for such a step, leave it out…" (line 101), which refers back to them. After the insert, "such a step" first reads as the `depends_on` write. Fix: move the new sentence after the paragraph that line 101 opens, or before line 97's no-own-entry rule. Evidence: diff piece 002, lines 97–103 of the stencil.

Tool calls:
1. A grep of docs, specs and Go for role skill lists or claims that only the orch loads `board-policy`, plus the triage-agent stencil's skill mentions. The manifest's grep covered `board-policy` only in `.md` files, not quoted role lists.

No throwaway repositories created.
