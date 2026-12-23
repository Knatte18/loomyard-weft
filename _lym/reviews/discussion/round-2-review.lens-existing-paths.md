```yaml
lens: existing-paths
outcome: reported
```

Task: trace, per decision, the code that already runs against the states and files the record adds or changes (lens: existing-paths).

**Paths traced**

D1, D6, D9 (statuses, `script`, `depends_on`, `holds`, stamps)
- `Store.SetStatus`, `SetStatusReleasingProject`: survives. A project release touches `KindTask` members only.
- `applyDraftRule`, `stampReleases`, `Queued`: survives. They cover tasks alone, and D3 and D6 say an action gets both the draft and the stamp.
- `Store.Prune`, through the `Land` row and `lym cleanup`: survives. D6, D7 and D9 cover the stripping and the 7 days.
- `RemoveTask`: survives; its bound is stated in D6.
- `Rename`: survives; `renameSlug` rewrites `depends_on` in place.
- `MergeTasks`: **breaks** (finding 1).
- `checkRunLocks`: survives; plain-word statuses are not run statuses.
- Board replay (`changeEntry`): **breaks** (finding 2).
- Board replay (`removeEntry`): survives; an entry origin changed is kept.

D3
- `validateWrite` cycle walk: survives. It starts from the written entry and also reaches a `holds` write.
- `fronttask.File`: survives; a filed front task waits on nothing.
- `Reaches` readers in the release plan and the triage: survives; D3 keeps the extra edges out of them.
- Another hub's wait on an action (`ForeignRecord.Refreshed`): survives; `done` reads as met.

D4, D5, D10
- Stop of the dobby alone (`SuspendRole`, `EndRole`): survives. A record of another role under the same owner is spared.
- Dobby re-exec: survives; the process keeps its pid.
- `lym fabric anchor`: survives. The runner is a live child of the dobby, so it reads as a pass in flight.
- Hub process end (`runproc.End` over an owner): survives as D5's "ended without an outcome".
- Hand-over of the root (`EndSubject`): **breaks a stated bound** (finding 3).
- `lym batten lock release`: survives through the second read of HEAD.
- The `parentGuard` wait on a holder that is no run: survives; it only shows the holder's slug.
- `landLockHeld` and `confirmed`: survives; the changed wait reason is in Constraints.

D2
- `--set`, `--unset`, the editor and the machine layer: survives. The language preset does not name the module.

D7
- `landPrefix` member check, batch take: survives; the notes name the check to extend.

**Findings**

1. MEDIUM, design, `_lym/discussion/decision-record.md:89` (D3 Bound; also D6 line 217 and D7 line 237)
   - Summary: a merge drops the waits and holds on the merged-away entry. The record assumes they follow it to the kept entry.
   - D3 says an entry "merged into an entry under one, counts as met once it lands there". `MergeTasks` calls `removeEntry` with stripping on for every removed slug but the kept one, and only project `order` is rewritten to the kept slug.
   - Example: a released deploy waits on T1, and an orch merges T1 into open T2. The wait disappears, D6 keeps the operator's stamp, and the deploy starts before that work has landed.
   - In the same way, a hold on T1 disappears and T2 lands unheld.
   - Fix: for an action's `depends_on` and `holds`, state that a merge puts the kept slug in place of the removed one. Otherwise state the loss as a bound and correct the D3 sentence.
   - Evidence: `internal/boardengine/store.go:592` (`removeEntry`) and `internal/boardengine/store.go:1016` (`MergeTasks`, its `removeEntry` loop and `mergeOrders`).

2. LOW, design, `_lym/discussion/decision-record.md:282` (D9)
   - Summary: the board replay can change `script`, `depends_on` or `holds` on a running or done action, which D9 says the board refuses.
   - `changeEntry` merges field by field, then runs `validateWrite` and `checkRunLocks`. The first compares nothing with the stored status, and the second skips every entry without a run status.
   - Example: machine B changes `script` on a released action, and machine A's `running` reaches origin first. B's status change is reported lost, but its `script` lands. The entry can then settle as `done` under a script that never ran.
   - D6 covers the replay for the stamp only.
   - Fix: say that D9's refusal also applies to a replayed change, judged against origin's entry.
   - Evidence: `internal/boardengine/replay.go` (`changeEntry`), `internal/boardengine/runlock.go` (`checkRunLocks`, its `IsRunStatus` skip).

3. LOW, design, `_lym/discussion/decision-record.md:157` (D4 Bound; also D5 line 172)
   - Summary: when another machine takes the prime over, the old machine's hand-over ends the runner and its script midway, and the record does not say so.
   - `EndSubjectProcesses` for the root ends every process under the hub's owner except the roles in `subjectPassSpared`. A new role for the runner is not in that list.
   - D4 instead describes a script that lives through the prime leaving and coming back. On Linux it is killed; on Windows `runproc` signals nothing, so it runs on.
   - Fix: state which is wanted, ended or spared, and correct the bound in D4 and the takeover case in D5.
   - Evidence: `internal/runproc/end.go` (`subjectPassSpared`, `endSubject`), `internal/pairteardown/endsubject.go:25`, `internal/beamcli/dobbydeps.go:483`.

**Tool calls (6)**
1. Callers of the `runproc` ends, plus the roles: the context held the ends but not who calls them for the hub's owner.
2. `runlock.go` and `replay.go`: the context held only the head of the replay. The output was cut, so call 6 read the rest.
3. `foreign.go`, `queue.go`, `draft.go`, `rename.go`, prune callers: the writers and readers of the release stamp, the draft rule and the rename were missing.
4. `parentguard.go` and users of the parent lock store: the context lacked how a waiting landing reads the holder.
5. `anchordeps.go`, `tendercli/deps.go`, `lock.go`, `endsubject.go`: the paths call 1 found that end the hub's processes.
6. The rest of `runlock.go` and `replay.go`: cut from call 2.

I created no throwaway repository.
