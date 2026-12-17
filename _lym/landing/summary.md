# tenting: probe read-only files without a process per file

The write probe of a tenter check start ran `ls` and two `chmod`s for each read-only file the user owns
beneath a guarded directory.
Git writes loose objects read-only, so the count of processes grew with the count of objects in a guarded store.
A drift baseline capture halted on every attempt because the check outlasted the capture child's start window,
with a guarded store of thousands of loose objects.
The process count as the cause comes from reading the probe script and was not timed in isolation.

The probe now starts no process per entry beneath a guarded directory.
The start window and the check's time limit are unchanged.

Closes #479

## Design

- `find` sorts the entries that may need a mode change by the owner bits to add (`w`, `wx` or `x`)
  and hands them over in batches.
  Each batch adds the bits with one `chmod`, opens each entry in the shell, and removes the bits with one `chmod`.
- The check's time still grows with the number of entries, since each one costs an open and any mode changes.
- A whole batch now holds the added owner bits at once.
  A check killed in between can leave them on every entry of the batch, which can be many loose objects.
- The bits to add and remove now come from `find`'s earlier mode test, not from an `ls` right before the `chmod`.
  If another process adds one of those bits in between, the batch's closing `chmod` removes it.
- The paths named to the check, and the directories holding links on the way to them,
  are still tested one at a time.
- The probe script moves from `tenting.go` to a new file, `writeprobe.go`.
- A new Linux test probes a directory holding one read-only subdirectory and another holding several,
  and requires the same count of `chmod` and `ls` runs for both.
  Its entries are directories only, so it does not cover read-only files such as loose objects.
  It skips when run as root.

## To check by hand

- The check has not been timed against a guarded git object store with thousands of loose objects,
  so it is unconfirmed that a drift baseline capture there now starts within its window.

## Merge danger

**Door:** two-way
**Blast radius:** tenting
