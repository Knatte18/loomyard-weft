```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points of the board entry in the decision record.

**Decisions.** The decision record has no plan and no `Added after Discussion` entries, so the goal points come from the board entry's `## Idea` alone:
- **G1:** "Drop the gap: a farm takes a caller's build as soon as its runs drain."
- **G2:** "one update at a time as now."

**Changes, with the decision each traces to**
- **C1 (`internal/farmserve/update.go`):** removes `DefaultUpdateEvery`, `updateRefusal` and `updateRecord.Swapped`. `begin` now refuses only a build the record lists as refused for good, and `swap` no longer writes the swap time. Traces to G1.
- **C2 (`internal/farmserve/serve.go`):** removes `Options.UpdateEvery` and its default in `Run`. Forced by C1, since the setting only fed the gap.
- **C3 (`internal/farmserve/doc.go`):** the Update section drops the gap, the swap time and the refusal "within the bound of the last swap". Forced by C1, since the old text went stale.
- **C4 (`internal/farmserve/update_test.go`):**
  - The `TestUpdateRefusal` table becomes `TestBeginRefusesOnlyTheBuildsTheFarmRefusedForGood`, driving `begin`. Forced by C1, since `updateRefusal` is deleted.
  - The closed-when-the-refusal-lifts test drops its gap row and keeps the retry-span case. Forced by C1.
  - The `UpdateEvery` fields go from the `updater` literals. Forced by C2.
- **C5 (`internal/farmserve/update_integration_linux_test.go`):**
  - The two-hub subtest asserted the gap refusal (`takes at most one per 10m0s`). It now restarts the first hub's listener with the second hub's build. Forced by C1, since without the gap the two callers would swap the farm back and forth and the old assertion cannot hold.
  - The first listener now uses `addressBelowEphemeralPorts` so it can restart on the same address. Forced by the restart above.
  - The process-wide `lowPortsHandedOut` registry is new. Forced by that same use: two parallel subtests of one process now call the helper (lines 248 and 368), and without the registry they could be handed the same port. The second commit's message gives this reason.

**Decisions, with the changes that build each**
- **G1:** built by C1, with C2–C5 forced by it.
- **G2:** the diff leaves the one-at-a-time logic as it was, which is what "as now" asks. That logic is the `u.pending` check and the blocked-connection close in `begin` and `giveUp` (`update.go:203-208`, `update.go:326-339`).

**Findings.** None. Every change traces to G1 or is forced by a traced change, and both goal points are built. No `Pattern-Departure:` trailer is present, and none is needed.

**Tool calls.** None; my context held everything this lens needed. I created no throwaway repository.
