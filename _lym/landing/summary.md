# Stop counting writes into tenter's private home as host writes

With `shuttle.tenting` on and the shipped agent policy approved, every tented start was refused:
the start check reported `~/.local/state/lym/git-shim` as writable by a session.
The write landed in tenter's private home, a writable tmpfs that holds the directories leading to bound grants,
and nothing was written on the host.
The write probe compared a file inside the tent with the host's only where a write made a new entry.
A write of an existing guarded path, or of something beneath it, counted without that comparison.

## What changes

- The probe prints the device and inode of every file it finds writable,
  and the check drops a write when both sides read an identity and the two differ.
  A write whose identity either side cannot read still counts.
- The walk beneath a guarded directory runs even when the directory itself is writable,
  since a host directory can be bound beneath a private one.
- The walk reports each writable entry instead of stopping at the first.
  A batch that holds a writable entry now runs `stat` at least twice,
  and each further writable directory in it costs one more process, to remove the file made there.
- The walk skips the start's own account directory, which the policy grants for writing on purpose.
  Nothing beneath that directory is judged by the walk.
- The refusal of a writable git path no longer says the approved policy is older than the shipped one.
  It says the two differ, and asks for `lym selfreport create` from a host shell where the approved one is already the shipped one.

## To check by hand

Run a tented start on `cs` and on `sbone` with a build of this change, and confirm that neither is refused.
That is only the precondition for step 3 of the third sandbox trial,
which `docs/research/trial-step3-rerun-cs-sbone.md` records as still owed.
The step still has to show a tented drift capture, a tented `dotnet test` and a tented commit on `sbone`.

## Merge danger

**Door:** two-way
**Blast radius:** tenting
