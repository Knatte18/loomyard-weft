---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/wiring.go:399
    summary: "On a hub whose default engine is Codex, validate-plan never takes a gate slot, not even a free one, so every plan is judged by the weaker scan; before the change it waited a minute."
    fix: "Stop passing a zero cap on as the slot wait. In internal/loomcli/parkwait.go add a method beside callerWaitCap, such as planSlotWait() time.Duration, that returns callerWaitCap()'s value when it is above zero and shuttleengine.DefaultAwaitCap (exported, internal/shuttleengine/await.go:17, already used at internal/loomcli/wiring.go:1503) otherwise. Pass c.planSlotWait instead of c.callerWaitCap to planglyph.NewQueuedIndex at internal/loomcli/wiring.go:399. Leave the park wait on callerWaitCap, whose zero-cap behaviour predates this change. State in NewQueuedIndex's doc comment (internal/planglyph/index.go) that slotWait returns a duration above zero."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/loomcli/wiring.go:964
    summary: "The plan gates of a loom run still wait one minute for a slot, because the full wiring sets Env.PlanIndex to the Webster index; the change description says the longer wait applies to the index lym loom builds for its own plan checks."
    fix: "At internal/loomcli/wiring.go:964 set PlanIndex to its own planglyph.NewQueuedIndex(fabricengine.NewReferenceRule(), websterGeom.GateSlots, websterGeom.GateWaitDir, <the wait method of F1>, nil) instead of websterGeom.Index, and leave websterGeom.Index as it is, since wiring_test.go:289 compares the two geometries with reflect.DeepEqual and a non-nil func in them would fail it. Then correct the design decision in _lym/landing/summary.md, so it says the run's plan gates and the validate verbs wait the longer time and Webster's and Weaver's own indexes keep one minute. Unverified: whether a test asserts that Env.PlanIndex is the Webster geometry's index, and that c.location is set before the gate first calls the wait method."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gateslot/baseline.go:244
    summary: "One CountsSource serves all four judged counts, so a cost finding can say a baseline was measured at a landing that measured a different, higher figure."
    fix: "Keep one source per judged count. In internal/gateslot/baseline.go make CountsSource a struct with one *FigureSource each for processes, git calls, tmux servers and sleep seconds (same JSON key counts_source, which no landed binary writes yet). In foldPackage set all four when the baseline is new, and otherwise only the source of each count that lowerCounts lowered. In internal/gatecli/ratchet.go riseOrigins pick the source by rise.Measure, for instance through a func field on costCount beside `of`, and fall back to CountsLoweredBy when that source is nil. Update the doc comments of the field and of SettleMeasurement and the counts_source text in internal/gateslot/doc.go. In internal/gateslot/baseline_test.go change wantCountsFrom to per-count sources: landing c4 lowers one count and must leave the other count's source at c1. Unverified: that the changed assertion still fails once foldPackage is broken."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/ratchet.go:356
    summary: "For a count, the run machine's own landing is printed as the newest landing even when another machine's landing is newer, so a rise the parent branch already carries is blamed on the change."
    fix: "In riseOrigins compute newest over every entry of baseline.Landed by At, dropping the preference for finding.Host, and use it for the counts only; keep own for CPU seconds. Counts do not depend on the machine (pattern/PATTERN-test-speed.md, 'A package holds to its cost baseline'). In originsText (internal/gateslot/budgetrecord.go) word the CPU clause as the newest landing measured on that machine, since a newer landing may exist elsewhere. Correct riseOrigins' doc comment to match. Extend the climbedA case of TestBudgetJudgment (internal/gatecli/budget_test.go) with a later landing on septim and the text it should name; the seeds all settle at the same `now`, so the seed needs its own time for At to differ."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gateslot/budgetrecord.go:311
    summary: "The way to get the parent branch's cost names the tier that holds the baseline, not the tier the finding's run used, and does not say which machine or which report row to read, so the figure it yields may not compare."
    fix: "Record the run's own tier beside the baseline's: add a field such as RunTier to RiseOrigin (internal/gateslot/budgetrecord.go) and fill it from the tier argument in riseOrigins (internal/gatecli/ratchet.go), keeping Tier for the clause on where the baseline was measured. In originsText print --tier with RunTier. Name overrun.Host as the machine the run must be measured on when the unmatched rise is CPU seconds, and tell the reader to read the package's row with `lym gate report --slug <the parent worktree's slug>`, since the report's newest cost otherwise comes from any worktree's run on the hub, the agent's own included (runReport, internal/gatecli/report.go:328). The --slug flag exists. Unverified: that the parent worktree's runs always carry a slug."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: contracts/stencils/loom/loom-fragment-self-check-plan.md:8
    summary: "The stencils that send an agent to validate-plan name no Bash timeout, while the slot wait is now 250 seconds by default plus up to 3 minutes of load, past Claude Code's default Bash timeout that lym leaves in place."
    fix: "Say at each place that tells an agent to run the verb that it runs in the foreground with a timeout long enough for the wait: contracts/stencils/loom/loom-fragment-self-check-plan.md:8, loom-template-part-writer.md:66 and :81, and loom-template-parts-chair.md:43 and :79. The engine block for this exists: {{template \"engine-foreground-timeout\"}}, used in contracts/stencils/beam/beam-template-piecer.md:47. Unverified: whether loom-fragment-self-check-plan.md, which internal/loomengine's PlanTable fills whole into a marker, is itself rendered so that the include expands; if it is not, put the sentence in the template that holds the self_check marker."
  - id: F7
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:49
    summary: "The Merge danger section calls the door two-way, but the diff adds keys to the hub's cost baseline record and to the gate run records, which other lym binaries read; the blast radius names only the gate although the plan check changes too."
    fix: "In _lym/landing/summary.md set the door line to `**Door:** one-way` and the blast radius line to `**Blast radius:** gates`, which covers both the test gate and the plan gates."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-affected-set
    location: internal/loomcli/joinparts.go:119
    summary: "join-parts checks each part with its own type load, and each load may now wait a whole keep-warm cap, so on a full pool the chair can block for several times the cap."
    fix: "Bound the slot waits of one verb call together. In the wait method of F1, record a deadline on the loomCLI at the first call and return what is left of it on later calls, never less than one second, so that a later load still takes a free slot (Pool.Acquire fails before its first try on an expired context, internal/gateslot/pool.go:168). The run's own plan gates of F2 live for a whole run, so give them a wait that starts fresh per load instead of this shared deadline."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/planglyph/typesload.go:223
    summary: "A type load that returns no error but no usable type information leaves every file to the scan with no reference-scan-only finding, so the result does not say it is the weaker one."
    fix: "In loadTypedReferences, when loader.load returned a nil error but typedReferences checked no file, return an error such as `the type load returned no type information` as loadErr. The untagged tests' emptyTypesLoader (internal/planglyph/testmain_test.go) returns nil, nil and would then raise the finding everywhere, so make defaultTypesLoader a nil typesLoader there, which loadTypedReferences already treats as no load, and remove emptyTypesLoader. Update the reference-scan-only lines of internal/planglyph/doc.go. Unverified: how often a real go list load ends this way; it was read from the code, not driven."
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gateslot/budgetrecord.go:312
    summary: "A finding with one rise that has a landing figure and one that has none prints the first figure and then says no landing's figure to compare with is recorded."
    fix: "In originsText collect the Measure of each origin whose Landed is nil and name them in the closing clause, such as `no landing's CPU seconds to compare with are recorded`, instead of the unqualified sentence."
  - id: F11
    severity: LOW
    class: consistency
    origin: handler
    location: internal/gatecli/cli.go:112
    summary: "The new help line says a tier without {targets} takes a filter and never targets, but a tier whose command holds {test_targets} alone does take targets, as this hub's own tier0 does."
    fix: "Replace the line `A tier without {targets} takes a filter there, never targets.` in the Long of `lym gate test` with `A tier that takes no targets selects tests by a filter there.`, which has the same length; the Long stands at exactly the 2000 bytes maxLongBytes allows (cmd/lym/clitree_test.go:169)."
  - id: F12
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/doc.go:896
    summary: "The package doc's list of the baseline keys lym gate report prints names counts_lowered_by and cpu_lowered_by but not the new counts_source, cpu_source and landed."
    fix: "After the lines on counts_lowered_by and cpu_lowered_by in internal/gatecli/doc.go, add one sentence each for counts_source, cpu_source and landed, worded as in internal/gateslot/doc.go and matching the per-count shape of F3."
  - id: F13
    severity: LOW
    class: design
    origin: lens:code-affected-set
    location: contracts/stencils/loom/loom-fragment-self-check-plan.md:12
    summary: "The self-check text says findings come under the failure envelope and to stop at exit 0, so the plan writer has no cue to read reference-scan-only, which arrives in the ok envelope."
    fix: "In contracts/stencils/loom/loom-fragment-self-check-plan.md add that a passing envelope can also hold findings, and that on a `reference-scan-only` finding the writer runs the verb once more and then goes on, since the finding never blocks. Keep the rule in this one text and point to loom-plan-checks-spec.md for what the check means."
  - id: F14
    severity: NIT
    class: consistency
    origin: lens:code-correctness
    location: internal/gateslot/budgetrecord.go:309
    summary: "The newest landing's CPU time prints at full float precision, such as 19.253352999999997, beside rises that are rounded."
    fix: "In originsText render origin.Landed.Value with measureText(value, 1), which prints a whole number without a fraction and any other with the given decimals, instead of strconv.FormatFloat with precision -1. The test's 35 and 6.5 render the same."
---

# Code review, round 1

The three goal items are each addressed, and every hunk traces to one of them.
One regression blocks: on a Codex hub the plan check now always falls back to the weaker scan.
The other findings concern what the cost finding claims, where the longer wait reaches, and texts that no longer fit it.
Everything here was read from the code; the one thing built and run was `lym gate test --help`.

### [BLOCKING] A zero keep-warm cap removes the slot wait

**Location:** `internal/loomcli/wiring.go:399`

**Issue:** `callerWaitCap` returns the resolver's cap as it is.
Codex's `KeepWarmCaps` returns `0, 0, nil` (`internal/shuttleengine/codexengine/codexengine.go:434`), and `keepWarmWith` passes that on with no fallback.
The engine contract says a zero cap means "a caller blocks to its end" (`internal/shuttleengine/engine.go`).
`acquireSlot` gives the zero to `context.WithTimeout`, and `Pool.Acquire` checks `ctx.Err()` before its first try (`internal/gateslot/pool.go:168`), so even a free slot is never taken.
The gate's own front reads a zero cap as uncapped (`internal/gatecore/detach.go`).
Goal item 3 asks for a longer queue; here it becomes none.

### [MEDIUM] The run's own plan gates keep the one-minute wait

**Location:** `internal/loomcli/wiring.go:964`

**Issue:** Only `wireLightweight` builds the queued index.
The full wiring fills `PlanIndex` from `websterGeom.Index`, built with `NewSlottedIndex` at line 684, and `internal/shedrecipe/entries_gate.go:250` builds the plan gate over it.
So the gate that decides whether the plan passes still falls back after a minute, and on a pass its `reference-scan-only` finding reaches only a scratch file and a log line.
The goal's complaint is that "On a busy hub the plan is judged by the weaker scan".
The change description reads as if these gates were included.

### [MEDIUM] One source for four counts

**Location:** `internal/gateslot/baseline.go:244`

**Issue:** `foldPackage` replaces `CountsSource` when any judged count falls.
In the diff's own test, landing c4 lowers one count and measures 60 of the other, whose baseline stays 40 from c1, yet the source of both becomes c4.
A finding on the second count then says its baseline of 40 was measured at c4, and may add that c4 measured 60.
Where the baseline was measured is the fact goal item 1 asks for.

### [MEDIUM] An older landing is called the newest

**Location:** `internal/gatecli/ratchet.go:356`

**Issue:** `riseOrigins` takes the finding's own machine's landing for counts whenever one exists, and `originsText` prints it as "the newest landing's run".
On this hub most packages hold baselines from two machines, so a newer landing on the other one is common.
Counts do not depend on the machine, so the newest of any is the better stand-in for the parent tip.

### [MEDIUM] The fallback may yield a figure that does not compare

**Location:** `internal/gateslot/budgetrecord.go:311`

**Issue:** `origin.Tier` is the tier that holds the baseline, which may be one that covers the run's tier.
On this hub `cmd/lym` has a baseline in tier2 only, so a tier0 or tier1 finding would send the parent to run tier2, whose cost includes tests the finding's run never ran.
A CPU time also compares only on the same machine, which the text does not say, and `lym gate report` without `--slug` shows the newest run of any worktree.

### [MEDIUM] The longer wait outlasts the call that makes it

**Location:** `contracts/stencils/loom/loom-fragment-self-check-plan.md:8`

**Issue:** `internal/shuttleengine/claudeengine/command.go` leaves the Bash tool's default timeout at Claude Code's own, two minutes, and says only a call with an explicit timeout runs past it.
The stencils show a bare `lym loom validate-plan`.
The old wait fell back after 60 seconds, inside that limit; the new one is still waiting when it passes.

### [MEDIUM] Merge danger understates the change

**Location:** `_lym/landing/summary.md:49`

**Issue:** `loom-final-summary-spec.md` makes the door one-way "for a record or board format another binary reads".
The diff adds `counts_source`, `cpu_source` and `landed` to the hub's baseline record and `origins` to the run record.
The blast radius says `gate`, while a fault in the plan check would break plan validation too.

### [LOW] join-parts can wait a cap per part

**Location:** `internal/loomcli/joinparts.go:119`

**Issue:** `loomshed.JoinParts` calls `ValidatePart` once per part over the same index, and each load starts a new wait.
`PATTERN-daemon-wakeups` bounds a wait an agent blocks on by the resolver's cap.
The wait per part existed before, at a minute each; the change multiplies it.

### [LOW] An empty type load is silent

**Location:** `internal/planglyph/typesload.go:223`

**Issue:** `typedReferences` skips a package with nil `TypesInfo` and a file with a parse error.
When that leaves no checked file, the scan answers alone and `loadErr` is nil.
The tests' `emptyTypesLoader` shows the case: every answer comes from the scan, and no finding says so.

### [LOW] A mixed finding contradicts itself

**Location:** `internal/gateslot/budgetrecord.go:312`

**Issue:** One origin without a landing figure adds the sentence that none is recorded, even when the line has just printed another rise's figure.

### [LOW] The help misstates which tiers take targets

**Location:** `internal/gatecli/cli.go:112`

**Issue:** `gateslot.HoldsTargets` accepts `{targets}` or `{test_targets}`, and the refusal names both.
This hub's tier0 command is `go test -json {test_targets} {args}`, which takes targets, against what the new line says.

### [LOW] The report's key list lacks the new keys

**Location:** `internal/gatecli/doc.go:896`

**Issue:** `packageCostRow` prints the whole `TierBaseline`, and the change description says the report shows the new keys, but the package doc that lists them was not updated.

### [LOW] The plan writer is not told to read a passing envelope

**Location:** `contracts/stencils/loom/loom-fragment-self-check-plan.md:12`

**Issue:** `reportPlanFindings` puts informational findings in the ok envelope.
The stencil says findings stand under the failure envelope and to end at exit 0.

### [NIT] The landing's CPU time prints unrounded

**Location:** `internal/gateslot/budgetrecord.go:309`

**Issue:** `CPUSeconds` sums two floats; the hub's record already holds values such as 19.253352999999997.

## Rejected

- The shortened help text loses the `--wait` line, the prompt cache reason, one example and `-count=1`: the Long is at its 2000-byte cap, `--wait`'s own flag help covers the first, the instruction to re-run in a turn of its own stays, and no text or test found relies on the rest.
- The 3-minute load bound on top of the slot wait breaks the keep-warm cap: the pattern bounds waits, and the load is work the call does; the effect on the caller's timeout is F6.
- The refusal leaves the logger words' place unclear: it says to add them after the filter, and a test row asserts the whole message for a `vstest` tier.
- Commit 2199988d7 carries no `Root-Cause:` trailer: it repairs a defect of this same branch, and the three commits that fix the reported issues each carry one that matches its code.
- The nil default of `slotWait` weakens the `planglyph` tests: the held-slot case sets its own 20 ms wait and the unusable-pool case fails before any wait, so both still check what they name.
- The new `IgnoreFields` options loosen existing assertions: they skip only fields this diff adds, which other rows of the same tests assert.
- No flag shows a passing test's output: the entry asks only to consider one, and the change description gives the reason for leaving it out.
