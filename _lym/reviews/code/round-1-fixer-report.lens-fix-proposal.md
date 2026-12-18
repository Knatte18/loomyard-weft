```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals that the fixer carried out (F1, F2, F3, F4, F6, F7).

**LOW: F2, `lastRestepAt` (`internal/sheddriver/driverules.go`), left unchanged while `repairCount` now skips `ResumeStop` records**

- **Summary:** a beam stop's re-step still affects the interrupted re-step cap, because it delays the completed-wake restart of the count.
- **Case:**
  1. Two counted re-steps at a stop key are hours old, so `RepairCount` is 2.
  2. A beam stop's re-step is recorded at time T with `ResumeStop` set.
  3. The completed-wake stamp lands at T+5m, and then the step is interrupted.
- **Result:** `lastRestepAt` returns T, so `stamp - last < wakeRestartGap`. The count stays 2 and the stop goes to the tackler. Without the resume record, the stamp is hours past the last counted re-step and the count restarts.
- **Evidence:** `drive.go` calls `lastRestepAt(records, key)` under `facts.RepairCount > 0 && d.deps.CompletedWake != nil`. `lastRestepAt` filters only on `SettleRestep` and the key. The review's fix asked that such a re-step "must not consume the interrupted rows' budget either".
- **Scope:** only a recipe that wires `CompletedWake` is affected.

I found nothing else against the other proposals.

Calls made:
1. Grep for `BeamDown` callers, repair-cap mentions and stop-flag writers: my context did not list all of them.
2. Read `beamcli/doc.go` root-drive and `rootdrive.go`: I needed to check whether any caller of `BeamDown` hands over to another machine. None of those I saw does.

I created no throwaway repository.
