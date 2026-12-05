---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmroute.go#rerunOnLocalSlots
    summary: A local slot acquire that fails for a reason other than cancellation prints a JSON error envelope to the call's stdout through acquireSlot's output.Err, while the call goes on and later prints its own result, and the void cause drops the error text.
    fix: "In rerunOnLocalSlots, pass acquireSlot a local bytes.Buffer as its out writer in place of e.out, so no error envelope reaches the call's stdout. When the lease is nil and e.ctx.Err() is nil, return the cause \"it took no slots on this machine: \" followed by the buffer's text trimmed of whitespace; keep the plain cause when the context was cancelled. acquireSlot (internal/gatecli/run.go) takes out as an io.Writer, so the call compiles unchanged otherwise."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/farmserve/scheduler.go:78
    summary: drainRefusal, the refusal every queued and later lease of a draining server gets, still says the server drains because a server of another handshake version starts, which is wrong for a slot-count drain.
    fix: "Change drainRefusal's middle clause to \"since a farm server of another handshake version or slot count starts on the farm machine; \", keeping its opening and its way forward."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: docs/gate-farm.md:194
    summary: The operator doc still says a running server keeps its count and a new count takes effect only at its next start, which the diff makes false for `lym gate farm start` with another gate.farm.slots.
    fix: "Replace the sentence at docs/gate-farm.md:194 with one stating that `lym gate farm start` starts the farm's server while the connected farm offers another count than a gate.farm.slots above 0 names; the running server then drains, ending once its active runs have, and the new server serves with the new count. Keep the clause that the restart after an update keeps the count the server started with."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/farmserve/handoff_integration_linux_test.go:84
    summary: The join subtest starts the first server with 1 slot, which equals the default count a start without -slots resolves on any machine of fewer than 16 threads, so no test fails if a start that names no count drains the running server again, the defect commit 3825caa fixed.
    fix: "In the ASecondStartJoinsItsPairingToTheRunningServerAndExitsLeavingItsLiveRun subtest, start the first server with farmkit.ConnectFarm(t, binary, DefaultSlots(runtime.NumCPU())+1, lymbin.StartFarm), importing runtime; the file is in package farmserve, where DefaultSlots is visible. The second start keeps passing no -slots, so a handoff that sent the resolved count would drain and the existing exit 0 assertion would fail. Unverified: that the subtest fails with Slots: opts.Slots put back in handOff, which needs a tier1 run of this one test."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The change description's last design-decisions bullet says a start's slot count is the one its server resolved, its default included, so a start without -slots drains a server started with another count; the code sends only a named count (Options.NamedSlots), and the description's own bullet above says a handoff naming no count joins."
    fix: "Replace that bullet with: a start's slot count is the one its -slots flag names, so a start that names none, as one under a gate.farm.slots of 0 is, joins a running server whatever count it offers. Also change the Handoff bullet's \"the slot count the starting server would offer\" to \"the slot count the starting server's -slots names\"."
  - id: F6
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: The Merge danger section calls the door two-way, while the diff changes the frozen Handoff message, a wire format another lymfarm binary of another build reads.
    fix: "In the change description's ## Merge danger section, set the line to **Door:** one-way."
  - id: F7
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: internal/gatecli/farmroute.go#rerunOnFarm
    summary: When the farm refuses the budget re-run and the local re-run cannot run either (no local slots, or the local build fails), the re-run is void and checkBudget still files the unconfirmed farm time as a budget finding with RerunVoid, while the board entry says never to let an unconfirmed farm time stand as a budget finding.
    fix: "Two choices for the run's parent: accept the finding on these rare paths, since the void names both causes; or build a path where a re-run voided after a farm refusal gives a budget notice instead of a finding, which changes judgeBudget in internal/gatecli/budget.go and needs a test row in farmroute_integration_linux_test.go."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmroute.go#rerunOnLocalSlots
    summary: A build runBuild refuses (the shell could not start, or the memory cap stopped it) returns a refusal with buildFailed unset, and rerunOnLocalSlots discards it and reports that the build on this machine failed.
    fix: "In rerunOnLocalSlots, keep runBuild's result; when it is not ok and result.refusal is set, return the cause \"the build on this machine could not run: \" followed by result.refusal, and keep \"the build on this machine failed\" otherwise."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: cmd/lymfarm/main.go:12
    summary: The command's package doc still says a running server drains only when it speaks another handshake version, missing a start whose -slots names another count.
    fix: "Change the line to: When that server speaks another handshake version, or the start's -slots names another count than that server offers, it drains, and the start waits for it to exit and then serves."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/gate-farm.md:126
    summary: The operator doc describes the budget re-run only as running on the farm under the same lease, and omits that a re-run the farm cannot start gives the lease up and runs on this machine.
    fix: "After the sentence at docs/gate-farm.md:126-127, add: A re-run the farm cannot start, such as one a draining listener refuses, gives the lease up and runs on this machine in slots of its own."
---

### [MEDIUM] A failed local slot acquire prints a second JSON document

**Location:** `internal/gatecli/farmroute.go#rerunOnLocalSlots`
**Issue:** `acquireSlot` (`internal/gatecli/run.go:869-875`) writes `output.Err(out, …)` for any failure other than a cancelled context, telling the caller to re-run the same command.
That fits `rerunAfterFarm`, which halts the call on it, but `rerunOnLocalSlots` passes `e.out` and the call goes on to print its own result.
Stdout then carries two JSON documents, and the void cause names no reason.

### [MEDIUM] The draining refusal names only a handshake version

**Location:** `internal/farmserve/scheduler.go:78`
**Issue:** `answerHandoff`'s new slot case calls `s.drain`, which runs `s.sched.drain()`, and every queued and later lease gets `drainRefusal`.
Its text says a server of another handshake version starts, so a gate caller refused during a slot-count drain reads the wrong cause.

### [MEDIUM] docs/gate-farm.md says a new count waits for the server's next start

**Location:** `docs/gate-farm.md:194`
**Issue:** The doc reads "A server that already runs keeps its count, so a new count takes effect at the server's next start".
With this diff, `startFarmOverSSH` starts the server while the connected farm offers another count (`offersSlots`), and `answerHandoff` drains the running one for it.

### [MEDIUM] No test pins that a start naming no count joins

**Location:** `internal/farmserve/handoff_integration_linux_test.go:84`
**Issue:** Commit 3825caa fixed a handoff that sent the resolved count, so a start without `-slots` drained a server started with another count.
The join subtest runs the first server with 1 slot, and `DefaultSlots` (`internal/farmserve/serve.go:128`) gives 1 below 16 threads, so the subtest passes with the defect back on such a machine.

### [MEDIUM] The change description's design decision contradicts the code

**Location:** `_lym/landing/summary.md`
**Issue:** The last design-decisions bullet claims a start sends the count its server resolved, its default included.
`handOff` sends `opts.NamedSlots`, which `serveOptions` sets only for `-slots` above 0, and the description's own `answerHandoff` bullet says a handoff that names no count joins.

### [MEDIUM] The merge door is called two-way over a wire format change

**Location:** `_lym/landing/summary.md`
**Issue:** `farmwire.Handoff` gains `slots`, and `internal/farmwire/doc.go` names Handoff part of the frozen part another build reads.
The rubric makes a two-way call a finding when the diff changes a format another binary reads.

### [LOW] An unmeasured re-run after a farm refusal still files a finding

**Location:** `internal/gatecli/farmroute.go#rerunOnFarm`
**Issue:** When `rerunOnLocalSlots` returns a cause, `budgetRerun` returns `measurement{void: cause}` (`internal/gatecli/budget.go:257`), and `judgeBudget` files the first farm time as a finding with `RerunVoid`.
The board entry states the rule without exception, and the paths left are rare: no local slots, or a local build that fails.

### [LOW] A refused local build is reported as a failed build

**Location:** `internal/gatecli/farmroute.go#rerunOnLocalSlots`
**Issue:** `runBuild` (`internal/gatecli/build.go:57-62`) returns a refusal with `ok` false when the shell could not start or the memory cap stopped it.
`rerunOnLocalSlots` discards the result and names a failed build.

### [LOW] lymfarm's package doc names only the handshake-version drain

**Location:** `cmd/lymfarm/main.go:12`
**Issue:** The doc says a running server drains when it speaks another handshake version, and the diff adds a drain for another named `-slots` count.

### [LOW] docs/gate-farm.md omits the local budget re-run

**Location:** `docs/gate-farm.md:126`
**Issue:** The doc says an over-budget package is run once more on the farm under the same lease, and says nothing of the local re-run a farm refusal now leads to.

## Rejected

- Livelock between two starts naming different counts: each drain ends once the server has no active runs, and the background start runs only while no farm is connected (`farmStartDue`), so only explicit starts trigger a drain and the sequence ends.
- Compatibility of the new Handoff field: `DecodeHandoff` uses no `DisallowUnknownFields`, so an earlier server ignores `slots`, and an earlier start's omitted field reads as 0, which joins.
- Loosened assertions in the drain test: the third start now names `-slots 1`, equal to the first server's count, so it checks the same refusal.
