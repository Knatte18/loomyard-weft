---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "D6 has the engine read every reflog value through gitrepo.Repo.Reflog and pass them to the verdict, instead of the verdict reading them as proposed: the Constraint keeps D6's verdict in fabriccore with no git or I/O (PATTERN-fabric-core). The evidence lines cite internal/gitrepo/pushdestination.go:147, where the update-ref call sits, not :146."
  - id: F2
    disposition: fixed-differently
    reason: "D7 names refs/remotes/origin/HEAD's reflog only in the two-repository layout and expires each named reflog with --expire=never --expire-unreachable=now, not every reflog of the store with --all: in the one-repository layout origin/HEAD follows the code branch and holds no board history, and --all would also drop unreachable entries of every task branch's reflog. The bound also says that HEAD's entries go only when no ref reaches them."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "The proposed bound, 30 days after the fetch that moved past the entry, is wrong: gc.reflogExpireUnreachable counts an entry's age from its own timestamp, the fetch that recorded the last-held tip, and gc --auto at a pair removal expires reflogs too (fix-proposal lens probe). D6 states that bound instead. The reflog fact and its evidence went in as proposed."
  - id: F8
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed-differently
    reason: "The verdict reads the last-held tip's effective day from the chain that ends at that tip, not from the read chain as proposed: D2's rule derives a commit's day from its own predecessors, and on a Bolt meeting a squash the read chain of D3 is another machine's."
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
---

# Round 1 fixer report — discussion

## Changes

`_lym/discussion/decision-record.md`:

- F1: D6's first bullet reads the last-held tip from every value of the tracking ref's reflog, read by the engine through `gitrepo.Repo.Reflog`, and states the evidence that a push entry truncates the existing read (`push.go:430`, `pushdestination.go:147`, `rewrite.go:43`).
  The D6 tier0 table gains the row for the squashing machine's own realign, and the tier1 flow test gains the outcome that the first clone ends level with origin's new tip.
  D5 step 4 and the plan writer's note name the existing `gitrepo.Repo.UpdateRemoteBranchLeased`.
- F2: D7 adds `refs/remotes/origin/HEAD`'s reflog in the two-repository layout, with the 20036 pin, the expiry command and its bound.
- F3: the gc Constraint states the observed prune and cruft-pack result with its pin; the Open risks gc line says the objects go at the first full gc once their pack is over a day old.
- F4: D7's bound says the objects leave a store only at a pair removal's compaction; the Open risks gc line names the machine that removes no pair.
- F5: D5 step 1 runs `fabricengine.Bolt.Pull` after the owed push; step 2 aborts only on a Bolt still diverged, which D4 retries.
- F6, F10: D3's verification compares each folded commit's tree with its group's last commit, and each later commit's message, author, committer and dates.
  D2 and D3 give each rebuilt commit its source's author and committer; the rebuild-speed Constraint records the `M 040000 <tree> ""` stream shape and its probe.
- F7: D6 states the reflog fact with its evidence and the expiry bound described in the dispositions.
- F8, F11: D6's twin bullet replays only for a Bolt with local commits; the move covers a twin or a folded day with nothing local, states the baseline's day coverage and where the effective day comes from.
  The D6 acceptance row names both move cases.
- F12: D8 records a line only when the outcome changes within the day, keeps the last outcome beside the per-hub stamp, and states the bound; Scope and the dobby criterion match.
- F13: the dobby criterion names a tier0 test in `internal/dobbyengine` through the `Deps` seams, a new field for the fabric verb and `Deps.RecordEvents` for the event write.
- F14: the Open risks gc line says origin keeps the objects until the host's own garbage collection.
- F15: the `git count-objects -vH` sentence moved from the first Constraint to support-log Turn 3.

`_lym/discussion/support-log.md`: Turn 3 carries the moved `count-objects` sentence (F15).

No test was added or changed, so no red-check applies.

## Self-check

- fix-consistency, LOW, D3's check leaves out the committer: fixed, D3 now compares committers too.
- fix-consistency, LOW, "They" in Turn 3 points at the moved sentence: fixed, the sentence moved after "They moved the design."
- fix-claims MEDIUM and fix-proposal MEDIUM (merged), D6's 30-day bound counts from the wrong fetch and leaves out `gc --auto`: fixed, D6 counts from the fetch that recorded the last-held tip and names gc full or `--auto`.
- fix-claims, LOW, D7's bound is inexact for HEAD's reflog: fixed, the bound says HEAD's entries go only when no ref reaches them.
- fix-proposal, MEDIUM, `origin/HEAD` holds no board history in the one-repository layout: fixed, D7 names it only in the two-repository layout.
- fix-way-forward, MEDIUM, a `fabriccore` verdict cannot call `gitrepo`, so the new tier0 row is inert: fixed, the engine reads every value and passes them to the verdict, and the row feeds values ending in the push of S.
- fix-way-forward, LOW, D8 names no store for the previous outcome: fixed, kept beside the per-hub stamp, and the day's first attempt always writes.
- fix-way-forward, LOW, `Deps` has no verb or event seam: fixed, the criterion names a new `Deps` field for the verb and the existing `Deps.RecordEvents`.

Every fork returned a report. Only the fix-proposal fork created a throwaway repository, `.scratch/gitcheck-fix-proposal`, and it reported removing it; `.scratch` holds no `gitcheck-` entry.

## Disputed

None.

## Deferred

None.

## Rulings

None.
