# fabric remove after fabric checkout leaves the pair's own slug branch and records branches behind

`fabric-remove-leaves-branches` · Note · bug, fabric

## Seen

Imported from [issue #333](https://github.com/Knatte18/loomyard/issues/333).

1. `lym fabric add pr355-quasisteady` made the code branch `hanf/pr355-quasisteady` and the records branch `hanf/pr355-quasisteady-weft`, and pushed both.
2. `lym fabric checkout knut/quasisteadystate3` in the pair switched the warp to a colleague's existing remote branch and made the records branch `knut/quasisteadystate3-weft`.
3. `lym fabric remove pr355-quasisteady` deleted only the branches checked out at that moment: the local `knut/quasisteadystate3` and the local `knut/quasisteadystate3-weft`.
   It reported `remote_handed_off: true` and `remote_branch_deleted: false`.

Left behind:

- The local code branch `hanf/pr355-quasisteady` in the hub repository.
- The local and origin records branch `hanf/pr355-quasisteady-weft`.
- The origin records branch `knut/quasisteadystate3-weft`.

`lym fabric cleanup --remote` names none of these as candidates.
A comment on the issue first called this not a bug, since a background step had handed off the remaining deletions.
A later comment withdrew that: the branches were still there after the handoff and were deleted by hand with `git branch -D` and `git push origin --delete`.

## Idea

Removing a pair removes every branch the pair made, the slug's own code and records branches included, whatever branch is checked out at removal.
It never deletes a code branch the pair did not make, such as a colleague's pull-request branch; it did not here, which is correct.
