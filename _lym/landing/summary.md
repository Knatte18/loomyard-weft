# Report the second rerun of tenter trial step 3

Adds `docs/research/trial-step3-rer-1b9c97-decisions.md`, step 3 of the third sandbox trial run again on `cs`, `sbone` and `lyt`
now that the write probe no longer counts writes into tenter's private home.
It also updates the preambles and index entries of the two earlier studies this run acts on.

The report's results:

- No tented start was refused.
- `sbone` and `lyt` committed and landed tented; `lyt` also passed its tier0 tests, 33 of 33, inside the tent.
  `sbone` declares no test tier, and neither hub has drift on.
- `cs` is red: the drift capture, the commit and `dotnet build` passed in the tent,
  but the shipped policy's `network.local_tcp: deny` refuses the loopback bind vstest needs, so no .NET test ran.
  Its change did not land.
- Its findings that ask for a decision are the local TCP denial, a `session_bytes` overrun reported on `cs`,
  the step still owed on `cs`, and whether `sbone` and `lyt` keep tenting on.

`shuttle.tenting` is left on in `sbone` and `lyt` and is off in `cs`, whose cancelled run keeps its worktree pair.
No code changes.

## Merge danger

**Door:** two-way
**Blast radius:** docs
