```yaml
lens: code-affected-set
outcome: reported
```

**Task:** code-affected-set lens. For each change in the diff, I traced its callers, readers, docs, stencils and rule documents to find any member the diff leaves wrong.

## Per change, the affected set

- **`RecordInScopeContinue` now returns the cause as well.** Its callers are `loomcli/circling.go:383` (`recordCircling`) and `shedadapters/circling_test.go`. Both are updated. Covered.
- **`ArbiterOutcome.Note` became `Notes`, and `ArbiterNote` moved and gained `Label`.** The readers are `sheddriver/drive.go` `arbitrate`, `shedarbiter/seam.go`, `drive_test.go`, `call_test.go` and `drivewiring.go` `boardNoteFiler`. A search found no other `outcome.Note` reader. Covered.
- **`atHardCap` adds the grant.** It is read by `settleUnconverged`, `settleUndecided`'s window, `awaitsOperator`, `renderEscalation`, `noticeWayForward`, `escalationReason` and `bouncerdecision.go`. The code is covered. The brief wording it selects is not: see F1.
- **The awaits-operator reading moved to `arbiterstop.AwaitsOperator`.** It is read by `drivewiring.go` `AwaitsOperator`, `CheckStop`, `Eligibility`, `driverules.go:300`, `sheddriver/doc.go:38-40` and the docs of `driveFacts`. The driver doc still holds, because the seam now folds the grant in. Covered.
- **The extra round and the in-scope admission.** The readers are `docs/overview.md` (updated), the arbiter stencil (updated) and `orch-role.md`. `orch-role.md` is not updated: see F3.
- **The `Decision for &lt;slug&gt;: &lt;call&gt;` ruling note.** Its readers are `loom-template-discussion.md:59`, `darn-template-write.md:50-60` and `darn-fragment-make-change.md:39-48`. Not covered: see F2.
- **The hub events `SettleEventDraft` and `SettlementEventDraft`.** These feed `loomcli/events.go`, `battencli/events.go`, `battencli/drive.go`, `drivewiring.go`, the `hubevents/doc.go` actor line (updated) and `docs/overview.md:2160-2170`. The class and actor list there still holds. Covered.
- **The grant record format.**
  - The `pattern/PATTERN-sole-parsers.md` entry is added.
  - `CarryRecords` and its doc are updated.
  - `archive.go` `archiveRunDir` has a doc comment that names the carried records as "the settle record, its patch and the generation record". It now leaves out the grant. That is a nit, so I am not filing it.
- **The `filelength_test` ratchet for `drive.go` (1374).** It matches `wc -l`. Covered.
- **Commit trailers.** The range has no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers. No test assertion is loosened: the `Note`→`Notes` assertions are equivalent, and the refusal test gains a grants check. Nothing to judge.
- **PATTERN entries.**
  - `PATTERN-config-key-names`: the `--extra-round` help names `beam.autonomy` as a literal. The same help text already does that at `circling.go:622`, so there is no new finding.
  - `PATTERN-autonomy-table`: every new level check goes through `stopclass.Decide`. Covered.
  - Your directive declares no PATTERN changes.

## Findings

**F1 — MEDIUM, consistency**
- **Location:** `contracts/stencils/bouncer/bouncer-fragment-decide-operator.md:6-8`. The same text reaches the brief through `escalationReason` and `noticeWayForward` in `internal/shedadapters/bouncer.go`.
- **Summary:** at `full`, a round at the hard cap with an open BLOCKING finding and the segment's extra round open now goes to the arbiter. That round's escalation brief still tells its reader to "run no circling verb and skip the resume step", and says the round "holds what no accept passes". The arbiter stencil tells the arbiter to run `lym loom circling continue --extra-round` on the same stop. So the arbiter reads two contradicting instructions. The diff left that brief text wrong for the open-extra-round case.
- **Evidence:**
  - `bouncer-fragment-decide-operator.md:6-8`
  - `bouncer.go`, `escalateRecording`, where `recorded.awaitsOperator` selects the operator fragment
  - `extraround.go:41-47`, where the round goes to the arbiter

**F2 — MEDIUM, consistency**
- **Location:** `contracts/stencils/loom/loom-template-discussion.md:59`. Also `contracts/stencils/darn/darn-template-write.md:50-60`.
- **Summary:** both stencils read every `Decision for &lt;slug&gt;:` board note as the parent's decision that wins over the entry body or settles the point. The arbiter's ruling notes now carry that same title (`internal/shedarbiter/rulings.go:108`). A later Discussion or darn would read an arbiter's one-segment ruling as a parent decision. That goes past D3's bound: the ruling "changes no record decision and no board entry but its own notes". Neither stencil was updated to tell an arbiter's note, which names the arbiter, from a parent's.
- **Evidence:**
  - `loom-template-discussion.md:59`: "is a parent decision, which wins over the entry body"
  - `darn-template-write.md:54`
  - `rulings.go:447-457`

**F3 — LOW, consistency**
- **Location:** `contracts/orchrole/orch-role.md:165-166` and `:219-222`.
- **Summary:** the orch role says a review escalation the arbiter settled itself "records its calls with `--by arbiter` … take no action on it". It says nothing of the ruling notes, which D3 says the orch reads and can act on. It also says `lym loom circling continue` "grants one more round only below the perch's hard cap". That is stale now that `--extra-round` continues past the hard cap. The decision record says the orch-role wording lives in its stencils, so these lines are the diff's to update.
- **Evidence:**
  - `orch-role.md:165-166` and `:219-220`
  - `loomcli/circling.go:644-651`, the `--extra-round` help

## Tool calls
1. A search for `ArbiterOutcome.Note` readers, `RecordInScopeContinue` callers, `sheddriver/doc.go`, stencils that carry the verdict keys, the decide-operator fragment and the hub-event docs. The manifest held none of these callers or stencils.
2. `docs/overview.md:2150-2172`, `orch-role.md` hits for the arbiter and the hard cap, the darn readers of `Decision for` notes, and the driver stencil. These readers are outside the manifest.
3. `orch-role.md:158-225` and `loom-template-discussion.md:56-62`. I needed the full text to judge the wording.
4. The `ReadArbiterEnvelope` decode, literal `beam.autonomy` uses in `circling.go`, and `role-autonomy.md` hits. I needed these for the PATTERN checks and the orch autonomy text.
5. `role-autonomy.md:138-150` and `205-225`. I needed the orch's handling of an arbiter hand-on at the hard cap.

I created no throwaway repositories.
