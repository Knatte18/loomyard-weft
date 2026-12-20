# A beam bring-up addresses its own orch strand when reed lists none

When reed listed no orch strand, `lym beam start` named it `<shortname>:orch`, also inside a beam.
The beam bring-up therefore withdrew and released creel steps on the prime orch's name.
The unlisted name now comes from `orchroute.FixedStrandName`,
which answers `<shortname>:<slug>:orch` for a beam and `<shortname>:orch` for the prime.
A listed strand still goes by its listed name.

Design decisions:

- The name comes from `orchroute.FixedStrandName`, not `orchroute.StrandOf`.
  `StrandOf` answers an empty name when the orch state records no strand, as on a first bring-up,
  and can answer a name reed stored for a recorded strand.
  This path runs only when the listing holds no orch strand, so the worktree's fixed name is the one wanted.
- The refusal for a missing shortname record is now the one `FixedStrandName` returns.
  It still names `lym fabric shortname <shortname>`, but no longer adds "then run `lym beam start` again".

`TestOrchInBeam` now pins the creel calls of a beam bring-up to the beam's own orch name.

To check by hand:

- The missing-shortname refusal test: the row in `TestStart_Refusals` (`internal/orchcli/start_test.go`) stubs the name lookup,
  so it shows only that an unformable name stops the start.
  The real refusal and its way forward are asserted in `TestAsker` (`internal/orchroute/asker_integration_test.go`).
  Check that the two together cover what the old row did.

## Merge danger

**Door:** two-way
**Blast radius:** orch
