```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to a goal point of the board entry, and each goal point to the changes that build it (code-scope lens).

The record has no plan, no `Added after Discussion` entries and no rulings, so the goal points below are the whole answer key.

**Goal points and the changes that build them**

| Goal point | Built by |
|---|---|
| G1: refuse the push of a task branch whose unpushed commits add a matched path, also when a later commit deletes it | C1, C2, C3 |
| G2: the refusal names the commit and file, and stops the run for its parent | C1 names them; C4 stops the run on the pusher path only (finding 1) |
| G3: one check that covers every recipe | C1, which sits in `pushClassified` and depends on no recipe |
| G4: reuse the matcher and the read of added paths | C2 |
| G5: the batch's own check goes where the push check covers it | C5 |
| G6: one test through an existing push flow is enough | C6: rows only, no new top-level test |
| G7: cover agents' plain `git push`, or report to the parent that it stays open | No covering change; the gap is described, but no report to the parent is shown (finding 2) |

**Changes and the goal point each traces to**

- **C1: side-push check.** This is `secretpush.go`, `pushside.go`, `secretfiles.go`, `pushclassified.go`, the `secret_file` class and its way forward. It traces to G1, G2 and G3.
    - The check also runs on the prime's and a beam parent's code branch. A landing there publishes the task's own commits, so I count this as part of G1. The summary declares it.
- **C2: `AddedPaths` replaces `AddedFilesInCommits`.** It traces to G4. The per-commit result is forced by G2, because the refusal has to name the commit. The merge-commit handling traces to G1.
- **C3: checks on rescue, owner archive tag, hand-over owed tip and unnamed-tip reset.** It traces to G1: these are other ways the same unpushed task commits reach origin.
- **C4: pause on refusal** (`pauseOnSecretFile`, `pushTarget`). It traces to G2.
- **C5: removal of Weaver's batch check.** This covers the outcome, seams, `LoadSecretPathMatcher`, `Describe`, the wiring, fakes, the `implementer-spec.md` line and doc comments. It traces to G5 or is forced by it.
- **C6: test rows and removed rows.** They trace to G6 or are forced by C1 to C5.
- **C7: shared `describeSecretHits` in `commit.go`.** Forced by C1; the commit refusal's text is unchanged.
- **C8: rule docs and small upkeep.** This covers three `pattern/` files, `template.yaml`, package docs, the file-length ratchet and the git-boundary pin. Forced by C1, C2 and C5.

No change is unrequested scope.

**Findings**

1. **MEDIUM, class `scope`, `internal/loomcli/pusher.go:340`.** A refusal stops the run only when the pusher's own push meets it. A refusal met first by another push can leave the run going with no pause.
   - `pauseOnSecretFile` is called only from `pushTarget` (`pusher.go:343`) and `pushPastStop` (`prepush.go:354`).
   - `lym fabric push` calls `PushPairAnchored` directly (`internal/fabriccli/weft_verbs.go:314`). The catch-up push goes through `seams.Push` (`internal/battencli/catchup.go:504`). Neither pauses the run.
   - Such a push writes a `secret_file` record. That class is not in `RescuesPast` (`internal/fabriccore/failedpush.go:190`), so `refusedPushStands` (`internal/fabricengine/snapshotpushowed.go:222-225`) reports a standing refusal.
   - The pusher's `Conditions` then return `reasonRefused` (`internal/runpusher/run.go:181-187`). The pusher never attempts the push, so it never reaches its pause.
   - G2 asks that the refusal "stops the run for its parent". The summary admits the gap for `lym fabric push` under `## Left open`, but does not say that the standing record also keeps the pusher from pausing later.
   - PR-Review's `PushTask` is not affected: `pushTask` halts the row on any failure that is not transient (`internal/landingshed/finalize_pr.go:204-212`).
   - Fix: pause the run wherever a pair's `secret_file` refusal is recorded, or have the pusher pause when it finds a standing `secret_file` record.

2. **MEDIUM, class `decision`, `_lym/landing/summary.md`, `## Left open`.** An agent's plain `git push` stays uncovered, and nothing I read shows that this was reported to the parent.
   - G7 allows two outcomes: "Cover that way to origin too, or report to the parent that it stays open."
   - The diff does not cover it. `pattern/PATTERN-fabric-boundary.md` now says "An agent's own `git push` is not", and `contracts/stencils/engine/claude/edit-directive.md:22` still says "You may push your own worktree's commits."
   - The gap is stated in the change description, which is written for a pull request reviewer. The decision record's `## Open risks` section is empty. I did not check the creel message journal, so a report sent by mail would not show here.
   - Fix: leave the code in place and report the open path to the run's parent.

**Tool calls (2)**

1. `lym creel --help` and `lym loom decision --help`: I looked for a verb that would show whether G7's report was sent. My context had no such verb. The help says `creel log` shows events without bodies, so I did not run it.
2. `internal/fabricengine/snapshotpushowed.go:195-240` and `internal/landingshed/finalize_pr.go:201-233`: I needed to see whether a standing `secret_file` record blocks the pusher, and what `PushTask`'s caller does with a refusal. My context had only grep hits for both.

I created no throwaway repositories.
