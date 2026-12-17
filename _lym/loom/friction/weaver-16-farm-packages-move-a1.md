Card gate of 16-farm-packages-move: renamed data files read as Go packages

The card lists extensionless data files (`neve-status`, the probe recordings) as renames.
The gate passed each of them to `go test` as a package and failed tier0 on all four, with no change to the card's code able to clear it.
The gate's cold fixer changed `internal/planparser` outside the card's targets; it is committed as `16: farm-packages-move (fix)`, and the installed `lym` does not hold it yet.
