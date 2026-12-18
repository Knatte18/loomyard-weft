# Card gate passes renamed extensionless data files to go test as packages

`card-gate-extensionless-renames` · Note · bug, gate, webster, parsers

Imported from [issue #488](https://github.com/Knatte18/loomyard/issues/488).

## What happened

> The card lists extensionless data files (`neve-status`, the probe recordings) as renames.
> The gate passed each of them to `go test` as a package and failed tier0 on all four, with no change to the card's code able to clear it.
> The gate's cold fixer changed `internal/planparser` outside the card's targets; it is committed as `16: farm-packages-move (fix)`, and the installed `lym` does not hold it yet.

## Why it is abnormal

A card that renames data files cannot pass its gate, and only a change to lym's own parser cleared it.

## What to do

Confirm that the `internal/planparser` fix lands on main with a test for renamed extensionless files, so that only Go package targets reach `go test`.
Until the installed `lym` holds it, the failure recurs.

Provenance: lymnet-farm-layer/weaver-16-farm-packages-move-a1.md
