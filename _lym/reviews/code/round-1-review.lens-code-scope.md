```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the board entry's goal points, and each goal point to the changes that build it (lens code-scope).

**Decisions.** The record has no `Added after Discussion` entries.
- G1: the mail never lists all the names. It is one short line with the run, the number of changed stencils and one command that prints the list on demand.
- G2: consider sending no mail when the changes come from a lym update alone, and only recording them on the run.

**Per change**

| Change | Traces to |
|---|---|
| `stencilsChangedNotice` gives counts and one command (`internal/loomcli/stencilpins.go`) | G1. The extra "by hand" count comes from G2's distinction. |
| New verb `lym stencil changed <slug>` (`internal/stencilcli/changed.go`, mounted in `cli.go`) | G1, "one command that prints the list on demand". No existing verb printed it. |
| `by_hand` in the verb's rows | Forced by the notice, which gives a by-hand count the list must explain |
| `ChangedPins` returns `ChangedPin{Name, ByHand}` (`internal/stencilstore/pins.go`) | G2 |
| `warnChangedStencils` posts nothing when `byHand == 0` | G2, the no-mail half |
| Reworded Warn text when the post fails | Forced by G1, since the notice no longer says which stencils changed |
| Doc comments in `start.go`, both `doc.go` files and `cli.go`, plus `docs/overview.md` | Forced |
| `pattern/PATTERN-cli-cobra.md`, the `internal/shedrun` deviation | Forced by the new verb's import |
| Tests in the three packages | Forced by G1 and G2 |

No change traces to nothing, so there is no unrequested scope.

**Per decision**
- G1: built in full by the notice and the verb. The notice names the run by its slug.
- G2: the no-mail half is built by `ByHand` and the early return. No change builds the "recording them on the run" half (finding 1).

**Finding**

1. **LOW, scope**, `internal/loomcli/stencilpins.go:60`: when a lym update alone changed stencils, the run records nothing about it.
   - **Evidence:** `if byHand == 0 { return names }` (lines 60-62) returns with no log line and no write to the run's records. The names go only into the start or resume envelope (`start.go:523`, `resume.go:76`). The change description says "Nothing new is written to the run's records."
   - **Effect:** G2 pairs "no mail" with "only recording them on the run". `lym stencil changed` recomputes the difference from the start pins and the copies installed now, so it cannot show what had changed at an earlier start or resume.
   - **Why LOW:** G2 opens with "Consider", and the pins record keeps the current list derivable for the run.
   - **Fix:** log one line with the count on that path, or have the run's parent accept the pins record as the recording.

**Checked, not a finding:** `stencils_changed` still lists every name in the start and resume envelopes. The diff leaves that as it was, and both Expected points speak only of the mail.

Tool calls: none. Throwaway repositories: none.
