```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the board entry's goal points, and each goal point to the changes that build it.

**Decisions.** The answer key is the decision record alone. It has no `Added after Discussion` entries and no `## Rulings` section. The goal points are:
- **G1**: run the tented smoke flows as one broad flow over one hub, one tenter approval and one daemon, each check a step of that flow.
- **G2**: fold the other test files' narrow tests into a few broad tests per family.
- **G3**: cut fixed waits, such as keep-warm cap waits, to the test seams the code already has, or give them one.
- **G4**: drop logged measurements that assert nothing.
- **G5 (Acceptance)**: the package runs within the default 60 s budget in tier2 on its own, with no `package_budget_exempt` entry. It keeps coverage of the broker path, the merge steps on the host and git through the shim.

**Per change**
- **C1. The three rigs become one flow.** In `smoke_broker_test.go:649-926` the top test gains `approveHostGitPolicy` and `loadedCapFor` for the writer, Master and driver roles, plus two subtests. In `smoke_broker_hostruns_test.go:207-213` and `smoke_broker_gitshim_test.go:19-24` the rig tests become `check…` step functions, and the file headers are reworded. Traces to G1 and G5.
- **C2. The git steps count served operations as differences** (`smoke_broker_gitshim_test.go:78,85`). Forced by C1, since the daemon log now holds the earlier steps' lines.
- **C3. The top test is renamed** from `…ReachesReedOnlyThroughTheBroker` to `…ReachesTheHostOnlyThroughTheBroker`, with its new doc comment (`smoke_broker_test.go:639-649`). Forced by C1, since the test now covers host git and merge steps as well as reed.
- **C4. `TheShimsFigures`, `shimFigureRuns`, `timedCommitScript`, `medianOfRuns` and `timedCommit` are removed** (base gitshim file, old lines 205-330). Traces to G4.
- **C5. `brokerKeepWarmCap` drops from 5 s to 3 s** (`smoke_broker_test.go:57`). Traces to G3: it shortens the cap through the cap's existing config and stamp seam.
- **C6. `brokerPollTick` becomes `smokePollTick`** in `smoke_helpers_test.go:476-481`, and `awaitPane` now polls every 200 ms instead of every second (`smoke_helpers_test.go:489-500`, `smoke_broker_test.go:608`). Traces to G3 for the poll's fixed sleep. The constant's move is forced by `awaitPane` sharing it.
- **C7. The tier0 tests are folded into one test per family:**
  - `TestGoClient` (`goclient_test.go`)
  - `TestHookVerbDecisions` (`hookread_test.go:13-23`)
  - the failed-read case moves into `TestSlackBridge_RelayPostReady` (`slackbridge_test.go:79-89`)
  - `TestHubTenting` (`tenting_test.go:21-39`)

  Traces to G2.
- **C8. The end-to-end paragraphs of `pattern/PATTERN-strand-broker.md:112` and `pattern/PATTERN-tent-git-writes.md:221-224` are updated.** Forced by C1 and C3, since the old test names went stale.

**Per decision**
- **G1**: built by C1, with C2 and C3 forced by it.
- **G2**: built by C7. The package's other test files already hold one or two top-level tests each, so nothing is left to fold.
- **G3**: built by C5 and C6.
- **G4**: built by C4.
- **G5**: built by C1 and C4.
  - The diff adds no `package_budget_exempt` entry, and a grep finds none for `internal/creelcli`.
  - The handler's tier2 run timed the package at 59.367 s, inside the 60 s budget.
  - The merge steps and the git-shim steps still run as subtests (`smoke_broker_test.go:920-925`).

**Findings:** none. Every change traces to a goal point or is forced by a traced change, and every goal point has a change that builds it.

Tool calls:
1. Grepped the `func Test` count of each `internal/creelcli` test file. My context held the folded files but not `daemon_test.go`, `hubdirectory_test.go` or `readtext_test.go`, so I needed it to confirm G2 leaves no unfolded family.

I created no throwaway repository.
