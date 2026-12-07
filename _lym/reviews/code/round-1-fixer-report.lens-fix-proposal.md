```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fixer carried out (fix-proposal lens).

**LOW: `internal/loomcli/prepush.go` `pushPastStop`, the `rescueFailureNoticed(verdict.reason+verdict.originHeads)` alarm (F5 proposal).**
"Once per divergence" is not held for a divergence with no distinguishing origin tip.
- **Case:** for an `EntryEnded` run `originHeads` is empty, and for a `gone` branch it is only a space plus an empty `OriginHead`. The key is therefore the reason text alone.
- **What goes wrong:** `announcedBefore` keeps that key in the run's scratch file, and nothing resets it. The `Entry.Rescues = nil` of F4 does not touch it.
- **Effect:** origin drops the branch, the rescue fails and alarms, and the divergence is settled. Origin later drops the branch again and every rescue fails: no alarm is posted. This holds only if no other failed-rescue key was recorded in between.
- **Against the text:** `pattern/PATTERN-pair-remote.md` and `internal/loomcli/doc.go` both say "a rescue that fails alarms once per divergence".

No case found against the other proposals carried out (F1–F4, F10–F16). For F14 I checked that `ClassifyEntries` takes `entry.WayForward` straight from `branch.WayForward` (`internal/fabriccore/originjudge.go`), so reading the branches' own text loses no suffix.

No throwaway repository was created.

Tool calls:
1. grep for how ways forward are assigned across `fabriccore`, `fabriclayout` and `fabricengine`: my context did not show how `BranchOutcome.WayForward` relates to the entry's.
2. Read `ClassifyEntries`, the report rendering in `origintypes.go` and `branchStopWayForward`: my context held none of them, and F14 rests on them.
