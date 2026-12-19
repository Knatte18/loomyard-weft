---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/battencli/inprocess.go:84
    summary: The diff gates only the catch-up and verdict fetches of an in-process pass, while the board entry asks that a running pass's own git and GitHub calls be held; the record has no Added after Discussion entry or ruling that accepts the narrowing
    fix: "Leave the code in place and defer this finding to the run's parent. The change description's Not covered section names the calls that stay unheld: the driver's board sync, the hand-back records push, the owner pre-flight's pull, the catch-up's machine registration, and the board pull and owner claim before wiring. Only the parent can accept that narrowing, with lym loom decision rule, and the follow-up board task dobby-pass-gate-remaining-calls already exists. That ruling lies outside the fixer's write surface."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: _lym/landing/summary.md:40
    summary: "The Land row's in-process pull (internal/battencli/land.go:107, fab.Pull(fabricengine.EnvSyncOptions()), admitted process-wide in lockWeftForReplay at internal/fabricengine/pull.go:647) carries no pass gate and is missing from the change description's Not covered list"
    fix: "In _lym/landing/summary.md, add to the list in ## Not covered the Land row's pull, through fabricengine's Fabric.Pull and its process-wide admission in lockWeftForReplay. The other choice is to carry c.networkContext() into that seam: Fabric.Pull would need lockWeftForReplay to admit through opts.Context with pauserecord.AdmitContext, and its fabric handles would need gitrepo.NewContext. That path is unverified: I did not read how Fabric builds its handles."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/codetipsettle.go#fetchFailure
    summary: A pass cancelled while a pause holds its catch-up fetch is misreported, either as an unreachable origin, which sends the dobby into an origin wait, or as a local repository to fsck once the pause has lifted
    fix: "In fetchFailure (internal/fabricengine/codetipsettle.go), return fetchErr unchanged before the ListRemote probe when errors.Is(fetchErr, context.Canceled). In fetchRunForCatchUp (internal/battencli/catchup.go), return err unwrapped when errors.Is(err, context.Canceled), before the ErrOriginUnreachable wrap. The cancel then reaches catchUpFailure's default branch and is no PassExitOriginWait. Both files need the context import; catchup.go already has it."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/gitexec/hostgate.go:195
    summary: The host probe that a remote call runs while it waits out a host wait still passes only the installed gate through pauserecord.Network, so a pass's probe goes out during a pause unheld and unmarked, and its doc's claim that a pause holds it no longer holds for a pass
    fix: "Thread the call's context from runCoreWithin (internal/gitexec/gitexec.go:301) into awaitHost, into the probe closure at hostgate.go:177, and into hostProbe and probeHostWithLsRemote. Then make probeHostWithLsRemote call pauserecord.NetworkContext(ctx, subcommand(args)) and return false on its error. The hostProbe var and the setter at hostgate.go:85 change signature to take ctx, and the awaitHost call at hostgate.go:69 passes context.Background(). Unverified: the test callers of that setter, which I did not read, need the new signature too."
  - id: F5
    severity: MEDIUM
    class: scope
    origin: lens:code-correctness
    location: internal/pairteardown/handover.go:151
    summary: In PushRun's TakeoversError loop, the HandOver of each pending takeover builds a RunPush without Context, so a pass's catch-up push that meets another run's takeover hands it over outside the pass's gate, though the change description says a hand-over goes out under it
    fix: "At internal/pairteardown/handover.go:151, add Context: push.Context to the RunPush literal passed to HandOver."
  - id: F6
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/battencli/inprocess.go#gateNetworkCalls
    summary: No test catches a break of the pass wiring the fix adds (gateNetworkCalls, networkContext, PassGate); the tests pin pauserecord and gitexec alone, so a pass that stops carrying its gate, the bug this task fixes, passes every test
    fix: "Add one test in internal/battencli, in package battencli at the integration tier the catchup_integration_test.go fixtures use, over a hub from copyHub(t, hubforge.Shape{Anchor: \".\"}). Give a battenCLI receiver an inProcess of &inProcessPass{ctx: ctx, stop: cancel}, call gateNetworkCalls(h.Location, \"some-slug\"), then call pauserecord.NetworkContext(c.networkContext(), \"fetch\") with no pause live. Before done runs, assert that pauserecord.ListNetOps over the hub's pause record lists one marker with Slug some-slug. Add a row where inProcess is nil: networkContext then carries no gate. Unverified: that the copied hub passes preflight.BoardLymPresent and hubgeom.PauseGeometry."
  - id: F7
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:46
    summary: The change edits the tier0 test TestTierPurity_UntaggedTestsSpawnNothing in cmd/lym, which the latest passing verify call did not run, and the change description does not name it among what was not run
    fix: "In _lym/landing/summary.md under ## To check by hand, add a bullet naming TestTierPurity_UntaggedTestsSpawnNothing as not run, with the call lym gate test --tier 0 ./cmd/lym -- -run '^(TestTierPurity_UntaggedTestsSpawnNothing)$'."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/githubclient/transport.go:66
    summary: RoundTrip's new early return on a gate error does not close req.Body, which the http.RoundTripper contract requires on errors too
    fix: "At internal/githubclient/transport.go:66, close req.Body before returning, when it is not nil: if req.Body != nil { req.Body.Close() }."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-gitrepo-client-boundary.md:122
    summary: The remote-refs lock bullet still says the process's network calls all pass the gate at once while it holds the lock, but an admission now belongs to its gate, carried or installed
    fix: "In pattern/PATTERN-gitrepo-client-boundary.md, rewrite the bullet at lines 122-124 to say that the taker passes the pause gate its handle's context carries, else the process's, before it takes the lock. Until the release, the calls through that same gate pass at once."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gitrepo/pushround.go:67
    summary: TryHoldPushRound's doc still says it passes the process's pause gate, though tryHoldCommonDirLock now admits through the handle's carried gate first
    fix: "At internal/gitrepo/pushround.go:67, replace the line with the wording the diff gave TryHoldRemoteRefs: before it takes the lock, it passes the pause gate the handle's context carries, else the process's, and it stays admitted until the release."
  - id: F11
    severity: NIT
    class: consistency
    origin: handler
    location: docs/overview.md:2294
    summary: The overview says a pause holds the network git and GitHub calls of a pass's catch-up and verdict fetches, but those paths make no GitHub call
    fix: "At docs/overview.md:2294, change \"the network git and GitHub calls of its catch-up and verdict fetches\" to \"the network git calls of its catch-up and verdict fetches\"."
---

### [MEDIUM] The pass's gate covers only its catch-up and verdict fetches, and no ruling accepts that

**Location:** `internal/battencli/inprocess.go:84`

**Issue:** The board entry's Seen names a running pass's own git and GitHub calls, all of them.
The diff carries the gate into the catch-up (Bolt pull, run fetches, owed pushes, hand-over) and the code-tip verdict fetch only.
The change description lists the calls that stay unheld and points to a follow-up, the board task `dobby-pass-gate-remaining-calls`.
The decision record has no `Added after Discussion` entry and no ruling for this narrowing, so only the parent can settle it.

### [MEDIUM] The Land row's pull is missing from the Not covered list

**Location:** `_lym/landing/summary.md:40`

**Issue:** `internal/battencli/land.go:107-118` pulls through `fab.Pull(fabricengine.EnvSyncOptions())`.
Its admission is the process-wide `pauserecord.Admit` in `lockWeftForReplay` (`internal/fabricengine/pull.go:647`), so in a dobby with no installed gate it goes out unheld and unmarked.
Neither the change description's list nor the follow-up task names it.

### [MEDIUM] A cancel of a held catch-up fetch is reported as an unreachable origin or a corrupt repository

**Location:** `internal/fabricengine/codetipsettle.go#fetchFailure`

**Issue:** The gate wait's error from `gitexec.go:307-310` wraps `context.Canceled` and is no `*GitError`, so `IsTransportFailure` is false and `fetchFailure` asks origin again.
While the pause stands, that probe fails with the same cancel, and `fetchRunForCatchUp` wraps the error in `ErrOriginUnreachable`.
`passExitCode` (`drive.go:152`) then returns `PassExitOriginWait`, and the dobby owes a catch-up (`passes.go:679`) and records an origin stop (`starts.go:758-785`).
Once the pause has lifted, the probe answers, and the error wraps `ErrFetchFailedLocally` with a `git fsck` way forward.

### [MEDIUM] The host probe ignores the carried gate

**Location:** `internal/gitexec/hostgate.go:195`

**Issue:** `runCoreWithin` waits out a host wait through `awaitHost` before its gate wait, and that wait probes the host with `ls-remote` through `pauserecord.Network`.
`awaitHost` takes no context, so a pass's probe passes only the installed gate, and the dobby installs none.
The probe's doc says it passes the network gate "so a pause holds it as it holds any remote call", which is false for a pass.

### [MEDIUM] PushRun's pending-takeover hand-over drops the context

**Location:** `internal/pairteardown/handover.go:151`

**Issue:** The `TakeoverError` branch at line 141 passes `push` whole, context included.
The `TakeoversError` loop builds `RunPush{PrimeRecords: true, BackoffSleep: push.BackoffSleep, Notifier: push.Notifier}`, which has no `Context`.
A catch-up push from a pass that meets another run's takeover therefore hands that run over outside the pass's gate.

### [MEDIUM] No test pins the pass wiring

**Location:** `internal/battencli/inprocess.go#gateNetworkCalls`

**Issue:** The new tests cover `pauserecord`'s carried gate and one gitexec remote call through it.
Nothing drives `gateNetworkCalls`, `networkContext` or `tendercli.PassGate`.
The behaviour broke before, since this task exists to fix it, and a pass that stops carrying its gate breaks no test.
The change description's To check by hand section says so, but that is no test.

### [MEDIUM] A changed tier0 test that was not run is missing from the change description

**Location:** `_lym/landing/summary.md:46`

**Issue:** The rubric's `## Changed tests left unrun` names `TestTierPurity_UntaggedTestsSpawnNothing` in `cmd/lym`, which this diff edits through `bannedTokens`.
The change description does not name it among what was not run.

### [LOW] RoundTrip leaks the request body on a gate error

**Location:** `internal/githubclient/transport.go:66`

**Issue:** A request held by a pause whose carried context ends returns `nil, err` without closing `req.Body`, which breaks the `http.RoundTripper` contract for a request with a body.

### [LOW] The rule background still describes a process-wide admission

**Location:** `pattern/PATTERN-gitrepo-client-boundary.md:122`

**Issue:** The bullet says "its network calls all pass the gate at once until it releases the lock".
After the diff, an admission on a carried gate passes only the calls under that gate, and a process admission passes none of them.

### [LOW] TryHoldPushRound's doc names only the process gate

**Location:** `internal/gitrepo/pushround.go:67`

**Issue:** The diff updated `TryHoldRemoteRefs`'s matching line but left this one.
Both lock through `tryHoldCommonDirLock`, which now admits through `r.callContext()`.

### [NIT] The overview names GitHub calls the catch-up never makes

**Location:** `docs/overview.md:2294`

**Issue:** The catch-up and verdict fetch paths make git calls only.
The carried gate reaches GitHub requests only through a request context that carries it, and no pass request does yet.

## Rejected

- The Land row's `LandedOnOrigin` as an ungated network call (code-scope): `Fabric.HeadOnOrigin` (`internal/fabricengine/warpforward.go:33-38`) reads `CurrentSHA` and `IsAncestor` against the local origin-tracking ref, which is no network call.
- The Land-row gap at BLOCKING (code-scope): it is one more item of the narrowing F1 defers to the parent, so it is kept at MEDIUM. Its fix is to list it, or to carry the gate to it.
- `pauserecord/doc.go` naming the dobby as a `PATTERN-code-conventions` violation: the line explains what kind of work `WithGate` serves, and states no rule other code must follow.
- The `bannedTokens` and `gitexecEntryPoints` edits as a loosened check: tokens match whole names, `RunWithin` no longer exists, and the guard at `cmd/lym/tierpurity_test.go:143` forces a token for every exported run function.
- `hubCodeTipDeps` passing `context.Background()`: it serves the dobby's own run views (`internal/battencli/dobbyreads.go:353`), which must stay ungated, not a pass.
- Process-wide `Admit` calls inside fabric verbs that a carried admission wraps, such as `coalesceFlagged` under `PushPairAnchored`: in a dobby with no installed gate they wait for nothing, and the carried admission's marker covers the verb's calls in flight.
- Capture order of `c.networkContext()`: `wireCatchUpSeams`'s closure and `hubRunVerdict`'s method value read it lazily, and `refuseByAct` runs in `battenPreRun`, after `wire`.
- Marker collisions between concurrent passes: in-flight and waiting markers are named by pid and a per-process counter (`internal/pauserecord/hold.go:505,573`).
- `PassGate` lacking `ExemptAll` and `Defer`: a run's own batten process gets neither, since `heldByPause` holds a run process and `Defer` serves only detached children.
- Merge danger: the diff changes no record format, config meaning or outward push, so `two-way` holds, and `pause` names the module the change can break.
