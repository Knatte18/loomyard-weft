---
round: 1
focus:
  - "internal/fabricengine/executor.go, pull.go, merge.go, pushclassified.go: settle whether a field whose read fetches is fetched at most once per phase and again only when an answer's Reread names it, including after a rejected push and in a core backoff wait."
  - "internal/fabricengine/snapshotread.go and the verbs that ask a field before and under their lock (pull, merge, handover, replay, commit): settle whether each field is read again under the lock rather than carried over from the early phase."
  - "internal/fabricengine/merge.go, mergeguards.go, mergelifecycle.go, replay.go (largest rewrites): settle whether refusals, their classes and their way forward, and the mutation record's entries are unchanged against D8."
  - "internal/fabricengine/snapshotorigin.go, snapshotpushowed.go, snapshotrecords.go, fabric.go: settle whether each exported read keeps its name and signature (D9) and builds its own reader for the call, and whether the moved code-tree reads keep their behaviour."
  - "Whole diff: settle whether any per-verb read closure, *reads.go reader or snapshotRead adapter remains; whether the working tree's status is one git status per side and phase; whether a detached child still reads its own snapshot under its own lock."
  - "Whole diff against the repository's constraints: settle whether the cmd/lym guard allowlist and pinned-method list, the engine builder-call cap and doc.go are kept in step with the moved and deleted files, and whether any test the diff changes loosens an assertion without a Loosened-Check trailer."
---

Seed focus drawn from the decision record's D2, D8 and D9 and the shape of the two commits in the range.
