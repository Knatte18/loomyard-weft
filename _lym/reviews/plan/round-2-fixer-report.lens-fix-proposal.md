```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out (F21, F22, F23, and the F24 ruling with F25), and build cases where they go wrong.

Findings:

1. MEDIUM. Card 2, `TestCloneReset_CountsTheEditorFilesAsLyms`: the order of the two branches destroys the fixture the second branch needs.
   - The card runs the `--reset` clone with `&amp;Workspace` installed first. That clone passes the hub-work refusal, so it goes on to reset the hub, which tears down and re-clones it.
   - The ignored `.vscode/settings.json` and `.vscode/tasks.json` are then gone. "The same clone" run afterwards with the builder unset therefore has no work to name, and the refusal branch cannot fail as written.
   - The nil-builder branch, which refuses and leaves the hub untouched, has to run first. Otherwise each branch needs its own hub.
   - Evidence: card 11 and `clone.go` reset the standing hub after `checkResetTarget`, and `hubWorkOriginLacks` passes only when no work remains.

2. MEDIUM. Card 8, the new `TestAddFlow` row "a judge error that is an `*ErrRemoteLeftover` (`errors.As`)" is in the wrong package for its type.
   - `ErrRemoteLeftover` is declared in `internal/fabricengine` (`internal/fabriccli/fabric.go:526` uses `fabricengine.ErrRemoteLeftover`).
   - `TestAddFlow` is a tier0 `internal/fabriccore_test` row over a made-up snapshot. To build that value it would have to import the engine, and D12's rationale keeps the engine out of tier0 core tests.
   - What the row needs to show is that the kept error value comes back unchanged. That needs only `errors.Is` on a plain error value set in the facts.
   - The `errors.As` identity of `*ErrRemoteLeftover` belongs in an engine test, such as the kept `TestAdd_RetriesOriginProbesThatFailInTransit` family or `TestAdd_WiresJunctionsEagerly`.

3. LOW. Card 2, `TestFabricVerbsRegenerateHubWorkspace` and `TestRegenerateHubWorkspace_WritesTheBuiltFiles`: under D13's build-first order, the hubs these tests copy are built with no builder installed, so they hold no hub workspace file.
   - Rows carried over unchanged can rest on the clone's own write. `RecordsAWriteOnlyWhenTheBytesChange`'s comment "The clone already wrote the file" says so.
   - `CheckoutRefusedByADirtyWeftRegeneratesNothing` and `PreFlightRefusalsRegenerateNothing` assert no file exists. On such a hub that holds before the verb runs, so those assertions pass trivially unless the row first makes the file exist after the install, for example with a regeneration.
   - Evidence: card 2 says a nil-builder regeneration "writ[es] and remov[es] no workspace file", and the moved rows call `removeWorkspaceFile`, which assumes a file was there.

4. LOW. Card 3, the `TestWorktreeSeam_CloneAndPullVerbs` clone rows may not be buildable over heddle's real seam.
   - The card names the one known `Made` failure: an event whose excluded paths miss the file targets.
   - The clone builds that event from fabric's own exclude config, so a test cannot provoke the failure without hand-shaping fabric's state. The clone-verb subtest's "failing seam" half may have no reachable heddle state.
   - The card marks this unverified but gives no fallback. If no state exists, the moved subtests cannot be written, and the card should say what happens to them then.
   - Evidence: `internal/heddleengine/seam.go` `Made` fails only on a render error or when nothing was written while targets stayed unwritten (`seam_test.go`'s `MadeNamesTheWarningsWhenItWritesNothing`).

No tool calls made beyond my context.
