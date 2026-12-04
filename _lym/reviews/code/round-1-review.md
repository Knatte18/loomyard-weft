---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/gatecli/farm_test.go:217
    summary: The new test hand-writes farmlisten's state record from gatecli, backdating Started and rewriting it through state.WriteJSON with a hand-spelled lock path, which PATTERN-test-stand-ins forbids a change to add.
    fix: "Give listenerLeaser (internal/gatecli/farmroute.go, package gatecli) a clock field `now func() time.Time`, and have Farm take `now := l.now()` in place of `time.Now()`. Set `now: time.Now` at every construction site: leaser() at internal/gatecli/farmchoice.go:404 and internal/gatecli/farmroute_integration_linux_test.go:206. In TestListenerLeaserFarm_ACallThatAsksForTheFarmAwaitsAnExpectedDial, replace the startedAgo column by a column readAfter, how long after the listener started the reading is taken (0, 0, farmlisten.FirstDialGrace, farmlisten.FirstDialGrace for the four rows). Build the leaser with `now: func() time.Time { return readAt }`, where readAt is time.Now().Add(tt.readAfter) taken after farmkit.StartOnFreePort returns. Set the start stamp's mtime to readAt.Add(-tt.startAgo) instead of now.Add(-tt.startAgo). Delete the farmlisten.ReadState / record.Started / state.WriteJSON block and the state import if nothing else in the file uses it. The listener's liveness probe reads its PID and lock, not the clock, so a shifted reading still finds it live. Unverified: that each row still fails once the code it covers is broken, which the fixer checks by breaking AwaitsFirstDial and the stamp check in turn."
  - id: F2
    severity: LOW
    class: design
    origin: handler
    location: internal/farmlisten/state.go:108
    summary: FirstDialGrace's doc says its margin covers a dial's handshake, but the 15s margin is one candidate's dial timeout, and a pass that first waits out an unreachable candidate dials the listener's address later than the grace.
    fix: "Reword the FirstDialGrace doc comment in internal/farmlisten/state.go so the margin is described as one candidate's dial timeout, and add one line saying a farm server whose pass first waits out an unreachable candidate may dial later than the grace, after which the call runs here. Keep the value."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The Merge danger section calls the door two-way, while the diff adds the started key to the farm listener's state record, a record that every lym binary of the hub reads."
    fix: "In _lym/landing/summary.md's ## Merge danger section, set the line to `**Door:** one-way`, since the rubric counts a change to a record format another binary reads as not two-way. Leave the `**Blast radius:** farm` line as it is."
---

### [BLOCKING] The new leaser test hand-writes the listener's state record

**Location:** `internal/gatecli/farm_test.go:217`

**Issue:** `TestListenerLeaserFarm_ACallThatAsksForTheFarmAwaitsAnExpectedDial` reads the record a real listener wrote, sets `record.Started = now.Add(-tt.startedAgo)` and writes it back with `state.WriteJSON(paths.State, paths.State+".lock", record)`.
The record belongs to `farmlisten`, whose `writeState` alone writes it.
`PATTERN-test-stand-ins` says a test never hand-writes another module's records, edits no byte of them, and that no change adds such a stand-in.
`farm_test.go:164` already does the same, but that existing case does not excuse a new one.
A clock is not a stand-in, so reading the real record at a later time covers the same rows.
The start stamp the test writes is gatecli's own file, so that write may stay.

### [LOW] FirstDialGrace's margin is one candidate's dial timeout, not a handshake

**Location:** `internal/farmlisten/state.go:108`

**Issue:** `FirstDialGrace` is `farmwire.RedialBackoffCeiling + 15*time.Second`, and its doc says the grace "adds the time a dial's handshake takes".
`internal/farmserve/doc.go` says a pass dials the candidates in order, and that one candidate's dial gives up after 15 seconds (`dialTimeout` in `serve.go:32`).
So the margin covers one dial that times out, and a farm server with an unreachable candidate ahead of the listener's address can reach the new listener after the grace has passed.
A `--host farm` call then runs here although a dial was still coming.
The SSH-start case covers this only when the hub sets an SSH destination.

### [LOW] Merge danger calls a record-format change two-way

**Location:** `_lym/landing/summary.md`

**Issue:** The diff adds the `started` key to `farmlisten.State`, which other lym binaries of the hub read from the listener's state record.
The rubric counts a change to a record format that another binary reads as not two-way.
Older binaries ignore the key and a newer one reads its absence as zero, so a revert is safe, but the call still has to follow the rubric.

## Rejected

- code-correctness finding 1, the wait line printing `farmExpectBound` for every case: the line says "waits up to", and `farmExpectBound` is the loop's real deadline, so the line is true. The loop ends sooner once the case's own span has passed.
- code-correctness finding 2, a wall clock stepped back making `Started` or the stamp read as future: each wait stays bounded by the monotonic `farmExpectBound` deadline, the exposure lasts only as long as the step, and the existing `Redialing` check on `Lost.At` already has the same shape. This is no defect worth a change.
- Focus question on bounded waits: every path is bounded. With no farm the call waits until no case holds or `farmExpectBound` passes, a stale start record leaves `AwaitsFirstDial` false, and a failed SSH start leaves the stamp to age past `farmStartRetry`. A call that does not ask for the farm skips `awaitedDial` and runs here at once, as the code-correctness and code-tests lenses confirm.
- Focus question on the `internal/farmserve/serve.go` edit: it moves the 30-second backoff ceiling into the one constant `FirstDialGrace` derives from. The value is unchanged, so the edit is forced by the traced change.
- Focus question on the Root-Cause trailer: it names `listenerLeaser.Farm` reading a fresh listener's record as no farm, which is the defect the diff removes.
