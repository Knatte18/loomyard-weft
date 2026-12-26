# Run each all_targets project on its own in a whole .NET test run

A whole run of a .NET test tier put every word of `gate.tiers.<tier>.all_targets` into one `dotnet test` command,
which takes one project or solution file.
A value naming two projects, as the example in `docs/dotnet-hub.md` does, therefore failed with `MSB1008`.

Under the `dotnet` scoper, a whole run of a tier whose command holds `{targets}` now runs once per word of `all_targets`,
as a call naming several test projects already does.
The run stops at the first project that fails.
`docs/dotnet-hub.md` states this, and when such a run can go to the farm.

## Design decisions

- **Options keep the value whole.**
  An option belongs to the target beside it,
  so a value holding a word that starts with `-`, or a slash switch such as `/p:Name=value`, still goes into one command.
  Such a value naming several projects still fails.
  An absolute path of one segment made of ASCII letters only, such as `/src`, reads as a slash switch too.
- **The green record counts a module's invocations together.**
  A pass is recorded as whole when the module's invocations together ran exactly `all_targets`, in order.
  Carrying a pass over an inert-only diff uses the same rule, and one whole entry drops every invocation of its module.
  The record's format is unchanged.

## To check

- A whole run over two real .NET test projects was not run.
- In `scopeInvocations` (`internal/gatecli/tiers.go`), check that `optionWord` catches every slash switch you use in `all_targets`.
  A switch it misses is split off as a target of its own,
  so the projects run without it and its own command can pass without running the intended tests.

## Merge danger

**Door:** two-way
**Blast radius:** gate
