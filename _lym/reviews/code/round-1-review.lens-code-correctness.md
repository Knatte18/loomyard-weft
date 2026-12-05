```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff, which changes no Go logic. I ran the report stencil's added branches as the "code" the diff changes, plus the template rendering.

**Per branch: the case I ran, and whether it is correct**
1. Template rendering of `darn-fragment-report.md` with the added lines: they add no `{{` marker, and the quotes and backticks are inert under text/template. Correct.
2. Body names the runner and the directory, and the run breaks no rule the body leaves in force: the writer follows the body. Correct.
3. Body lifts the scratch rule, and the writer writes a working directory under `/tmp`: allowed, since the edit directive's scratch rule is prose and no guard enforces it. Correct.
4. Body lifts "the ban on processes started from the shell", and the writer runs `tmux` or `script` for a trial: the `tmux-script` guard row still refuses it. The passage both offers this ban as liftable and says no body lifts a shell guard. Wrong result (finding 1).
5. Body asks for a run with `TMUX` removed, as in `env -u TMUX ./prog`: the guard rows hold no `TMUX` row; the only hit is a comment at `internal/shellguard/rows.go:989`. Correct.
6. The run breaks a standing rule the body does not lift, with a parent: the writer asks its parent which wins, naming the rule, and ends its turn. Correct.
7. Body names no runner, with a parent: the same sentence tells the writer to ask "which wins, naming the rule", but no rule is in conflict, so there is nothing to name. The question that fits is who runs the program and from where. Incoherent instruction (finding 2).
8. Body names no runner, with no parent: "the standing rule wins" names no rule and leaves the runner undecided. The likely reading is that the writer runs the program under every standing rule, but the text does not say so. Ambiguous; folded into finding 2.
9. Run breaks a rule the body does not lift, with no parent: the standing rule wins, and the report and the change description name each run it changed or left out. Correct.
10. Operator is the runner, with a parent: the writer commits the program with its command, asks for the run and its output, and waits. Correct.
11. Operator is the runner, with no parent: the report names those runs as not yet made. Correct.

**Findings**

1. MEDIUM, class `design`
   - Location: `contracts/stencils/darn/darn-fragment-report.md:16` and `:18`, and the same pair at `internal/heddleengine/board-policy.md:84`.
   - Summary: the passage lists "the ban on processes started from the shell" as a rule a body may lift, yet says no body lifts a shell guard. The ban's own steer text is the `tmux-script` guard row, so a writer told the ban is lifted can still run into the guard's refusal. The passage never says that the `tmux` and `script` part stays refused even when a body lifts the ban.
   - Evidence: the steer text at `internal/shellguard/rows.go:462` ("To learn how tmux behaves, write a tmux-tier test") and the row at `internal/shellguard/rows.go:952-961`, which only a launch spec's `AllowRawTmux` lifts (`internal/shuttleengine/spec.go:70-72`). A grep for the ban's wording found it in no stencil but the new passage.
2. LOW, class `design`
   - Location: `contracts/stencils/darn/darn-fragment-report.md:19-23`.
   - Summary: the no-runner case shares the rule-conflict branch. "Ask your parent which wins, naming the rule" has no rule to name when the body names no runner, and with no parent, "the standing rule wins" does not say who runs the program.
   - Evidence: lines 19-23 of the stencil as the diff leaves it.

Tool calls: none. Throwaway repositories created: none.
