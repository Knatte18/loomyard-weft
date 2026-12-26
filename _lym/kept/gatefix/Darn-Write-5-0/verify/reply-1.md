Fixed: `TestWire_RecipeSeams/a_tapestry_seed_fills_every_seam_but_the_listed_ones` (`c.env.Landing.WokeRecently` nil after `wire()`).
`wire` leaves all of `Env.Landing` to `wireLanding`, so `Landing.WokeRecently` is now in `intentionallyNil` in `internal/loomcli/wiring_seams_test.go`, with the reason the other `Landing.*` entries carry.
Commit 443da96cb, with a `Loosened-Check:` trailer for the added entry.

Checks: `lym gate test ./internal/loomcli` and `lym gate test --gate darn-write` both finished with no failure.

Not run: the gate notes that the branch touches `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` in `cmd/lym`, which `--gate darn-write` does not run.
It is not in the report and my edit does not reach it.

Left: none.
