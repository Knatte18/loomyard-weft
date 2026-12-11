```yaml
lens: fix-way-forward
outcome: reported
```

Task: check that every refusal, way forward, row and test this fix introduced can be reached from the state it names and leads to progress.

**F2 fix (D2, hard-cap mark) — BLOCKING**
- **Changed text:** D2's new bullet, which says the hard-cap operator-alone mark "asks `accept-held` and marks the round only where `accept-held` reads `held`. … At `full` with no override the round therefore goes to the orch."
- **Problem:** at `full` with no override, the `lym` cell of `hard-cap-extend` can no longer be reached, and the record does not say so.
- **Evidence:** `ExtraRoundOpen` refuses the extra round whenever the mark is unset: `case !facts.AwaitsOperator: return false, "... is not one the Bouncer left to the operator ..."` (`internal/arbiterstop/extraround.go:27-28`). Today the mark is set at `full`, so the arbiter grants one extra round. After this change the mark is set only under a `held` override, so at `full` the extra round is never granted, although `hard-cap-extend` still reads `full: lym` (`internal/stopclass/actions.go:389-392`).
- **Not addressed:** no criterion and no decision keeps or drops this path. D2 should key `ExtraRoundOpen`'s precondition on the hard cap and an open BLOCKING finding instead of the mark, or state that the row goes dead at `full`.

**F6 and F12 interaction (D2 refusal, D9) — MEDIUM**
- **Changed text:** D2 gives the circling refusal exactly two ways forward: under a read level, "the `accept-held` override that set `held`", and under an unread level, "the cause of the failed read and the fix of the beam.autonomy value".
- **Problem:** the new D9 rule creates a third way to reach `held`, and neither way forward fits it.
- **Evidence:** D9 now has `accept-held` answer `held` at `full` "when the level reads but a place on the chain is unread". In that state the level read and no override set `held`, so neither way forward names a step that can be carried out. The D2, D9 acceptance criterion has no row for it either.

**F6 fix (D9, D11, D8) — MEDIUM**
- **Changed text:** D9 says "`lym beam autonomy` shows the place as unread"; D11 says "an unread place reads as D9 says"; D8's definition of an unread place covers "a beam on the chain whose worktree is not on this machine".
- **Problem:** no way forward is named for an unread place, which breaks PATTERN-refusal-way-forward. The state is real and can last: `place.Absent = !present` (`internal/hubgeom/tasksetting.go:72`). While it holds, every overridable cell of every run under that beam drops to `operator`, or `held` for `accept-held` at `full`.
- **Missing way forward:** the steps that exist are to fix the file that does not parse, or to make the beam's worktree on this machine, as `AccountBeamAbsentError` already says (`internal/dobbyengine/tasksetting.go:80-82`). Neither is named. D8, by contrast, gives a refused cell "the same way forward".

**F8 fix (D5, Reply bullet) — LOW**
- **Changed text:** "An answer is pending when creel's journal holds a `read` event … after the last turn end the hook recorded."
- **Problem:** the decision does not say what the hook reads when no turn end has been recorded yet, for example on the first turn after the change ships or after the file is lost.
- **Evidence:** read literally, every `read` of relay mail still in the journal, up to 7 days back (`journalRetention`, `internal/creelengine/journal.go:79`), counts as pending. That turn would post its final text as a reply. No bound or criterion covers this starting state.

Checked and fine:
- D8's task-strand refusal names the operator or the beam's orch, who can both act in the beam's worktree.
- D8's set and config-check refusals name the allowed verdicts for each column.
- The hook can reach the relay's state directory, since `slackCLI` holds a `slackengine.Geometry` (`internal/slackcli/cli.go:67`).

Throwaway repositories created: none.

Extra tool calls:
- 1 Bash call, two greps: setters of `Absent` in the chain, to confirm an absent beam is a real state my context did not show; and `internal/slackcli` geometry use, to check that the hook can reach the relay's state directory beside the outbox.
