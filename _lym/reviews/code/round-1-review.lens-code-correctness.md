```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the functions and branches this diff changes.

**List**

| Function or branch | Case I ran | Result |
|---|---|---|
| `PushStep`, prime code branch | `{code, /hub/main, Prime}`, nil `dirs` | Correct: raw push, directory, clause. `dirs` is not read. |
| `PushStep`, unchanged branches | bolt, records, non-prime code | Correct: no clause |
| `FailedPushWayForward` around the prime step | auth, secret-file, teardown-lock and default classes | Correct: each sentence still parses with the clause after the directory |
| `CodeDivergedWayForward` | prime; non-prime with nil and filled `dirs`; empty and filled `unmade` | Correct: the delegated step resolves to `dirs.of(worktree)` as before, and `RepoCode` never reaches the records or bolt branch |
| `RewoundWayForward` | filled and empty `dropped` | Correct: 9 verbs, 9 arguments in order; empty gives `none` |
| `JudgeUnansweredSeedPush`, `keep` | board (two refs) and records (one ref); list error, withdraw error, ref still at the leased tip | Correct: 10 verbs, 10 arguments; `%w` still wraps `f.Cause` |
| `ArchiveTagPush.before` | nil `p`; one push; two pushes through `PendingWayForward`, one of them nil | Correct: nil adds nothing, and each push carries its own clause |
| `PlainArchiveTagsOnOrigin` | one plain archive tag; early error returns | Correct: 11 verbs, 11 arguments; error paths unchanged |
| `checkUnlandedRemoteTip` | `count` 1 and not landed; `count` 0; namespace read fails | Correct arguments and error paths; see finding 1 on the rendered command |
| `ErrRemoteLeftover.Error` | diverged weft; default warp | Correct: 5 and 4 arguments; the clause sits between the quoted command and its condition |
| `leftoverArchiveWayForward` | tag standing or not; upstream or not; short tip; each failed read | Correct: steps still join with `, then `, and error returns are unchanged |
| `parentSeams` | landing target (prime); beam parent | Correct: nil `VerbDirs` is safe, and the beam parent keeps its `AnchorPath` step. Every `PushStep` user in `parent.go` embeds it as `then run %s`. |
| Code that parses or cuts these texts | `reentryAfter`, `stoppedReason`, `TeardownWayForwards`, `OperatorStep`, the dobby's `oneLineCut` | Correct: none keys on wording the clause changes, and the cuts were there before |

The changed packages build. `go vet` is clean on the four that changed beyond a constant, so the format strings match their arguments.

**Findings**

1. **NIT, `consistency`**, `internal/fabricengine/destroy.go:683`: the clause follows a command that has no delimiters.
   - The text renders as `delete it by hand with: git push origin --delete refs/heads/x (the orch's or the operator's step, since …)`.
   - The command used to end the reason, so its end was clear. Now prose follows it directly, and a reader who copies to the end of the line gets a shell syntax error from the parenthesis.
   - Every other changed text puts its command in backticks or quotes.
   - Fix: put the command in backticks.
   - Evidence: `internal/fabricengine/destroy.go:683`, against `internal/fabriccore/teardownjob.go:125` and `internal/fabricengine/remoteleftover.go:50`.

2. **NIT, `consistency`**, `internal/fabriclayout/pushtypes.go:60`: the clause says "any other agent session is refused a raw push", which is untrue for one kind of session.
   - A `lym shuttle run` session started from the operator's own shell, or by an orch, gets `AllowPush` and is not refused.
   - The effect is small: such a session asks the orch for a push it could have run itself.
   - Fix: weaken the claim, for example "since the shell guard refuses other agent sessions a raw push unless they are exempt", or accept it as it stands.
   - Evidence: `internal/shuttlecli/run.go:43-49` (`callerMayPush`) and its use at `internal/shuttlecli/run.go:181`.

I found no wrong result, swallowed error or inconsistent state.

**Tool calls (4)**

- `reentryAfter`, `stoppedReason` and `stoppedRefusal`: my context showed only that they take the way-forward text, not whether they parse it.
- A search for code that splits, matches or cuts these texts: not in the manifest.
- `go build` and `go vet` on the changed packages: checks format verbs and the new import, which nothing in my context had run.
- `internal/dobbyengine/chaseline.go` and the `oneLineCut` limits: the search above pointed there.

I created no throwaway repository.
