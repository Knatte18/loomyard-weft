# Remove dead runs' subordinate-id trees in the cleanup temp sweep

A killed own-user farm test can leave a directory under the shared temp root that is owned by a subordinate id, with mode 0700.
The user can neither list nor empty it, so every `lym cleanup --apply` on the machine failed on it
until someone removed it by hand.

On Linux, the temp sweep now removes such a tree itself.
When removing a dead run or session directory is denied permission,
it runs `unshare --map-auto --map-root-user rm -rf` on that directory.
Off Linux the denial is reported as before.

## Design

- `lymtemp` starts no process.
  The new `Root.SweepRemovingDenied` takes the remover from its caller, and `cleanupcli` supplies it from per-platform files.
- The remover is tried only on a directory the sweep already judged dead, and only after a permission error.
  Where `unshare` fails, for example on a host that maps the user no subordinate ids,
  the report holds both the denial and that failure.

## To check by hand

- Check that the door under Merge danger is not two-way:
  `lym cleanup --apply` now deletes trees it could not delete before (`sweepUserTemp` in `internal/cleanupcli/segments.go`),
  and a revert does not bring them back.

## Merge danger

**Door:** one-way
**Blast radius:** cleanup
