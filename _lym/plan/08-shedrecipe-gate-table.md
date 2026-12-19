# Card 8 — shedrecipe-gate-table

**Create:**
- `plan:internal/shedrecipe#TestResolveGateSpec` -> `func TestResolveGateSpec(t *testing.T)`

**Delete:**
- `internal/shedrecipe#TestResolveGateSpec_AbsentKeyIsUngated`
- `internal/shedrecipe#TestResolveGateSpec_ValidOneEntryPerVocabularyName`
- `internal/shedrecipe#TestResolveGateSpec_PlanGatesRequirePlanIndex`
- `internal/shedrecipe#TestResolveGateSpec_ListOrderAndPassOnCap`
- `internal/shedrecipe#TestResolveGateSpec_ZeroAttemptsEntryStillResolves`
- `internal/shedrecipe#TestResolveGateSpec_Rejections`
- `internal/shedrecipe#TestGateCapableEntries_RejectLeftoverOldKeys`
- `internal/shedrecipe#TestResolveGateSpec_OtherNamesCarryNoFinal`
- `internal/shedrecipe#TestResolveGateSpec_UnknownNameListsTheLegalValues`
- `internal/shedrecipe#TestResolveGateSpec_RedFirstRequiresItsEnv`
- `internal/shedrecipe#TestResolveGateSpec_RedFirstRendersTheCallOfTheRowsOwnGateKey`
- `internal/shedrecipe#TestResolveGateSpec_RedFirstEntryMayHoldAndCarriesAFinal`
- `internal/shedrecipe#TestResolveGateSpec_CleanRequiresAbsoluteWorktreeRoot`
- `internal/shedrecipe#TestResolveGateSpec_VerifyRequiresAbsoluteEnvRoots`

**Uses:**
- `internal/shedrecipe#gatesCfg`
- `internal/shedrecipe#gateCapableEntries`
- `internal/shedrecipe#reworkTestEnv`

**After:**
- `6-shedrecipe-rig`

**Intent:** Fold the gate vocabulary tests of `internal/shedrecipe/entries_gate_test.go` into one table (D4).

`TestResolveGateSpec` is `tier0`, `t.Parallel`, in `internal/shedrecipe/entries_gate_test.go`, and adds about 0.3 seconds to one `tier0` run, which the fourteen deleted tests took before.
Each row names an input gate configuration and env and asserts the resolved spec or the refusal, carrying every case of the deleted tests:
an absent key is ungated; one valid entry per vocabulary name; a plan gate requires the plan index; list order and pass-on-cap; a zero-attempts entry still resolves;
each rejection row of `TestResolveGateSpec_Rejections`; a gate-capable entry rejects each leftover old key; names other than red-first carry no final;
an unknown name lists the legal values; red-first requires its env, renders the call of the row's own gate key, and may hold and carries a final;
clean requires an absolute worktree root; verify requires absolute env roots.
A refusal row asserts the field, key or value Go fills into the error, never its wording.
`gateCapableEntries` and `gatesCfg` serve the table as they served the deleted tests.

The per-entry gate tests in other files, such as `TestWebsterEntry_GateKeys` and `TestPlanWriteEntry_GateConfig`, stay for the cut card to judge.

**ImpactSummary:** Fourteen tests of one file fold into one table with the same cases; no production code and no other package changes.
