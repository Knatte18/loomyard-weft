```yaml
lens: guard-reach
outcome: reported
```

Guard-reach review of the plan's guards, refusals and branches. The archived cards were reviewed earlier, so this pass weighs card 10's new routing and refusals most heavily.

**Findings**

1. **MEDIUM — card 10 (orchcli routing) and card 6 (batten cancel): `wireCLI`'s in-process reed is still reachable on paths that skip `commandOf`.**
   - Card 10 routes only `commandOf`'s persistent pre-run through `wireTented`.
   - `BeamDown` and `BeamUp` call `wireCLI` directly, which builds `reedengine.New` (`internal/orchcli/cli.go:273`). Neither function passes through that pre-run.
   - They are called from:
     - `internal/battencli/cancelcmd.go:433` (`BeamDown`), inside the same cancel verb that card 6 says becomes a broker `end`.
     - `internal/loomcli/pawlwiring.go:131` (`BeamUp`) and `:230` (`BeamDown`). loomcli is a Scope package.
     - `internal/beamcli/cli.go:428` and `:533`.
     - `internal/adoptcli/deps.go:143` and `holdcheck.go:342`.
   - A tented caller on any of these paths reaches the socket and fails on D7's refused grant, instead of going through the broker or refusing with the host shell named.
   - Card 11's note counts `orchcli/cli.go:273` as routed, so it names none of these paths.

2. **LOW — card 10 (reedcli `remove`): the broker's scope refusal that the card describes cannot occur on this path.**
   - The card says a tented remove of another slug's strand "comes back as the broker's refusal naming the scope rule".
   - But `brokeredStrandOps.RemoveStrand` first looks the GUID up in the broker's listing, and that listing already holds only the caller's scope (D4).
   - So an out-of-scope GUID is never found, `StopStrand` and the broker's `end` are never called, and the error the caller sees is the adapter's own not-found.
   - The card's description of that error, and its way forward, describe a refusal the caller never gets.

**Guards checked and reachable**

- reedcli pre-run refusal of attach, window, server and button verbs: reachable from a tented pane.
- reedcli `remove --detach` and `--recursive` refusals: reachable.
- `MarkRetiring` and `Down`: fail-loud wiring guards. `down` is refused in the pre-run and `--detach` in `removeCmd`, so neither is reached.
- areacli `attach-client` and `place-window` refusals: reachable.
- orchcli pre-run refusal of `watch`, `move-account` and `remote-control-on`: reachable.
- orch tented `spawnWatcher` refusal: reachable through `status` → `restartWatcher` when a strand is tracked and live but its watcher is dead.
- `brokeredOrchStrands.AddStrand` and `ReplaceStrand` wiring guard: holds. Their only callers are `ensureRunsStrand` (`internal/orchcli/runs.go:105`, `:109`), which only the bring-up calls (`start.go:565`), and the other `spawnWatcher` site (`moveaccount.go:172`) sits behind the refused `move-account`.

**Tool calls**
- Grepped orchcli for `strands.AddStrand`/`ReplaceStrand`/`spawnWatcher` callers and the repository for `orchcli.BeamDown`/`BeamUp` callers: my context did not show who reaches `wireCLI` outside `commandOf`.
- Read the caller of `ensureRunsStrand` and `internal/loomcli/pawlwiring.go:120-135`: needed to confirm that the AddStrand guard is reached only from the bring-up, and to see where the pawl reaches `BeamUp`.
