```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F1–F4 change set.

**MEDIUM: `contracts/orchrole/orch-role.md`, After landing, "A landing that succeeds sends at most one line about itself, which asks for nothing".** The bound does not hold under `beam.run_watch: rows`, which the same sentence names.
- `watchRun` owes a line for every changed reading under `rows`, so a landing also posts lines for the move to `landing`, the Land row and Worktree-Teardown, then the `landed` line.
- The `RowsTellsEveryChange` row and the summary's "`rows` still tells every change" say the same.
- The sentence is right only about the `landed` report, not about every line a landing sends.

**MEDIUM (LOW if motif runs are not meant to count as "a task run"): same sentence, motif runs.** A successful motif landing can send two lines, one of which asks for action.
- `rememberRuns` owes the Sketch line for `run.Motif && run.Landed`, whatever `beam.land_notice` reads (`internal/dobbyengine/landnotice.go`).
- With `land_notice` off, `watch.LandNotice` is false, so `watchRun` also owes the `[run watch]` `landed` line under `stops` or `rows`.
- The motif bullet just below says to follow that Sketch line up, and the new text does not except motif runs from "at most one line … which asks for nothing".

I found no other disagreement among the new test row, the summary's Tests bullet, the blast radius line and the After landing text. A grep of `contracts/orchrole` and `docs/overview.md` found no remaining twin of "a landing sends nothing".

Outside this lens: the Notices section's "Only these reach you" list does not name the ordinary landing notice, which the new text now mentions. That omission predates the fix.

Tool calls (1 of 6):
- One Bash call: a grep of `contracts/orchrole` and `docs/overview.md` for twins, plus spans of `land.go` and `landnotice.go`. My context held only grep hits for these, not the code that owes the motif and landing lines.
