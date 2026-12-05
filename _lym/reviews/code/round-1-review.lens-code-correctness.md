```yaml
lens: code-correctness
outcome: reported
```

Task: review the diff through the code-correctness lens, with no writes.

**Per function or branch: the case I ran, and whether it is correct**

- `checkTriageStrand`, no reader (`triageListing == nil`): returns `"", nil`. Correct.
- `checkTriageStrand`, the reader fails: wrapped with "retry the write". Correct for a transient read failure. The one permanent cause is the CLI's `location == nil` branch, which no write can reach (see finding 1).
- `checkTriageStrand`, no record, or the record names `ly:other-beam:triage`: refused with "end this strand". Correct.
- `checkTriageStrand`, a rename (`renamedFrom != ""`): refused before any diff is judged. Correct.
- `judgeTriageChange`, a merge that leaves two entries newly of kind task: refused, naming both. Correct.
- `judgeTriageChange`, a merge `(["plain","kept"], darn("newslug"))`: `kept` and `plain` pass the remove check because a task is created. `newslug` is not loaded, so it gets the outside refusal, or the gone refusal when listed. Correct: one listed note must become the task.
- `judgeTriageChange`, a no-op upsert: every entry is skipped as unchanged, and the strand's name is returned. Correct.
- `judgeTriageChange`, a listed entry that is already a task (the release of a task the strand made earlier): gets the gone refusal, which the D5 text literally asks for. Correct.
- `judgeTriageRemove`, bare remove of a listed plain note (`createdSlug == ""`): refused. Correct.
- `judgeTriageRemove`, a merge removing `outsider`: refused with `waits`. This loop runs before the after-loop, so `MergeTasks` carrying the outsider mark onto the kept entry is never what decides. Correct.
- `judgeTriageRemove`, an unlisted entry or a listed non-note: outside or gone refusal. Correct.
- `judgeTriageCreate`, status `nil`, `""` or omitted on a note made a task: `applyDraftRule` sees `before.Kind == note`, so it drafts, and `isDraft` passes. Status `"review"` is stored as written and refused with "leave the status unset". An explicit `"draft"` passes. Correct.
- `judgeTriageCreate`, a parked prior: refused with `waits`. Outsider text: refused with `waits`. Correct.
- `judgeTriageCreate`, `profile ""` or `"wide"`, or `recipe "motif"`: refused. Correct.
- `judgeTriageCreate`, issues: `carried` is the prior's issues plus the removed notes' issues, compared as sets. `Store.carriedIssues` de-duplicates in order, so the set comparison accepts exactly the merge's result, and also a reorder, which is harmless. Correct.
- `judgeTriageCreate`, priority: only a clear to `""` passes. A task that keeps a priority is refused anyway by the task-priority validation (`task.go:383`). Correct.
- `judgeTriageCreate`, project: with prior `"proj"`, setting `""` fails because `projects = ["proj"]`, and setting `"other"` fails too. With prior `""`, a removed note's project passes. Correct, though it allows any removed note's project where `MergeTasks` carries only the first; the answer key allows that.
- `judgeTriageCreate`, `depends_on`, `run_settings`, `account`, `front`, `lane`, `title`, `owner_machine`, `beam` or `parked`: all hit `default` and are refused. Correct.
- `judgeTriageCreate`, ID, handle, `created` and `revised`: none of them is in `replayFields`, so the N→T handle change and the merge's `created` move are not judged. Correct.
- `judgeTriageSkip`, a skip on a note with no reason: passes. A skip over a set reason: refused. Clearing a set reason: refused. A skip combined with a body edit: refused. Correct.
- `isMergeOrderRewrite`, the upsert-only path (`removedSlugs` empty): `mergedOrder` returns the order unchanged, so any change to an order is refused. Correct.
- `isMergeOrderRewrite`, the merge path: `MergeTasks` calls `removeEntry`, which touches only `depends_on` and `ahead_of`, never an order. So `mergeOrders` sees each loaded order intact, and `mergedOrder(prior.Order, removedSlugs, created)` equals what the store wrote.
  - When the payload's `removeSlugs` names a slug that is absent from the board but present in a stale order, the guard's `removedSlugs` lacks it. That is a refusal, never a wrong pass. Correct.
- The merge strip of `depends_on`: `removeEntry(slug, true)` strips the removed note from other entries' `depends_on`. That entry then changes and is refused, as an outsider or under the skip rule.
  - The case where the kept note itself depends on the removed note is refused earlier by the store ("dangling dependency").
  - This matches the answer key, which lists only issues, priority and order among the side effects that pass. Correct.
- `mergedOrder` against the old `mergeOrders`: for an order naming no removed slug, the result is the same and the same slice is reassigned. For one naming a removed slug, it is the identical loop. Behaviour is unchanged.
- `checkTaskCreation`, triage strand `"ly:some-beam:triage"` on a board with no reader: `triageStrand == ""`, so it is refused. With a reader and a passing write: allowed. A run agent's name with `triageStrand` set: names differ, so it is refused. Correct.
- `checkTaskCreation`, a prime triage strand `"ly:triage"`: it carries no slug, so it is not a run agent and passes. The guard still runs through `TriageListing`. Correct.
- `triageStrandSlug`, `"ly:triage"`: returns `("", true)`. `"ly:x:orch"` returns false, and an unparsable name returns false. Correct.
- `refuseRunSettingsCaller`, a triage strand: passes every `run_settings`, profile or account field, and `TriageListing` is always set for that role, so the board guard refuses everything outside a create write's allowed profile. Correct.
- `TriageRecordPath`, empty slug: the prime's `.lym/beam/triage.json`. A slug resolves through `lymcwd.NamedWorktree(hub, slug)`, the same mapping `beamcli/dobbydeps.go:904` uses. Correct.
- `ReadTriageRecord`, the record is absent: `state.ReadJSON` tolerates a missing lock file and returns `found=false`. `TrackedFileLockPath` on a `.lym` path finds no `_lym` ancestor and falls back to `path + ".lock"`, the same as the intake agent's `lockPath`. Correct.

**Findings**

1. LOW, design, `internal/boardcli/cli.go:215-217`: the `location == nil` branch of `TriageListing` cannot be reached. `location` is nil only under `--board-path`, whose config carries no `Readme`. `boardCriticalSectionRollingBack` refuses every write there before any guard runs (`board.go:123-125`), and reads never call the reader. This is a fallback for a state the code already rules out. If it were reached, `checkTriageStrand` would wrap it with "way forward: retry the write", which a retry cannot satisfy. Evidence: `internal/boardengine/board.go:123`, `internal/boardcli/cli.go:164-165`.

No other correctness defect found. Each branch above computes what D5 and the added entries ask for.

**Tool calls**

- `removeEntry` and the automatic stamping sites, to learn what a merge does to other entries' `depends_on`, `ahead_of` and orders. The manifest showed only the call to `removeEntry`.
- The store's order and `depends_on` writes, to rule out an automatic order append when a task joins a project.
- `store.go:460-480` and `task.go:440-450`, to see whether `depends_on` may name a note, and to check the store's dangling-dependency refusal.
- The callers of `lymcwd.NamedWorktree`, to confirm the slug-to-worktree mapping `TriageRecordPath` relies on.

I created no throwaway repository.
