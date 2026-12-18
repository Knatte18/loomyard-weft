# Name unrun nested Go modules, pin extensionless renames, end a test race

Three fixes in the test-runner command's code in `internal/gatecli`, with a test in `internal/planparser`.

## A nested Go module left unrun is named

On a hub whose language row takes no Go extras, such as `none`, a tier run of the root module ran none of its nested Go modules, and nothing said so.
A run could pass with a nested module's tests never run.

The modules that a tier module's `go.mod` replaces with a directory inside it are now read under every language row.
Under a row without Go's extras, a whole run, or an explicit target at or under such a module, prints one line per tier on stderr.
The line names the modules that stay untested and says to set `gate.scoper` to `go` to run them.
A call run with `-C` runs in that directory alone and reaches no nested module, so it prints no line.
The lines print once the plan can no longer refuse the call, so a refused call still prints its refusal alone.

Closes #489

## Extensionless renames reach `go test` as their directory

The fix that counts an extensionless file target for the directory above it is already on `main`, with edit and create cases.
`TestCardPackages` now also holds a Rename row whose new sides are extensionless files.
That row shows that only the Go package above those files reaches `go test`.

Closes #488

## The farm-lost placement test no longer hangs

`TestPlaceTier_FarmRequestLostWithTheFarm` could hang until its timeout.
In its refusing case, a periodic farm read could come before the run read the failed request.
That read used up the fake farm's one up reading.
Every later reading was then a refusal stamped now, so the kept-off run waited out a redial grace that never ran out.

- The fake farm now refuses on one reading only, and after that it is up on a connection newer than the request.
  Whichever read comes first, the run judges the failure brief and asks again.
  The normal order still sends the late refusal through the code that rereads the farms after a failure.
- The test runs under a ten-second context, so a missed event fails it quickly instead of blocking.
- The redial signal now reads and drops every line after the first, so no write to it can block the run.

Closes #486

## Design decisions

- The note reuses `scopeInvocations` with the unrun modules standing in as nested ones.
  So "reaches" means exactly the invocations the `go` row would have made, and the rule has one definition.
- The new behaviour depends only on whether the row takes Go's extras, read through `GoExtras`, and never on a row's name.

## To check by hand

- On a hub with the `none` row and a replaced nested module, run tier0 whole and read the new stderr line.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
