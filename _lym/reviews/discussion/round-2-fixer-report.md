---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

# Round 2 fixer-report — discussion

Every finding's premise held against the code read: `internal/fabricengine/mergestate.go` and `index.go`, `internal/fabriccore/mergeflow.go` and `merge.go`, `internal/fabriccli/roleguard.go`, `internal/websterengine/reset.go`, `internal/webstercli/reset.go`, `internal/runplan/state.go`, `internal/gitrepo/doc.go`, `pushround.go` and `merge.go`, `internal/gitexec/doc.go`, `internal/tenting/tenting.go`, `internal/reedengine/identity.go`, and the round-1 and round-2 lens probes.

## Changes

All changes are in `_lym/discussion/decision-record.md` and `_lym/discussion/support-log.md` (Turn 1 note, Turn 4 search, Round 2, Q18–Q20).

- F1: D10 admits `fabric-merge` only when the identity record's `Name` is a merge task's writer.
  The host checks the merge record's `warp_start` against the own tip and `warp_source` against the host-read parent tip or an ancestor of it.
  On the unverified fact: abort's target is the tip whenever abort acts, since a fast-forwarded `merge-in` deletes its record in the same run (`mergeflow.go`'s `finishAnswer`), and `ConcludeMayHaveLanded` refuses an abort once the head has left its start. So abort requires equality with the tip and moves no ref.
  `webster-reset`'s target is stated as tent-written, with an ancestor-or-reflog check, a way forward and the bound. The tier-2 criterion gains both rows.
- F2: the search now starts from `gitrepo`'s write entry points, done by a subagent and recorded in Turn 4.
  Besides the three flows the review named, it found the orch's `lym fabric add`, and the fetch and `MergeTree` in `lym beam ready` and `merge-parent`.
  D10 decides each flow:
  - `MergeTree` runs against a private object directory, which is unverified for `gitexec`;
  - the parent-tip read skips its fetch in a tent;
  - the orch's and the bench's code-store `lym fabric` writes refuse;
  - the `lym fabric` refusal is keyed on `LYM_CODE_STORE`.
  `webster-reset` asks the broker before the state lease. The plan-audit sentences are gone.
- F3: D6's rationale states the conflicting probe results per stage form, and the host-execution criterion pins each form. D7's bound states that any program a host git child runs inherits the write on objects.
- F4: D7 takes the push round lock, through a new `gitrepo` method because the lock is internal to `pushround.go`, and then the remote-refs lock. It reads origin's tip with `ListRemote`. The rationale is corrected, and the criterion gains the sent-but-not-tracked interleaving.
- F5: D7 names `internal/tenting/hostgitpolicy/grants.yaml`, its placeholders, `_tenter-git/`, its approval, and the broker's refusal while the policy is missing or unapproved. The private directory per operation is under the state dir. Open risks gains the tenter test-data question.
- F6: D3 names `LYM_WORKTREE`. D4 roots a hook's `add` there and compares by real path, and the shim criterion gains the subdirectory row.
- F7: D7 states the reset steps per mode. D6 writes a detached HEAD, and refuses a no-ref reset that git would turn into a move of another branch. The Decide criterion gains a `--soft` row and a symbolic-HEAD row.

No test was added or changed: the target is a decision record, so nothing was red-checked.

### Gate repair

The gate found D10's citation `gitrepo.MergeTree` unresolved: `MergeTree` is a method of `Repo`. D10 now cites `gitrepo.Repo.MergeTree`, the glyph `lym quarry glyphs internal/gitrepo` lists.

## Self-check

The four fork reports are saved beside this report. No fork created a throwaway repository.

- fix-consistency, MEDIUM, with fix-claims, MEDIUM, and fix-proposal, MEDIUM: dropping "other" made the keyed refusal cover the routed merge verbs. Fixed: "Every other", and the orch's other verbs are named in the bound and Open risks.
- fix-consistency, MEDIUM: D6's exemption sentence contradicted the new symbolic-HEAD rule. Fixed: the sentence carves the rule out.
- fix-consistency, MEDIUM: D7 wrote a detached HEAD unconditionally. Fixed: only while HEAD is detached.
- fix-consistency, LOW: D4's toplevel rule refused a hook's `add` from a subdirectory. Fixed: such an `add` is checked by its current directory.
- fix-consistency, LOW: D10's "before any git call". Fixed: "before any code-store write".
- fix-consistency, LOW: Turn 1's writer list was stale. Fixed: marked superseded.
- fix-consistency, LOW: D6's floor did not mention origin's tip. Fixed: D6 points at D7's re-read.
- fix-claims, LOW: "no push of the code store transfers" was too strong. Fixed: scoped to pushes through `gitrepo`, with a push from outside named.
- fix-way-forward, MEDIUM, with fix-proposal, MEDIUM: the origin read refused resets with no origin branch, or no origin at all. Fixed: D6's floor alone counts then, and a failed read names a retry and the host shell.
- fix-way-forward, MEDIUM: the host-git rows sat in the `gitrepo` tier. Fixed: they moved to a tier-1 tenter-driven criterion.
- fix-way-forward, LOW: the unapproved-policy refusal named only the approval. Fixed: it names copying the policy, then approving it.
- fix-way-forward, LOW: the symbolic-HEAD refusal had no way forward. Fixed: it names `git switch` or `git checkout --detach`.
- fix-way-forward, LOW: `webster-reset`'s ancestor-or-reflog refusal had no way forward. Fixed: it names the operator's reset from a host shell.
- fix-proposal, LOW: the `LYM_WORKTREE` compare was not by real path. Fixed.
- fix-proposal, LOW: a reset had no `stage_dir` value. Fixed: every operation gets its own private directory.

## Disputed

None.

## Deferred

None.

## Rulings

None.
