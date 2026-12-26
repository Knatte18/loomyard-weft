```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness lens over this round's fix, which changed docs only (no code, signatures or tests).

Inputs traced: the CA1502 steps on a repository with nested `Directory.Build.props` and gated build properties, the farm sentences against `farmBar`, `placeTier` and `placeUnsendable`, and the slug edits (no defect).

1. **LOW.** `docs/dotnet-hub.md`, `Where the gates run`: "Any other run fails when no farm can take it" and "so it fails when no farm can take it" are too wide.
   - With a linked peer that runs nothing for this machine or blocks it, `ChoosePeer` answers `PeerNotFarming` or `PeerBlocksUs` (`lymnet/farmcore/peers.go:52-55,101-108`).
   - `RunBar` then answers `BarNoPeer` (`lymnet/farmcore/placement.go:99`), and `placeRun` runs the tier locally instead of failing it (`internal/gatecli/farmroute.go:150-155`). This holds for `farm` and for Finalize.
   - The same happens with no peer linked.
   - "A tier the farm does not take" covers this only if a reader takes it to mean the peer setup as well as the tier's shape, and `## Tiers` names only shape cases.

2. **LOW.** `docs/dotnet-hub.md`, `First threshold`: the measuring build `dotnet build --no-incremental` drops the properties `gate.build` passes.
   - The guide's own example is `dotnet build Models.sln -m -p:RunSlowTests=true -p:RunBaseline=true` (`## The build step`).
   - Code that only those properties compile gives no CA1502 warning, so the value read can be too low and `gate.build` then fails at severity `error`.
   - Running the `gate.build` command with `--no-incremental` added would measure what the gate compiles.

3. **LOW.** `docs/dotnet-hub.md`, after the XML block: "so a project with a nearer one never reads a file at the root" does not hold when the nearer `Directory.Build.props` imports the one above it, which is a common MSBuild pattern. "Imports only the nearest" is true of the automatic import alone. This rests on MSBuild behaviour; I did not check it in a file here.

No further tool calls, and no throwaway repository created.
