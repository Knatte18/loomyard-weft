```yaml
lens: fix-way-forward
outcome: reported
```

Lens: fix-way-forward, checking the ways forward, refusals, rows and criteria the fix introduced.

**[MEDIUM] The owed-landing-tip Stuck names a way forward that can be missing or that the row never reaches**
- **Changed text:** D5 step 3, the second way forward: "for commits B forked from that the local parent holds and its upstream lacks, an owed landing tip: the owed push's way forward as `fabricengine.FailedPushWayForward` words it from that push's own record".
- **Two gaps:**
  - **No record to word it from.** `parentMergeTip` returns the upstream tip whenever the local parent is ahead by anything other than owed landing tips alone, and then no failed-push record exists. Examples are an operator's unpushed commit on the local parent, or such a commit mixed with owed tips. The refusal still fires because HEAD is not an ancestor of the upstream tip, so the Stuck names a step that cannot be carried out.
  - **The case may never arise.** When the parent is ahead by owed tips alone and the merge is called with `takeOwedLocal` set, `parentMergeTip` returns the local tip. HEAD is then an ancestor, and the owed-tip Stuck the new D5 table row expects is never reached. The record does not say which `takeOwedLocal` Dependency-Await passes.
- **Evidence:** `internal/landingshed/parentalign.go:259-273` returns `tips.Upstream` for `!takeOwedLocal`, for `!owed`, and for the Equal, Behind and Diverged relations. Lines 284-293 return `tips.Local` when the parent is ahead by owed tips alone and `takeOwedLocal` is set.
- **Needed:** a way forward for a non-owed ahead parent, such as pushing or moving the local parent's own commits. The record should also state the `takeOwedLocal` value the row uses.

**[LOW] The inner `lym loom start` flag bypasses the park refusal with no bound of its own**
- **Changed text:** D6, "Batten passes it on to the inner `lym loom start` … as a hidden flag of that verb", together with "`lym batten run` without the flag and `lym loom resume` set nothing aside, so a hand run of a parked run is refused".
- **Gap:** the dobby-state admission check is stated for batten alone. A hand `lym loom start --resume-parked` in the task worktree sets `Park` aside in `refuseRestart` and is never refused. The hand-run refusal therefore has a hole the record does not name.
- **Evidence:** `internal/loomcli/start.go:628` and `internal/loomcli/start.go:546` run `refuseRestart`, the only act check on that verb (`internal/loomcli/ownercheck.go:107`).
- **Needed:** either the inner verb applies the same dobby-state check, or the record states that the flag is admitted only on a child that batten spawned.

Calls made:
- Read `internal/landingshed/parentalign.go:215-330` and grepped the `ParentAheadByOwed` wiring. My context lacked the `takeOwedLocal` branch of `parentMergeTip` and its final return, which decide when the owed-tip Stuck can fire.
