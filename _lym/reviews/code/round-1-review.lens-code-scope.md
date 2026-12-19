```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Map each change in the diff to a Goal point of the board entry, and each Goal point to the changes that build it.

**Decisions.** The record has no `Added after Discussion` entries, so the Goal points are the list.
- G1: carry the pass's slug and context on the call's context.
- G2: `pauserecord.Network` and `Admit` read the carried gate ahead of the installed gate's slug.
- G3: the carried gate reaches the `gitexec`, `githubclient`, `gitrepo` and `fabricengine` callers.
- G4: the gate wait ends when the pass's context ends, so a cancel frees a held pass.
- G5: the dobby's own loop stays ungated.
- G0 (from Seen, the outcome the Idea serves): a running pass's own git and GitHub calls are held and marked in flight under a pause.

**Changes and the decision each traces to**
- C1 `pauserecord` `WithGate`, `carriedGate`, `gateFor`, `NetworkContext`, `AdmitContext` and per-gate admissions (hold.go, doc.go): G1, G2, G4. The new `*Context` functions sit beside `Network` and `Admit` because those take no context; this is a faithful reading of G2, not a departure.
- C2 `pauserecord` `Gate.covered` refactor: forced by C1.
- C3 `gitexec` `RunGitContext`, `RunContext`, `RunWithinContext`, the ctx threaded through `runCore`, and the hold error (gitexec.go, doc.go): G3, G4.
- C4 removal of `RunWithin`: forced by C3. Its one caller moved to `RunWithinContext`, so it would be test-only code (PATTERN-test-only-code).
- C5 `gitrepo` `NewContext`, `callContext`, and the context-taking admissions in remoterefslock.go and pushround.go: G3, G4.
- C6 `fabricengine` `SyncOptions.Context`, `Bolt.Pull`, `PushPairAnchored`, `FetchPairTips`/`FetchRecords(ctx)` and `snapshotReader.network`: G3.
- C7 `githubclient` transport using `NetworkContext(req.Context())`: G3.
- C8 `pairteardown` `RunPush.Context` into `PushRun` and `HandOverOwnedElsewhere`: G3 (it carries the gate to the fabric callers).
- C9 `tendercli` `PassGate` and the `processGate` extraction (gate.go, doc.go): G1. The extraction is forced by `PassGate`.
- C10 `battencli` `inProcessPass.ctx/network`, `gateNetworkCalls`, `networkContext`, `HubCatchUp(ctx)`, `wireCatchUpSeams`, `fetchRunForCatchUp`, `pullBoltForCatchUp`, `pushOwedForCatchUp` and `hubRunVerdict(network)`: G1, G0 (catch-up and verdict fetches only).
- C11 `beamcli/dobbydeps.go` and `adoptcli/deps.go` passing `context.Background()` to `HubCatchUp`: G5, and forced by C10's signature change.
- C12 `battencli/codetipsettle.go` `FetchPairTips(context.Background(), …)`: forced by C6's signature. It is the dobby's own read through `dobbyreads.go:353`, so it also serves G5.
- C13 blank-line removal in `arm.go` and the one-line `HubCatchUp` call in `dobbydeps.go`: forced by the file-length ratchet (`filelength_test.go:28,31`), as the fix commit says.
- C14 `cmd/lym/tierpurity_test.go` bannedTokens and `gitrepoboundary_test.go` gitexecEntryPoints: forced by C3/C4 (the guard at `tierpurity_test.go:143`).
- C15 test call sites updated in `catchup*_test.go` and `catchuppush_integration_test.go`: forced by C10.
- C16 new tests in `hold_test.go` and `gitexec_unix_test.go`: test C1 and C3 (G2, G4).
- C17 `docs/overview.md`: forced by C10.

No change lacks a trace. No unrequested scope.

**Decisions and the changes that build them**
- G1: C1, C9, C10.
- G2: C1.
- G3: C3, C5, C6, C7, C8.
- G4: C1, C3, C5.
- G5: C11, C12.
- G0: partly, through C10 (catch-up and verdict fetches). The remainder is unbuilt; see findings 1 and 2.

**Findings**

1. BLOCKING · scope · `internal/battencli/land.go:107-139`
   - The Land row's in-process network calls carry no context and no pass gate, and the summary's "Not covered" list leaves them out. These are `Pull` (`fab.Pull(fabricengine.EnvSyncOptions())`, through the process-wide `Admit` in `lockWeftForReplay`, `pull.go:647`) and `LandedOnOrigin` (`fab.HeadOnOrigin`).
   - The follow-up task `dobby-pass-gate-remaining-calls` names only "board sync, records push, owner pull and registration". So under a pause, these calls of a running pass still go out unheld and unmarked, against G0, with nothing recording or deferring them.
   - Evidence: `land.go:107-118,130-139`; `_lym/landing/summary.md` "Not covered".
   - Fix: carry `c.networkContext()` into these seams through `SyncOptions.Context` / a context-carrying handle, or add them to the change description's "Not covered" list so the parent can rule.

2. MEDIUM · decision · `internal/battencli/inprocess.go:84-102`
   - The diff builds G0 only for the catch-up and the verdict fetch. The summary states that the driver's board sync, the hand-back records push, the owner pre-flight's pull, the machine registration in the catch-up, and the board pull and owner claim before wiring still go out unheld and unmarked, "filed as a follow-up".
   - The board holds task `dobby-pass-gate-remaining-calls` (depends_on this task). The record has no `Added after Discussion` entry or ruling accepting the narrowing.
   - Evidence: `_lym/landing/summary.md` "Not covered"; `decision-record.md` (no amendments); `lym board list` entry T2.
   - Fix: leave the code in place and defer to the run's parent. Only the parent can rule the narrowing in with `lym loom decision rule`, and that is outside the fixer's write surface.

No throwaway repositories created.

Tool calls:
1. Grepped battencli for imports of GitHub-using packages, plus shedtransient and pullrequest contexts. Needed to trace whether an in-process pass reaches GitHub; the manifest had only the importer list.
2. Grepped battencli wire.go, land.go and parentlock.go for landingshed/pullrequest calls and `context.Background`. Needed to find the pass's in-process call sites.
3. Grepped land.go for GitHub calls and contexts, and read its header. Needed to find out what the Land row runs in process.
4. Read `land.go:95-160` for the Land row's `Pull` and `LandedOnOrigin` seams, which the manifest lacked.
5. Ran `lym board list` to check the claimed follow-up exists and what it names. The board listing was not in context.
