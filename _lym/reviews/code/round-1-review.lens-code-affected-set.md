```yaml
lens: code-affected-set
outcome: reported
```

I reviewed the code-affected-set lens: what the diff's changes force outside the lines it touches.

Per change, the set found:

1. `contracts/stencils/darn/darn-fragment-report.md`: new runner/lift passage.
   - Reader `internal/darnengine/spec.go:36` (`reportStencil`), registry `contracts/stencils/stencils.go:79,1007`: by name only, no change forced. Covered.
   - Header comment of `darn-template-write.md:17` and the passage's own header (lines 1–3): still accurate. Covered.
   - `internal/darnengine/spec_test.go:94–118,251`: asserts the rendered fill values (report dir and path) after Step 4, not the prose. New text adds no `{{.X}}` marker. Covered.
   - Standing rules the passage says a body may lift:
     - scratch location: `contracts/stencils/engine/{claude,codex}/edit-directive.md:16`. Prose only, so the lift is consistent.
     - ban on processes started from the shell: the only place this rule is written is the `tmux-script` shell guard's steer, `internal/shellguard/rows.go:462` ("To learn how tmux behaves, write a tmux-tier test…"). Only a launch spec's `AllowRawTmux` removes that row (`internal/shuttleengine/spec.go:70–72`, `rows.go:953`), and darn's spec does not set it. Not covered: see finding 1.
     - `TMUX` removed from the environment: no guard row matches `TMUX` in a command (`rows.go:989` is a comment only). Covered.
   - `creel post --parent --expect-reply`: already used in the darn writer's stencils (`darn-template-write.md:58,128`, `darn-fragment-make-change.md:27`), so no denied step is named (PATTERN-refusal-way-forward). Covered.
2. `internal/heddleengine/board-policy.md`: research body states runner, directory and lifted rules.
   - Embed `internal/heddleengine/shipped.go:40`, doc `internal/heddleengine/doc.go:5,35–36`: describe the entry, not its contents. Covered.
   - `docs/overview.md:550–552,593`: describe the skill and profile generically. Covered.
   - `contracts/orchrole/role-autonomy.md:178–180`: the orch's gate for releasing a bench or spike under full autonomy checks only the exact cap "as `ly:board-policy` asks", and the board policy's own full-autonomy line (unchanged context after the new lines) also names only the cap. Partly covered: see finding 2.
   - `role-autonomy.md:172–173` ("a trial or spike the operator runs by hand" waits): consistent with the operator-run branch. Covered.
   - Same lift-versus-guard conflict as change 1 (the new line beginning "Such rules include … the ban on processes started from the shell"). Folded into finding 1.
3. `internal/darnengine/doc.go`: two sentences on the passage. They match the stencil. The package doc documents only this package (PATTERN-code-conventions). Covered.
4. Commit messages and departures: one commit, `35f3a13ea`, with no trailers and none needed. No declared PATTERN changes, so there is nothing to land. Covered.

Findings:

1. **MEDIUM · design** · `contracts/stencils/darn/darn-fragment-report.md:16`, and `internal/heddleengine/board-policy.md`, the new line beginning "Such rules include".
   Both files say a body may lift "the ban on processes started from the shell", and also that no body lifts a shell guard. But that ban is written only as the `tmux-script` guard's steer, and a body cannot remove that guard; only a launch spec's `AllowRawTmux` does.
   A writer told the ban is lifted still gets the refusal on `tmux`/`script`, with a steer telling it to write a tmux-tier test instead.
   Fix: name the lift as running the trial programs themselves from the pane, and say that tmux and script stay refused under their guard. Alternatively, drop the shell-process ban from the liftable list.
   Evidence: `internal/shellguard/rows.go:462` and `rows.go:951–961`; `internal/shuttleengine/spec.go:70–72`. Grep found no other prose stating the ban in `contracts/stencils` or `internal/heddleengine`.

2. **LOW · consistency** · `contracts/orchrole/role-autonomy.md:178–180`, and board-policy.md's unchanged full-autonomy line ("Under full autonomy the orch releases one whose body states that cap…").
   The policy now asks a research body to state who runs each trial program and from where. Under full autonomy the orch still releases such a body after checking only the cap. A body with no runner then reaches the writer, which must stop and ask its parent: the confusion the board entry set out to remove.
   Fix: add the runner-and-directory statement to the release condition in both places, or state that a body without it is released anyway.
   Evidence: `role-autonomy.md:178–180`; the `board-policy.md` lines shown in the diff piece.

Tool calls:
1. Listed `internal/stencilstore` and `contracts/stencils`, grepped heddleengine and stencilstore for hash lists, and searched for readers of `board-policy` and the report passage. Context lacked the full set of readers.
2. Read `stencilstore/pins.go`, grepped the orch-role and docs files for research and cap rules, and grepped the tests for report and board-policy assertions. These were hits from call 1 that the manifest had not read.
3. Read `role-autonomy.md:172–192` and grepped the repository for "cap on runs" and "trial program". Needed the orch's research release rule that call 2 found.
4. Read `docs/overview.md:546–560` and grepped it for the report passage. Needed to check whether the overview describes board-policy contents.

I created no throwaway repositories.
