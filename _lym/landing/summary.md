# Run gate, verify, drift and deploy commands outside tenter

Loomyard is dropping tenting, and this change removes the tent around the code that lym itself runs.
No code run of lym enters a tent any more, whatever `shuttle.tenting` says.
That covers:

- gate tiers and build steps;
- a card's Verify lines;
- drift steps;
- the hardener's dev deploy;
- the rename check, the format step and the unused-import removal.

Each run keeps the command, environment, limits and output it already had with tenting off.
With `shuttle.tenting` on, these commands now run with the user's own reach.
The switch and the wrap around LLM sessions stay as they were.

## What is gone

- `CodeRunConfinement` in `internal/shuttleengine` and `CodeRunConfiner` in `internal/hubgeom`,
  with the parameters and fields that carried a confinement through the packages that run commands.
- The refusals that served only the wrap, such as the gate's refusal of a checkout the tent could not reach.
- What only these runs used in `internal/tenting`: `LineWithEnv`, `TentNames` and the second result of `RowTentSettings`.
- The tests, doc passages, pattern passages and stencil text that described the removed part.
  Assertions that also hold for LLM sessions moved to the session tests.

## Design decisions

- **`internal/langtable/tent.go` stays.**
  Its per-language settings also serve tented LLM sessions and `lym machine restore-bytes`.
- **`internal/verifytree` is unchanged.**
  It never wrapped a command; it only strips the git shim's variables.
- **Code runs still drop the git shim from their environment.**
  They did so with tenting off too, and a run started from a tented session needs it.
- **No config key is retired.**
  None served only this wrap, so a hub's existing config loads unchanged.
- **`GOTOOLCHAIN=local` and `-mod=readonly` stay** on the Go calls that set them.
- **The strand broker's use in `internal/gatecli/farm.go` is untouched.**

## Not run

No test has been run on this change.
`go vet` is clean on every package that imports a changed one, and `cmd/lym` builds.
A gate run and a hardener deploy on a hub with `shuttle.tenting` on are worth trying by hand.

## Merge danger

**Door:** two-way
**Blast radius:** gate
