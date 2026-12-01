# fabric remove after fabric checkout leaves the pair's own slug branch and records branches behind

`fabric-remove-leaves-branches` · Note · bug, fabric

Imported from [issue #333](https://github.com/Knatte18/loomyard/issues/333).

## Seen

1. `lym fabric add pr355-quasisteady` made the code branch `hanf/pr355-quasisteady` and the records branch `hanf/pr355-quasisteady-weft`, and pushed both.
2. `lym fabric checkout knut/quasisteadystate3` in the pair switched the warp to a colleague's existing remote branch and made the records branch `knut/quasisteadystate3-weft`.
3. `lym fabric remove pr355-quasisteady` deleted only the branches checked out at that moment: the local `knut/quasisteadystate3` and the local `knut/quasisteadystate3-weft`. It reported `remote_handed_off: true` and `remote_branch_deleted: false`.

Left behind:
- The local code branch `hanf/pr355-quasisteady` in the hub repository.
- The local and origin records branch `hanf/pr355-quasisteady-weft`.
- The origin records branch `knut/quasisteadystate3-weft`.

`lym fabric cleanup --remote` names none of these as candidates.

## Expected

Removing a pair removes every branch the pair made, the slug's own code and records branches included, whatever branch is checked out at removal.
It never deletes a code branch the pair did not make, such as a colleague's pull-request branch.
It did not delete it here, which is correct.

## Workaround

None yet: the leftovers are deleted by hand.

## Issue comment, 2026-11-30

Not a bug. fabric remove handed the remaining branch deletions to a background step (remote_handed_off: true), which deleted hanf/pr355-quasisteady, hanf/pr355-quasisteady-weft and knut/quasisteadystate3-weft shortly after. The branches were checked before that step ended.

## Issue comment, 2026-11-30

Reopened: the closing comment was wrong. The branches were still there after fabric remove and were deleted by hand with git branch -D and git push origin --delete. That is the workaround until this is fixed.