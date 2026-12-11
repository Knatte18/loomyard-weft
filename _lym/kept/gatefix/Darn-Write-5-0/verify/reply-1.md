# Gate fix reply

## Fixed

- `internal/loomcli.TestWire_EverySeamFilled`: `c.env.Landing.Tented` was nil after `wire()`.
  `Env.Landing` is assembled outside `wire()`, and `internal/loomcli/landingdeps.go` already fills `Tented`,
  so the field is now listed in `intentionallyNil` with the reason the other `Landing` seams carry.
  Commit `1ae2fe115`, with a `Loosened-Check` trailer for the added entry.

## Left

None.

`lym gate test --gate darn-write` exited 0 after the commit.
