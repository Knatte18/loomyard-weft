```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced the diff's changes to the Goal points of the decision record.

**Decisions.** The record has no `Added after Discussion` entries, so the decisions are the Goal points of the board entry under `## Goal`:
- **G1.** Size the reserve as the room the hub's orchs are forecast to need until the reset, from their measured rates, in place of a fixed percentage.
- **G2.** The reserve shrinks as the reset nears.
- **G3.** A task session may take an orch account up to its limit less that room.
- **G4.** The key stays as a floor or a cap, not the sole rule.

**Changes and what they trace to:**
- **C1.** `forecast.go`: the `orchWeekRate` function, the `orchWeekRate` and `orchWeekRated` fields, the call in `forecastAccount`, and the file header line. Traces to G1.
- **C2.** `forecast.go`: `orchReserveLimit`, which is `max(orch_reserve, 100 − rate × resetsIn)`. Traces to G1, G2 and G4.
- **C3.** `pickorder.go`: the `orchLimit` field, set in `orderCandidates`. `holdOrchReserve` now compares the week's use with `orchLimit` instead of the key. Traces to G3.
  - The refusal text names the new limit. That edit is forced by C3.
  - All four callers get the new limit through `orderCandidates`, which is the only place a production `pickCandidate` is built: `accountrow.go:281`, `accountreserve.go:95`, `accountswitch.go:93` and `accountadmit.go:61`. The other two production calls of `holdOrchReserve`, in `accountverbs.go:246` and the new test, also go through `orderCandidates`.
- **C4.** `accountverbs.go`, `ShowAccounts`: the orch reserve line names the limit, and the rate and key when a rate is measured. Forced by C2 and C3, since the old line named the key as the whole rule.
- **C5.** The `PacingConfig.OrchReserve` comment in `pacing.go`, the `orch_reserve` comment in `template.yaml`, `doc.go`, `docs/overview.md` and `docs/reference/claude-accounts.md`. All forced by C2 and C3, which made the old wording stale.
- **C6.** `TestHoldOrchReserve` in `pickorder_test.go`. Forced by C1 to C3.

**Decisions and the changes that build them:**
- G1: C1 and C2.
- G2: C2. `resetsIn` scales the need, and the docs in C5 state it.
- G3: C3.
- G4: C2. The key acts as the floor of the limit and the whole rule while no rate is measured.

No change traces to nothing, and no decision is left unbuilt.

**Findings**

- **LOW, scope.** `internal/shuttleengine/claudeengine/forecast.go:426`, in `orchWeekRate`.
  - **Summary:** the forecast counts every orch launch on the account, from any hub, not the hub's orchs that G1 names.
  - **Evidence:**
    - `sessionledger.go:105-108`: `activeLaunch` holds only Kind and Model, so a sample cannot tell hubs apart. The ledger entry does carry `Hub`, written at `accountverbs.go:410`.
    - `_lym/landing/summary.md`, the "Every orch session on the account counts" bullet, admits the widening.
  - **Effect:** it can only enlarge the reserve, and the key's floor bounds it. No commit trailer or ruling records the departure from the Goal's wording.
  - **Fix:** keep the code, and have the parent accept the machine-wide count as an accepted reading of "the hub's orchs". Filtering by hub would need the sample format to change, which is a separate change.

Tool calls: none. Everything I needed was already in the inherited context. I created no throwaway repositories.
