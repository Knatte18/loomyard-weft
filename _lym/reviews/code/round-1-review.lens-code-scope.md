```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the diff to the decision that asks for it. **No findings.**

**Per change: the decision it builds**

| Change | Card | Decision |
|---|---|---|
| New `gatecli` rig in `rig_test.go`, Linux helpers moved into `farmrun_integration_linux_test.go`, `requireSlotsFree` | 1 | D3 |
| `gatecore/tiershare.go`, `TestDecideFilteredShare`, the calls in `dotnetscope.go` and `scope.go` | 2 | D2 |
| Two `TestGateTest_ScopeFlows` steps removed | 3 | D2, D4 |
| `TestCallRefusals`, target tests moved into `testtargets_test.go` | 4 | D4 |
| `TestReadResultFiles`, VSTest invocation rows in `TestCounters` | 5 | D4 |
| Budget and green assertions and rows cut; the comment and `t.Parallel` edits follow from the cut | 6 | D2, D4 |
| Two `TestGateRedFirst` cases removed, one setup call added | 7 | D2, D4 |
| Narrow `tier1` tests made flow steps, `TestCardPackageReach`, file header edits | 8 | D4 |
| `TestPlacement`, `TestListener` | 9 | D4 |
| `TestFarmBar` rows, `TestPeerLinkFlows`, four subtests and the shortage row removed, `TestFarmPair` assertion | 10 | D2, D4, D5 |
| Seven deletions, `gateLoadRefusal` wants trimmed, header edit in `redfirst_test.go` | 11 | D5, D6, F6 |
| `taggedRun`, run builders moved into `fake_test.go` | 12 | D3 |
| `TestCompute`, `TestReportReads`, `TestArchivedRecords`, merged cost and fixer tables, `//testtiming:keep` reason updated | 13 | D4, D8, F5 |
| Render wording checks and one timing row removed | 14 | D5, D6 |

No change is unrequested.

**Per decision: what builds it**

- **D1:** cards 12–14 fold `reportengine`, and its production files are unchanged. Base to HEAD:

  | Package | Test lines | `func Test`/`Benchmark`/`Fuzz` lines, `TestMain` excluded |
  |---|---|---|
  | `internal/gatecli` | 25301 → 24719 | 212 → 176, fixture-string lines included |
  | `internal/reportengine` | 6294 → 6254 | 29 → 15 |

- **D2:** cards 2, 3, 6, 7 and 10. No file under `lymnet/` changes.
- **D3:** cards 1 and 12. My search for hub builders and config writers outside the rig files found only `farmRig.runFallbackCase`, which card 1 keeps in place.
- **D4:** cards 4, 5, 8, 9, 10 and 13.
- **D5:** cards 10, 11 and 14.
- **D6:** cards 11 and 14. `docs/benchmarks/test-redundancy.md` is unchanged.
- **D7:** `.scratch/test-cut-gate-report-figures.md` holds the before and after figures with their call evidence; `tier1` git calls went 2846 → 2774 and processes 3140 → 3062. The change description does not exist yet, so its copy of these figures and D5's per-test list cannot be checked in this round.
- **D8:** card 13's marker reason; the parent's search found no other leftover name.
- **Added, order against `farm-keep-runs-on-septim`:** nothing to build, since the range holds no merge from the parent.
- **Added, F5 (one `Compute` table):** card 13.
- **Added, F6 (keep the `gateLoadRefusal` test):** card 11.

Not a finding, for the handler: `TestCardPackageReach`, `TestGreenRunRecordPass` and the budget tests stay top-level `tier1` tests, although D4 says a narrow one becomes a flow step or goes. The diff follows cards 6 and 8 in this, so any objection is to the answer key.

Tool calls:
1. Line and function counts at base and HEAD, the figures draft and the list of `tier1` tests: the manifest held none of these.
2. A search for hub builders and config writers declared outside the rig files: D3's acceptance criterion needs it, and the diff pieces do not show unchanged helpers.

No throwaway repository was created.
