```yaml
lens: fix-claims
outcome: reported
```

fix-claims: checked every claim the fix added to `_lym/discussion/decision-record.md` against the code at HEAD.

**1. MEDIUM: D10 names the wrong source for the hold notice.**
- **Changed text:** D10 Bound, "The hold notice comes from the run's runner notifier, `orchcli.NotifyAsker` signed as the loom program (`internal/loomcli/wiring.go`)."
- **Summary:** That notifier posts the notice for a held turn end. It is not a notice of the hold that `lym tender pause --hold` puts in place, and it sends nothing while a pause covers the run. The fix took this premise over from review finding F6.
- **Evidence:**
  - `internal/shuttleengine/hold.go:392-400`: `notifyHeld` "sends the parent one notice for a held turn end", and "While a pause covers the run it sends nothing". It returns early on `run.covered`.
  - `holdNoticePending` at `hold.go:116-124` is also false while the run is covered and no hold is deferred.
  - A `--hold` pause covers the run, so a hold the module placed draws no notice through this path, and no other notice source is named.
  - Unverified: whether `lym tender pause --hold` posts any notice of its own. The `internal/tendercli` grep did not settle it.

**2. MEDIUM: the new Constraints fact misstates `AwaitsReply`.**
- **Changed text:** Constraints, "`AwaitsReply` counts only what `isOpenQuestion` counts."
- **Summary:** `AwaitsReply` also counts an unread reply that the strand holds to one of its own messages.
- **Evidence:** `internal/creelengine/verbs.go:1064-1067`. The `answered := msg.Holder == strand && msg.Status == StatusUnread && original != nil && original.From == strand` clause counts besides `asked`.

**3. LOW: D4 overstates what teardown drops.**
- **Changed text:** D4, "a pair's teardown drops the forwards of its run."
- **Summary:** `DropRun` drops only unread, unreserved messages with that run tag. A forward the orch has already read stays.
- **Evidence:** `internal/creelengine/verbs.go:1552`: `msg.Run == run && msg.Status == StatusUnread && s.reserved[id] == ""`.

**Claims that held:**
- `OpenQuestions` goes through `isOpenQuestionOfThisHub` and so through `isOpenQuestion` (`verbs.go:1093`, `sweep.go:197`).
- The knock-off's `Questions` seam filters by the asker's task slug (`internal/beamcli/dobbydeps.go:1114`).
- `RunNotices.Post` exists (`internal/dobbyengine/doc.go:242`).
- The `ErrNoOrchStrand` read is at `knockoff.go:605`.
- Supersede keys on sender, holder and topic (`verbs.go:275`).
- The `forward` verb refuses a read message (`creelengine/doc.go`).
- `EnsureLive` has one production caller.
- The board's cycle check is a transitive DFS (`layer.go`).
- `DenyPublish` is a per-run shell guard (`shuttleengine/spec.go:67-69`).
- `NotifyAsker` and `NotifyFrom` set empty `PostTags`.

I created no throwaway repository.

Calls I made beyond my context:
1. `agentQuestions`, `DropRun`, `RunNotices` and `OpenQuestions`: to check the knock-off, teardown and open-question claims, whose code my context did not show.
2. `NotifyAsker`'s callers and the runner notifier's uses: to check D10's hold-notice source.
3. `shuttleengine/hold.go`'s `notifyHeld` and `holdNoticePending`: to see what the runner's hold notice is and when it is suppressed.
4. Whether `internal/tendercli` posts on `pause --hold`: to find another hold-notice source.
5. The `holder-gone` and `asker-gone` settle sites in creel's sweep: to check whether widening `isOpenQuestion` would settle a question a program holds.
