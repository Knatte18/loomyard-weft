```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points in the decision record.

**Decisions** (the record has no `Added after Discussion` entries, so the goal points under `## Goal` are the whole list):
- **G1:** the session record gains a `forks` list, one entry per subagent transcript, with its model, tokens and `cost_usd`.
- **G2:** each entry gets a role: `&lt;session role&gt;-fork` for a fork, `&lt;session role&gt;-subagent` for a fresh subagent.
- **G3:** the session's top-level totals stay forks-included.
- **G4:** `lym report cost` moves the forks' cost from the session's role to their own roles.
- **G5:** a record without `forks` counts wholly under its role.

**Changes and what each traces to:**
- **C1, fresh-subagent marking in the transcript read.** `shuttleengine.TranscriptRead.FreshSubagent`, the `ReadSession` call to `isFreshSubagent(readSubagentMeta(...))`, the claudeengine doc lines and the new `TestReadSession` row (`transcriptread.go:98`, `claudeengine/transcriptread.go:325`, `claudeengine/doc.go:371`). Traces to G2, which needs the fork and fresh-subagent kinds told apart.
- **C1a, pulling `isFreshSubagent` out of `auditForkTranscript`** (`audit.go:377`, `audit.go:403`). Forced by C1: it shares the audit's predicate instead of copying it. Behaviour is unchanged.
- **C2, the record schema.** `shedrun.ForkUsage`, `SubagentRole` with its suffix constants, and `SessionUsageRecord.Forks` with its doc lines (`shedrun/usage.go:54-107`). Traces to G1 and G2.
  - The extra `ID` field and the per-fork `Models` list are not named in the goal. `Models` is needed for G4's role-and-model split. `ID` names the transcript an entry stands for, which the one-entry-per-transcript requirement implies. Neither is unrequested scope.
- **C3, the record writer.** `fillFromTranscripts` builds a `ForkUsage` per fork that carries usage and merges each fork's tallies into the session's. `tallyTranscript` is split per transcript, and `sumTallies` and `mergeTallies` are extracted. The `RecordSessionUsage` doc and the `TestRecordSessionUsage` row are updated (`shedadapters/sessionusage.go:199-331`). Traces to G1, G2 and G3; the test and doc edits are forced.
- **C4, the cost split.** `sessionParts` takes the forks' parts out per model; `forkTake`, `sessionModels`, `forkModels` and `tokensOf` are added, and `addRun` keys by `part.role` (`reportengine/costsplit.go:58-169`). Traces to G4 and G5.
  - Forced edits: the `ComputeCost` doc (`cost.go:119-121`), the `reportengine/doc.go` paragraph (`:192-194`), the file header of `costsplit.go`, and the `TestComputeCostSplitsSpendByRoleAndModel` run r3 (`cost_test.go:317-357`).
- **C5, user-facing docs.** The `lym report cost` help text (`reportcli/cost.go:35-40`) and the line added to `docs/overview.md:1079`. Forced by C4, since the old text "A fork counts under the session that spawned it" became stale.

**Per decision, the changes that build it:**
- G1: C2, C3
- G2: C1, C2, C3
- G3: C3
- G4: C4, with C5 as the docs it forces
- G5: C4 (the record with no forks list is one part per model under its own role)

**Findings:** none. Every change traces to a goal point or is forced by one that does, and every goal point is built by at least one change. The range carries no `Pattern-Departure:` trailers, and none was needed.

Tool calls: none; the inherited context held everything this lens needed.
