# Measure what a language's cold restore sends, with no operator step

Adds `lym machine restore-bytes --language <row> <dir>`.
It runs a language's restore command in a fresh checkout with an empty agent cache and reports the bytes sent per host,
so the shipped `session_bytes` budget of 1 048 576 can be judged against real restores.
Measuring this through a hub's own tent needs the operator to approve a changed policy and then the original again;
the verb needs no approval and reads or changes no hub's tenter config.

`docs/benchmarks/cold-restore-bytes.md` holds the results for TypeScript, C# and Go.
Every restore measured sends under a sixth of the shipped budget.
It proposes 262 144 for TypeScript, 131 072 for C# and 1 048 576 for Go; the shipped policy is unchanged.

## Design

- The restore is confined by the process's own Landlock restriction.
  It may write only the checkout, the measurement's run and temp directories and the null device,
  and may connect over TCP only to an in-process tenter proxy.
- The proxy takes the shipped agent policy's ports, hosts and budgets in log mode, without the daily budget.
  A budget passed is reported and the restore goes on.
- The restore cannot read lym's credential directory, older token files, gh's hosts file or fnm's npm config files.
  Every other file the user can read stays readable, the user's own keys included.
  Run from inside a tent, the verb withholds nothing itself and leaves that to the outer tent.
- A language row's new `tent.restore` names the restore command; `go`, `dotnet` and `typescript` have one.
  `dotnet` restores with `-m:1`, since MSBuild's worker nodes need sockets in `/tmp`, which the restore may not write.
- The restore's output stays in `<dir>`.
  The run and events directories are temporary and lym removes them when the verb exits;
  what that removal cannot delete, such as Go's read-only module cache, is left to a later sweep.

## To check by hand

- UDP, DNS lookups included, is neither fenced nor counted (`internal/restorebytes`).
  A restore can send data that way that the figures do not show.
- The figures taken under the machine user's own home were not taken under an agent's private home,
  which exposes fewer user config files (`docs/benchmarks/cold-restore-bytes.md`, Method).
- The events file sits in a directory outside the restore's write rules, so the restore cannot alter its own figures
  (`restoreRequest` in `internal/machinecli/restorebytes.go`).
  No test attempts that write.
- The C# proposal rests on an estimate of about 31 000 bytes for a multi-node restore, which was not measured.
  The largest measured C# restore, one node, sent 20 511.
- The figures are one run each, all on the machine `neve`, and `lym-csharp` was restored from its `dotnet/` directory.
  `lym-sandbox-onerepo` declares no module and sends nothing, so the Go figure comes from LoomYard's own `go.mod`.

## Merge danger

**Door:** two-way
**Blast radius:** `machine`
