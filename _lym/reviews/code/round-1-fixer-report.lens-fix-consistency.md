```yaml
lens: fix-consistency
outcome: reported
```

Findings (lens fix-consistency):

1. **LOW**: `internal/fabricengine/config.go:24` still carries the old `push_ceiling_s` wording.
   - It reads "the most seconds a retry of a failed push or network call waits".
   - F13 reworded this in `template.yaml` to the interval of a refused or otherwise owed push, and said the network-call clause no longer holds.
   - `config.go:61` ("while pushing works") is the twin of the old `push_interval_s` comment, now "the least seconds between two pushes".
   - Evidence: the grep above.

2. **LOW**: `internal/gitexec/doc.go:27` ("# Remote bounds") still says "A remote subcommand first waits through the process's network gate while a pause is on."
   - The change set moved the host wait ahead of the pause gate (F3).
   - The new Host wait section says the host wait comes "before it passes a pause's gate".
   - The word "first" now contradicts that section.

3. **LOW**: `internal/runpusher/doc.go:47-48` still reads "StartMilestone marks one, and so do the attempts of the board and the landing target".
   - F2 added a target holding a landing as a third case, and `run.go` and PATTERN-pair-remote.md name it.
   - The package doc names only two.
   - I read this doc earlier in the session and did not re-read it.

Nothing else disagrees. Every `Wait` caller, the daemonwakeups list, the PATTERN bullet and summary.md match the new behaviour.

Tool calls: 1. A grep for the old wording, because my context held no search of the sibling comments.
