```yaml
lens: coverage
outcome: reported
```

Coverage lens: I checked each decision and acceptance criterion against the card and test that carry it, plus the critical branches. Seven findings: one BLOCKING, three MEDIUM, three LOW.

**Findings**

1. **BLOCKING — D3, Card 10 (`hubview-runs-owned-elsewhere`).** The card claims a run owned elsewhere is already read "from the fetched tip of its records branch"; the code disproves this whenever the run's task worktree stands on this machine, so the card ships a read of the local copy, against D3's "pushed records only".
   - Evidence: `internal/pairteardown/runread.go:283-287` reads the child with `childHere` when `pairHere` is true, and with `childOnOrigin` only when it is false, whoever owns the run.
   - `readRuns` also reads asks, the pull request and asking sessions through `pairOf` from the local pair (`internal/viewcli/runs.go:96-100`).
   - Card 10's `TestListHubs` row seeds the run through `seedHaltedRun`, which calls `hubforge.AddPair`, so the D3 tier1 criterion reads the local copy. It would pass even if the pushed records were never read.
   - Fix: for a run with `OwnedElsewhere`, read the child through `fabricengine.OriginRunStatus` (or `OriginRunRecordsFile`) and skip or redirect the `pairOf` reads. The test should hold a pushed status that differs from the local copy, or have no local pair, and assert the pushed one shows.

2. **MEDIUM — D9 criterion "refused before any child runs", Card 7 (`TestViewActions_CheckTheirArgumentsAndKeepTheVerbsRefusal`).** The planned assertions would still pass if a child had run and refused.
   - A 422 that names the slug is also what the verb's own refusal gives.
   - "`runproc.Owners` lists no record of that owner" also holds after a child ran, because Card 7's waiting goroutine removes the record through `runproc.Remove` once the child ends.
   - Fix: assert something only `checkAction` produces, such as its exact refusal text. Or assert that no outcome or flight was kept and `State.Outcomes` is unchanged, or that the server log holds no spawn line for the action.

3. **MEDIUM — critical branch (PATTERN-owner-machine), Card 10's `checkAction` refusal of an action on a run owned elsewhere.** No planned test reaches it.
   - Card 10's tests only render: `TestInboxPanel` checks the disabled forms, and `TestListHubs` checks the panel.
   - This guard keeps the view from starting `loom resume`, `pr-continue` or `batten cancel` on a run another machine owns. A break there can corrupt run state.
   - Fix: add one post to Card 10's `TestListHubs` row (for example `cancel` for the run owned by oslo) and want 422 with the owner's text and no outcome kept.

4. **MEDIUM — D1/D15, Card 11's mode switch (`awaitActionsAndEnd`).** The SIGTERM path bypasses D1's hold, and no test reaches it.
   - `awaitActionsAndEnd` reads `State.Actions` from outside the server, then sends SIGTERM.
   - Card 7's `lifecycle.check` holds only the replaced and idle exits. `watchServer` returns `exitStopped` on ctx end with no hold (`internal/hubview/run.go:281-283`).
   - So an action begun between open's read and the signal leaves its child running after the goroutine that waits on it is gone. Its `runproc` record also stays, against D1's "no child outlives the goroutine that waits on it". It breaks D15's "ends that server, once no action is in flight as D1's re-exec waits".
   - Fix: have the switch mark the server closing under the lifecycle lock (for example, SIGTERM treated as closing, then exit once no action is in flight) instead of relying on the client's poll.

5. **LOW — D9 "Each child runs in the worktree it acts on: the run's worktree for run verbs", Card 7's action table.** The card runs the run verbs `cancel`, `decision` and `answer` in the hub's prime, and states no reason for departing from the record.
   - `batten cancel <slug>` must run from the prime or a beam (`battencli/cancelcmd.go:57`), so the card should say that one departure is forced.
   - `loom decision add` and `parent-review answer` run in the task worktree without a slug (`loomcli/decisioncmd.go:44`, `loomcli/parentreview.go:355`), so they can follow the record.

6. **LOW — D8 "For a hub no farm machine is paired with the panel draws a one-line note", Card 9's `TestServer` row `FarmPanel`.** The row uses a hub with no `ReadFarm` seam (nil), not a hub whose `FarmFacts.Machines` is empty, so the note for an unpaired hub is never reached.
   - Fix: give the row a `ReadFarm` that returns facts with no machines. Or state on the card what a nil seam means.

7. **LOW — D9 "every lym session variable dropped", Card 7's `sessionEnvNames`.** The list leaves out `agentname.LymBinEnv` (`LYM_BIN`, `agentname/agentname.go:75`), one of the `LYM_*` session names the exploration found. The card should either list it or say why it stays.

**Decisions and criteria with no finding beyond those above**
- D1: Cards 7 and 8. Re-exec on the same port and token, the child in flight, the in-process write and the 409 are covered by Card 8's tier1 test and `TestLifecycle`.
- D8: Cards 2, 4 and 9. The throttle, the farm switch false then true, and placement `farm-first` are covered by Card 9's tier1 test.
- D9: Cards 1, 6, 7 and 9.
  - The strand variable dropped, the still-running item and the end action are covered by Card 9's tier1 test.
  - The anchor wait is covered by Card 6's `TestCommand_Anchor` and `TestChangeAnchor`.
- D10: Cards 3 and 8, with Card 8's tier1 test.
- D11: Card 7's tier1 test for A1 and A2, and Card 8's test for H5.
- D15: Card 11's `TestDevMode` and `TestViewOpen_SwitchesBetweenDevAndPlainServers`.
- D16: Card 9 keeps the Now layout alone.
- The Shared Decision that the board write lock holds every view `lym config` child is confirmed: in the prime every module's default layer is the hub file, written under the board lock (`internal/configcli/hubwide.go:190` and `:231-249`).

**Tool calls**
- `grep` of `internal/configcli` for layer selection and the hub commit: to check the board-lock claim, which my context lacked.
- `sed` of `internal/configcli/hubwide.go` and `configcli.go`, plus `grep` of `internal/configreg`: for the default-layer and commit code paths the claim rests on.
- `grep` of `internal/pairteardown/runread.go` and `internal/runfsm`: for how a run owned elsewhere is read and judged.
- `sed` of `internal/pairteardown/runread.go:275-292`: for the local-versus-origin choice of the child record.
- `grep` of `internal/loomcli/parentreview.go`: to confirm that the verb refuses an answer to an ask that is not the run's latest, which Card 7's test relies on.
