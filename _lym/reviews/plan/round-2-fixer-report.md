---
dispositions:
  - id: F18
    disposition: fixed-differently
    reason: "Host merge-in no longer calls resolveMergeSources, fetches only on the common-dir handle with --no-write-fetch-head, and has the proposed symlink row. The one difference: a continue or an abort does not re-pick a single ParentTip. HostMergeFacts takes SourceOnParent over both the local and the origin ref, since a commit landed on the local parent after a merge-in of origin's tip would make a re-pick refuse a legitimate conflicted merge."
  - id: F19
    disposition: deferred
    reason: "Parts 1 and 2 of the finding are fixed; part 3 needs the parent, and F19 carries F2, deferred last round too. Git opens its own files during a host run, so no card can make those opens refuse a symlink. A host run's records commit and records push therefore append reflogs and write files through any link the tent planted in the records worktree, its git dir or the records store's logs. The same holds in the code store for the reflog appends of the host's ref moves and merge-source fetch, since the agent policy at this worktree's HEAD grants the tent write on its logs directory. D7 says every tent-writable path a gated run reads or writes outside the confinement is opened without following a symlink. To close this the parent records one of two decisions: accept git's own writes, plus the records push's own lock, exclude and bookkeeping files, as an exception to D7's no-follow rule (card 12 states the records half as a bound), or require that host git be confined there too, which is a new design and goes back to Plan-Write."
  - id: F20
    disposition: fixed-differently
    reason: "PairPush and RunPush gain RecordsBranch instead of a RecordsOnly flag plus a separate branch. The push takes that branch by name and refuses with push_error when the records HEAD names another. A rejected push is also not replayed, since the replay follows HEAD."
  - id: F21
    disposition: fixed-differently
    reason: "HostResetRefusal is split: HostResetHeadRefusal judges HEAD before the host git is opened, and HostResetRefusal judges the two later reads, so no rule reads a fact not yet read. Two more refusals the engine would have decided moved to card 6 as well: the missing parent branch of card 8 and the records HEAD check of F20."
  - id: F22
    disposition: fixed
  - id: F23
    disposition: fixed
---

# Fixer report: plan review, round 2

`lym loom validate-plan` answers ok after the last edit, with one informational finding (a new unit on card 5).
No test was run or red-checked: the round changes plan text only.

## What changed

- **F18** (cards 8 and 6): host merges pick the parent tip on the common-dir handle and fetch nothing in either worktree.
  Card 8 names the two parent refs and adds the records `FETCH_HEAD` symlink row.
  That git writes `FETCH_HEAD` through a link is unverified, as the review said; dropping the fetch is sound either way.
- **F19** (cards 12 and 8): `RemoteOnlyCommitsOf` passes `--no-write-fetch-head`, with a symlink row.
  `NewWrappedGit` asks git for every read `gitrepo` would answer through go-git.
  Card 8 adds `commitRead.readWarpHead` as an edit target, and `UseHostRecords` now takes the own branch.
  Card 12's bound now covers the records commit beside the push.
- **F20** (card 12): the records push sends the pair's records branch by name.
  The review left open whether `PushRebaseFree` can name a branch.
  It cannot, and `PushBranch` takes the same path with the branch named (`pushPlainWithRetry` reads HEAD only for an empty branch).
  Card 12 adds a records-HEAD row and a second records branch in its fixture.
- **F21** (cards 6, 7, 8, 12): the host runs' refusals are `fabriccore` rules with `tier0` rows.
- **F22** (cards 5, 11, 14): the `tier0` tests write their repository layouts by hand.
  Card 14 had the same gap as the two the review named.
- **F23** (card 17): each tented call carries `LYM_CODE_STORE` and `LYM_WORKTREE`,
  and each gated subtest asserts a recorded broker run.
- The overview's card 6 line and records-side decision follow these changes.

## Self-check

- fix-consistency, LOW (card 8, who sets the merge source): fixed.
- fix-consistency, LOW (card 12, bound reads against the no-follow opens): fixed, one fault with fix-claims 2.
- fix-claims, MEDIUM (card 12, bound omits that the named branch can be sent where the flow would hold it back):
  fixed by stating it in the bound.
- fix-claims, MEDIUM (card 12, bound contradicts the sync's no-follow opens): fixed.
- fix-claims, LOW (card 5, `dotgit.Read` does not read `HEAD`): fixed.
- fix-affected-set, LOW (card 12, `PushRun` still derives a code ceiling from the code worktree): fixed.
- fix-proposal, LOW (card 8, a re-picked parent tip can refuse a legitimate merge): fixed, as under F18.

## Disputed

None.

## Deferred

- **F19, part 3**: needs the parent's decision; see its `reason` above.

## Rulings

None.
