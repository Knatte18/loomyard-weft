```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I traced each function and branch the diff adds or changes with concrete inputs.

**Functions and branches traced**

| # | Function or branch | Case run | Verdict |
|---|---|---|---|
| 1 | `sandboxhub.Permits` | `ly:some-task:darn` writing `lyt`, list `[cs lyt]` → true | correct |
| 2 | `sandboxhub.Permits` | `""`, `ly:orch` and an unparsable name such as `foo` → `Parse` fails or no slug → false, no read | correct |
| 3 | `sandboxhub.Permits` | `ly:some-task:darn` writing `ly` (its own hub) → false, no read | correct |
| 4 | `sandboxhub.Permits` | target `""` → false | correct |
| 5 | `sandboxhub.Permits` | `sandboxesOf` returns an error → false, and the error is passed on | correct |
| 6 | `sandboxhub.Permits` | orch thread `ly:t:orch` writing a listed hub → true | correct; it is also lifted from the config refusal, which refused it before |
| 7 | `sandboxhub.RunMayWrite` | written hub with no `.lym-shortname` → `ReadShortname` gives `""` → false, nil | correct |
| 8 | `sandboxhub.RunMayWrite` | written hub has an invalid shortname → `usableShortname` warns and gives `""` → false | correct |
| 9 | `sandboxhub.RunMayWrite` | two hubs on the machine record shortname `lyt` (for example a stray clone) | the target is never resolved against the machine record, so both pass; see finding F1 |
| 10 | `recordedSandboxes` | `UserStateDir` fails → wrapped error | correct |
| 11 | `recordedSandboxes` | `hubregistry.Open` fails (it never does) → wrapped error | correct |
| 12 | `recordedSandboxes` | owner not recorded → `Lookup`'s "no hub … way forward: run lym creel inbox" error is wrapped | correct; the message shape is F2 |
| 13 | `recordedSandboxes` | owner shortname held by two hubs → `Lookup` refuses → error | correct |
| 14 | `recordedSandboxes` | `creel.yaml` malformed → `LoadConfig` error, wrapped with the key name | correct |
| 15 | `recordedSandboxes` | `creel.yaml` absent → template → `[]` → not permitted | correct |
| 16 | `recordedSandboxes` | `Dirs{Board}` only → stacks the hub base file alone, so no worktree, local or machine layer can widen the list | correct |
| 17 | `boardcli.sessionOf` | location nil (`--board-path`) → nil check → `refuseTaskCreation` refuses | correct, fails closed |
| 18 | `boardcli.sessionOf` | location set → the closure is built lazily and nothing is read until a creation write | correct |
| 19 | `boardengine.checkTaskCreation` | operator or triage strand → nil before the check is read | correct |
| 20 | `boardengine.checkTaskCreation` | run agent, two new tasks, check permits → nil after the first | correct, since the permit is per session |
| 21 | `boardengine.checkTaskCreation` | run agent, note write only → the check is never called | correct |
| 22 | `refuseTaskCreation` | check nil → original refusal | correct |
| 23 | `refuseTaskCreation` | check false → original refusal | correct |
| 24 | `refuseTaskCreation` | check true → nil | correct |
| 25 | `refuseTaskCreation` | check errors → refusal with the cause appended after the way-forward clause | wording issue, F2 |
| 26 | `boardengine.New` / `Config.SandboxOwnerRun` | passed through; zero value nil → refused | correct |
| 27 | `configcli.hubWriteRefusal` | empty strand → skips the sandbox check → prime check | correct |
| 28 | `configcli.hubWriteRefusal` | slug strand, `sandboxWrite` true → falls through to `IsPrimeWorktree`, so a non-prime cwd is still refused | correct |
| 29 | `configcli.hubWriteRefusal` | slug strand, false → refusal naming `creel.sandbox_hubs` | correct |
| 30 | `configcli.hubWriteRefusal` | slug strand, error → refusal (nil error), cause embedded mid-message | F2 |
| 31 | `configcli.hubWriteRefusal` | `IsPrimeWorktree` fails after a permit → error returned, write refused | correct |
| 32 | `realHubWriteGuard` | wires `sandboxhub.RunMayWrite` and the strand from the environment; reached from `runConfig`, `runMenu`, `runPreset` and `reconcileDefaultLayer` | correct |
| 33 | `creelconfig.Config.SandboxHubs` and template | template `[]`; hub value `[lyt cs]` | correct |
| 34 | `TestLoadConfig` assertion | `len` mismatch, or `DeepEqual` when non-empty; template row gets `[]` against nil `wantSandboxes` → passes as intended | correct |
| 35 | `TestPermits` | the `owner != "ly"` check fires only when the list is read; every reading row uses `ly:` | correct |
| 36 | `TestRunMayWrite` | the `zz` session → `Lookup` error → `wantErr`; a bare path → false | correct |
| 37 | `TestDispatchLayers` new permitted row | `prime: true` with a HEAD, objects and refs fixture → `IsPrimeWorktree` lists the main worktree in-process through `dotgit` | correct; no spawn unless the ref storage is unknown |

**Findings**

F1 — LOW, `design`, `internal/sandboxhub/sandboxhub.go:53-55`
The written hub's identity is its own `.lym-shortname` alone and is never checked against the machine record of hubs.
So any hub on disk whose Bolt record reads a listed shortname is granted the writes, such as a second clone, a hardener's in-worktree hub or a test hub.
The owner side gets `Lookup`'s duplicate refusal and the target side gets none.
That contradicts the package doc's claim that a shortname resolves per machine to one hub beside the owner (`sandboxhub.go:13`).
Evidence: `RunMayWrite` reads only `fabricengine.ReadShortname` (`sandboxhub.go:54`); `hubregistry.Lookup` refuses duplicates (`hubregistry.go:130-137`) and is used only for the owner (`sandboxhub.go:68`).
The guard is documented as one against mistaken writes, which bounds the severity.

F2 — LOW, `consistency`, `internal/boardengine/taskguard.go:139` and `internal/configcli/hubwide.go:123`
When the sandbox check fails, both refusals embed the cause next to the "way forward:" clause.
The cause from `hubregistry.Lookup` carries its own "way forward: run lym creel inbox in that hub once" (`hubregistry.go:134`).
- On the board, the cause is appended after the board's own way-forward clause (`taskguard.go:139`), so that clause is no longer trailing and the message holds two clauses.
- In config, the cause sits mid-sentence before the trailing clause (`hubwide.go:123`), again giving two clauses.

The way forward that fixes the cause, making the owning hub recorded or its `creel.yaml` readable, is not the one the message ends with.

No other correctness defects found.

Tool calls: none; I made no throwaway repository.
