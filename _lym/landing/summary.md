# Record the step 3 rerun on cs and sbone: still red

Adds a research note on the rerun of step 3 of the third sandbox trial on `cs` and `sbone`, after the shipped agent policy moved to tenter v0.13.0.
The change touches documentation only.

## What changes

- New `docs/research/trial-step3-rerun-cs-sbone.md` records the rerun.
  Step 3 is red on both hubs: with the approved, shipped policy, every tented start is refused, so no agent ran.
  The tented drift capture, the tented `dotnet test` and a tented commit on `sbone` are still not shown.
- The cause is the write probe in `internal/tenting/writeprobe.go`.
  It prints a directory's identity only for a new entry at a missing path or a link, and `-` for a directory that exists.
  `writableOf` then counts the write without comparing identities.
  The policy grants write access to tenter's private home, an empty tmpfs per start,
  so the parent `git-shim` directory exists in the tent and the probe takes it for the host's.
  The refusal message says the approved policy is older than the shipped one, which is wrong: the approved policy is the shipped one.
  A hand-run start under `cs`'s approved policy showed different device and inode pairs for `.` and `git-shim` in the tent and on the host,
  and a file made in the tent was absent on the host.
- `docs/research/README.md` and `docs/research/area-trial-sandboxes-round-3.md` list the new note and carry its outcome.
- The note reports `shuttle.tenting` switched off again on `cs` and `sbone`, and the trial runs cancelled.
  It reports `lyt` switched off too: it uses the same policy file, so the same refusal is expected there, though no start on `lyt` was run.
  Turning `lyt` on again waits for the probe fix.

## Design decisions

- No repeat run was made, since it would meet the same check.
- A first halt, where `_bolt/_tenter` was not approved, is recorded as a missing precondition and not as the rerun.
- The probe fix is not part of this change.

## To check by hand

- The state directory itself is also among the paths the probe guards.
  The note expects a fix for the shim root alone to meet the same refusal there; that was not run.
- The `lyt` claim is an expectation, not a run result.
- Step 3 is still owed on `cs` and `sbone`, and `lyt` has tenting off, until the probe is fixed.

## Merge danger

**Door:** two-way
**Blast radius:** docs
