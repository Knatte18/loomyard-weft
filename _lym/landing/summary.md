# A new beam drops the account keys its beam.yaml forked with

A new beam's records branch forks from its parent's, so its `beam.yaml` started with the parent's own
`beam.account` and `beam.task_account`.
The account lookup read those as the beam's own settings,
so the beam stayed on the values its parent held at creation and ignored a later `lym claude account set` above it.

Now the beam's run removes both keys from the pair's worktree `beam.yaml` and commits that on its records branch
before it first marks the pair a beam.
The new beam then resolves its accounts from the places above it.
Other keys in the file are unchanged.

## Design decisions

- The drop happens in the `MarkBeam` seam the pawl run wires (`dropForkedAccounts` in `internal/loomcli`),
  and only while the pair's origin record is not yet marked a beam.
  A key set in a marked beam is its own and stays.
- A key set in the beam before its first mark is dropped too, since it cannot be told apart from the forked copy.
  That can happen only while the beam's setup is halted before the mark.
- A key held by the worktree's local override file is left alone, since that file wins over the worktree file.
- While the pair is unmarked, `beam.yaml` is committed even when there is nothing left to drop,
  so a removal whose commit failed is committed on the next attempt.
- The config change notice of a beam's landing no longer names `beam.account` or `beam.task_account`,
  neither their removal nor a value set later, as it already leaves out `beam.autonomy`.
  A task's landing still names the two account keys.

`docs/reference/claude-accounts.md` describes the new behaviour.

## To check by hand

- Beams already marked are not repaired: any that forked with the parent's account keys still hold them.
  In each such beam, remove the keys that nobody set for it on purpose,
  with `lym config beam --unset account --unset task_account`, naming only those keys.
- No end-to-end run of `lym beam create` followed by `lym claude account set` in the prime is recorded for this change.
  Confirm in a test hub that the new beam's `lym claude account show` follows the prime's new value.

## Merge danger

**Door:** one-way
**Blast radius:** beams

Reverting the commit does not restore account keys already removed from a new beam's `beam.yaml`.
