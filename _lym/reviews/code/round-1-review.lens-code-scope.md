```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff to the board entry's goal points (lens `code-scope`).

**Goal points** (the record has no `Added after Discussion` entries)
- G1: go through each listed text and settle who can meet it.
- G2: where a guarded agent can meet it, name a `lym` verb that does the step.
- G3: where no verb does it, say that the step is the orch's or the operator's.
- G4: where only the orch or the operator meets it, the raw command may stay.
- G5: do not loosen the guard.
- G6: follow `pattern/PATTERN-refusal-way-forward.md`.

**Changes, each with its goal point**

| Change | Traces to |
|---|---|
| New constant `fabriclayout.RawPushOwner` | G3 |
| `PushStep` for the prime's code branch gets the clause; `CodeDivergedWayForward` now goes through `PushStep` | G3. No verb pushes it: `lym fabric push` is records-only in the prime |
| `RewoundWayForward` gets the clause and is reordered | G3. The pair push holds a rewound branch back |
| `seedpush.go`: delete of refs from an unanswered seed push | G3. I found no verb for it |
| `teardownjob.go`: hand push of the archive tag | G3 only, but a verb does the step, so G2 is unmet (finding 1) |
| `readoptstop.go`: both leftover pushes at Land | G3. The cancel verb is ruled out at Land |
| `remoteleftover.go`, records branch kind | G3. I found no verb that deletes only origin's copy |
| `remoteleftover.go`, task branch kind | G3 only, but a verb does the step, so G2 is unmet (finding 2) |
| `destroy.go`: delete of unlanded work | G3. The cleanup sweep keeps unlanded work. `lym batten cancel --remove` needs a run or something left of the pair, so it is no general replacement |
| `cleanupremotewarp.go`: move of plain archive tags | G3. `lym fabric cleanup` only lists them |
| `runpusher/parentseams.go` uses `fabriccore.PushStep` | G3 |
| Test edits in `battencli` and `fabriccore` | Forced by the text changes |
| New bullet in `PATTERN-refusal-way-forward.md` | Forced: the texts now offer a denied form with an owner clause, which the page did not allow for |

**Goal points, each with what builds it**
- G1: every file the entry lists is touched.
- G2: no change builds it. Every text got the owner clause and none got a verb (findings 1 and 2).
- G3: all the clause changes.
- G4: nothing needed. The clause also went on texts that mostly reach the orch, which is harmless.
- G5: held. `internal/shellguard` and `AllowPush` are untouched.
- G6: the pattern bullet.

No change is unrequested scope.

**Findings**

1. **MEDIUM, `scope`, `internal/fabriccore/teardownjob.go:125`**: the archive tag push keeps a raw `git push`, although the `lym` verb named right after it does that push.
   - The text reads "push the archive tag with `git -C … push …` (the orch's …), then run `lym fabric remove <slug> --remote` again".
   - The re-run pushes the slug's local archive tags that origin lacks before any delete: `OwedTagPushes` and `TeardownChild` in `internal/fabriccore/teardownchild.go`.
   - It also does so when the pair is already gone, through `SettleGonePair` (`teardownjob.go:254-259`).
   - The help of `lym fabric remove` says the same: "`--remote` pushes each local archive/<slug>/* tag that origin lacks".
   - A discard's re-run takes the same rule for the code store (`owedStores`, kind discard).
   - So for a removal or a discard, the raw step can be dropped and the re-run named alone.
   - Check the cleanup kind before dropping it there. The sweep re-run reaches the slug only while one of its branches still stands, so a tag whose branch is gone from both sides may need `lym fabric remove <slug> --remote` instead.

2. **MEDIUM, `scope`, `internal/fabricengine/remoteleftover.go:54`**: the task branch text says to delete the origin branch with a raw push "once its work is landed", although `lym fabric cleanup --apply --remote` deletes exactly such branches.
   - `CleanupRemoteWarp` (`internal/fabricengine/cleanupremotewarp.go`) and `RemoteWarpDelete` (`internal/fabriccore/remotewarp.go`) delete a fabric-managed task branch on origin. It must be landed on the default branch, or be the head of a merged pull request.
   - Commit `cba53f339` made the same swap in the driver guide, from a raw remote delete to `lym fabric cleanup --remote`.
   - The sweep keeps a branch with no records branch or archive tag on origin, one landed only on a beam parent, and one with an open pull request. The raw command with the owner clause may stay as the fallback for those.

Both findings contradict the change description's claim that no verb "was found that does the same step" (`_lym/landing/summary.md`, Design decisions).

**Tool calls** (3; no throwaway repository created)
- `remoteteardown.go` lines 20-383 and the users of `SeamOwedTagPushes`: my context held only the later part of the file, not which verbs push owed tags.
- `battencli/cancel.go` lines 300-460, the help of `lym batten cancel`, and the callers of `DiscardTaskBranch` and `runpusher.Start`: needed to see whether a verb discards a task branch or pushes the prime.
- `fabriccore/remotewarp.go` and `cleanupremotewarp.go` lines 20-205: the sweep's keep and delete rules were not in context.

I also made a fourth call, for `fabriccore/teardownchild.go`: the rule a re-run follows for owed tags, one hop beyond the manifest.
