---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: docs/research/neve-gate-parallelism-bench.md:7
    summary: The diff acts on the Neve parallelism study by widening the 3 s answer window its finding 4 names, but leaves the report's preamble and its index entry saying nothing has acted on it, against PATTERN-research-preamble.
    fix: "In docs/research/neve-gate-parallelism-bench.md, keep `status: open` (the -p=8 question stays undecided) and rewrite the preamble's `outcome` to say that the broker smoke test's caller calls now run under the 30 s loaded cap, so the 3 s answer window that failed at -p=8 is widened, while raising Neve's fallback to -p=8 is not decided. In docs/research/README.md, rewrite the neve-gate-parallelism-bench entry's `Outcome:` line to the same text, opening with `open;`. Leave the rest of the report as it is."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/creelcli/smoke_broker_test.go:733
    summary: The diff widens the caller strand's answer and join limit from 3 s to 30 s for every call but the cap-asserting starts, and no commit of the range carries a Loosened-Check trailer naming that limit and a measured cause.
    fix: "Make a new commit (never an amend) whose message carries a `Loosened-Check:` trailer naming the caller role's keep-warm cap in TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker, raised from 3 s to brokerLoadedCap (30 s) for the calls that end on the host's answer, and its measured cause from docs/research/neve-gate-parallelism-bench.md finding 4: a tented `reed remove` through the broker got no answer within 3 s while the load average reached 83.1. The commit may be the one that lands F1's doc change."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:23
    summary: TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker, the one test the change edits, was not run on this branch, and the change description's account of what was not run names neither the test nor the call that runs it.
    fix: "Under `## To check by hand` in _lym/landing/summary.md, add a bullet saying the changed test `TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker` in `internal/creelcli` was not run on this change, with the call that runs it: `lym gate test --tier 2 ./internal/creelcli -- -run '^(TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker)$'`. Unverified: whether this hub's `landing.describe_forbidden_terms` refuses that line; if `lym loom validate-description` refuses it, name the test and its `-run` filter alone."
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:8
    summary: "The change description says the cap drops to 3 s around three starts and then lists four (the no-daemon start, the first start, its joining second start and the second output file's start), and calls the loaded-cap roles writer, merge and driver where the test gives the cap to the darn writer, the Merriam (webster) and the driver roles."
    fix: "In _lym/landing/summary.md, change line 9's `the three starts that assert a call ends at its cap` to `the four starts that assert a call ends at its cap`, and change line 8's `the writer, merge and driver roles` to `the writer, Merriam and driver roles`."
  - id: F5
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:17
    summary: The design-decisions line that the test takes as long as before on an idle machine is an agreement claim with no before and after figures.
    fix: "Delete the bullet `- The test takes as long as before on an idle machine: the steps that wait out the cap still wait 3 s.` from _lym/landing/summary.md, or replace it with the test's measured time on an idle machine before and after the change, taken on this branch and its parent's tip."
---

The diff does what the decision record's amended entry asks for.
The caller role takes `brokerLoadedCap` from step 3's listing onward and drops to `brokerKeepWarmCap` only around step 10's start.
Steps 1–3 run under the hub default of 3 s, and every caller call there asserts an exit at its cap.
The `Root-Cause:` trailer names the defect the diff removes.
The verdict is BLOCKING for one PATTERN breach in the docs the diff left untouched.
The other findings concern the commit trailers and the change description.

### [BLOCKING] The study the change acts on still reads as untouched

**Location:** `docs/research/neve-gate-parallelism-bench.md:7`, and the study's entry in `docs/research/README.md`.

**Issue:** The board entry cites this study as the source of the failure.
The study's Recommendation lists "Widen the 3 s answer window that failed, then raise Neve's fallback to `-p=8`." as one of two ways forward, and this change carries out the first half.
The preamble still holds `outcome: >-  open; nothing has yet acted on the study.`, and the index entry holds the same.
`PATTERN-research-preamble` requires a change that acts on a study to update both in the same change.
A violation of a listed constraint is BLOCKING under this round's rules.

### [MEDIUM] No Loosened-Check trailer for the caller's widened limit

**Location:** `internal/creelcli/smoke_broker_test.go:733` and `:902`, and commit a2c465632.

**Issue:** At the review base, every caller call after step 3 had to get its broker answer within 3 s.
The diff raises that bound to 30 s.
The decision record licenses the change, but the rubric still asks for a `Loosened-Check:` trailer that names the limit and a measured cause.
The range carries only `Root-Cause:`.
The measured cause is already in the repository: finding 4 of the Neve study.

### [MEDIUM] The changed test is not named among what was not run

**Location:** `_lym/landing/summary.md:23`.

**Issue:** This round's list of changed tests left unrun names `TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker` at tier 2 in `internal/creelcli`.
The description's `## To check by hand` asks only for a whole-tree run under heavy load, and names neither the test nor that it went unrun.
The board entry's Idea asks that "The test must still pass under the load of a full `-p` gate."
The parent's entry rests on "the changed test passing under load is the proof".
No run on this branch has shown that yet.

### [LOW] The description miscounts the starts and misnames the loaded-cap roles

**Location:** `_lym/landing/summary.md:8`.

**Issue:** Line 9 announces three starts, and the colon list after it holds four.
`loadedCapFor` is called with `brokerWriterRole` (`darn`), `websterengine.MerriamStrandRole` (`webster`) and `agentname.RoleDriver`.
None of those is a merge role.

### [LOW] An idle-time claim without figures

**Location:** `_lym/landing/summary.md:17`.

**Issue:** "The test takes as long as before on an idle machine" is an agreement claim.
The reasoning behind it is plausible, but the description gives no before and after figures, and the content rules say to leave such a claim out.

## Rejected

- No handler finding on `callerCap` duplicating `loadedCapFor(t, brokerCallerRole)` for the loaded case: `callerCap` takes any duration and serves both directions, at three call sites.
- No handler finding on the residual 3 s exposure of the cap-asserting starts' first broker answer: the parent's entry accepts it ("drops to 3 s only around the starts that assert a call ends at its cap").

## Focus verdicts

- Cap coverage: every caller start that does not end at its cap runs under `brokerLoadedCap`.
  The caller's initial cap is not set to `brokerLoadedCap` in `newBrokerHub`, and that is no defect: steps 1–3 hold only cap-asserting caller calls, and the switch at `:733` comes before the first call that ends on the host's answer.
- Reordering: the join at `:732` runs while the first run is unfinished, since the stub never exits and the runner is killed only in step 4.
  It asserts the same outcome against `run.ID` at `:746`, and both cap switches sit between finished calls.
- Step 10: the start that asserts its cap exit runs inside the 3 s window.
  A `t.Fatalf` between the two `callerCap` calls ends the whole test, so no later step reads a wrong cap.
- Tests still check what they say: the cap-asserting steps still run at 3 s.
  `brokerCallWindow` (120 s) covers a call under the 30 s cap.
- Scope and commit message: the diff stays inside the parent's entry, and the commit message states it.
  The missing `Loosened-Check:` trailer is F2.
