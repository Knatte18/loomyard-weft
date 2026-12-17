# Probe read-only files beneath a guarded directory with no process each

A check of a tenter start runs a shell script that reports which guarded paths the started program could write.
Beneath a guarded directory, `find` picks out each entry the user owns whose mode denies the write,
since changing the mode could open it.
For each such entry the script ran `ls -ldL` to read its mode and then `chmod` twice, to add and then restore the owner bits.
Git writes every loose object read-only, so a store of 5196 loose objects cost over fifteen thousand processes.
The check then outlasted the 30 s start window of the drift capture child, and Drift-Baseline halted on every attempt.

## The change

- `find` now sorts the owner-read-only entries by the owner bits a mode change has to add,
  using `-perm` tests in place of `ls`:
  `w` for a file, and `wx`, `w` or `x` for a directory.
  The classes match the old `ls` patterns, a setuid bit without execute counting as a missing search bit.
- `find` hands each class over in batches through `-exec ... {} +`.
  The shell of a batch adds the bits to the whole batch with one `chmod`,
  tests each entry with an open, and restores the bits with one more `chmod`.
  A batch costs one shell and two `chmod` runs, whatever its count of entries.
  Each entry costs one open and no process.
- The shell no longer exits at the first writable entry of a batch: it stops testing and restores the batch's modes first.
  Entries that need no mode change go through the same walk with no bits and no `chmod`.
- The top-level paths of a check still go through `opens` one at a time, unchanged.
- The probe script and its doc comment move from `tenting.go` into `internal/tenting/writeprobe.go`.
  `tenting.go` sat at 998 lines, and the longer script would have put it over the 1000-line cap.

## Design decisions

- While a batch's tests run, the bits are added to the whole batch at once, not to one entry at a time.
  The probe's lock already keeps every other check of the user from reading those modes, and the probe changes no content.
  A check killed mid-batch can leave owner bits added on that batch, as it could before on one entry;
  the doc comments of the script and of `Confinement.Check` say so.
- The capture's start window is left as it stands.
  With no process per entry, the check no longer grows by processes with the store's loose object count.

## Tests

`TestConfinement_CheckStartsNoProcessPerReadOnlyEntry` puts counting `chmod` and `ls` wrappers first on `PATH`.
It checks a guarded directory whose path leaves no room under Linux's `PATH_MAX` for the probe's file,
once with 1 read-only subdirectory beneath it and once with 16.
No mode change opens those subdirectories, as none opens a store tenter denies, so the probe tests every one.
It asserts that nothing is reported writable, that every subdirectory keeps its mode,
and that the two runs start `chmod` and `ls` the same number of times.
The test sets `PATH`, so it does not run in parallel.
The deep-directory builder of `TestConfinement_CheckProbesWrites` becomes the shared helper `makeDeepDir` for both tests.
That test still pins that a mode change opens a read-only file beneath a directory, and that the mode is restored.

## Merge danger

**Door:** two-way
**Blast radius:** tenting
