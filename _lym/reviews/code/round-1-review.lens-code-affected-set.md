```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. Findings on what the diff's changes force outside the lines it touches.

**Per change: the affected set I found, and whether it is covered**

- **`answerRoute` now names the closed-scope bug-entry exception** (`bouncerdecision.go`)
  - Covered: the `scope_closed` comments in the jacquard, darn and sampler recipes, and the rows in `bouncer_decision_test.go`.
  - Not covered: the closed-scope parent notice (`noticeWayForward`, `bouncer.go:1861`, `:1863`) and the closed-scope `recordAnswer` of `escalationReason`.
  - Not covered: the arbiter stencil (`loom-template-arbiter.md:75`) and the orch role texts (`role-autonomy.md:22-23`, `orch-role.md:293`).
  - Correctly unchanged: the `decisionWayScopeClosed` refusal, which fires only where the exception does not apply.
- **New `awaits_operator` record key and `EscalationFacts.AwaitsOperator`**
  - Covered: the `escalationHeader` doc, `writeEscalation`, `ReadEscalationFacts`, the `TestReadEscalationFacts` row, `requireEscalationState`, and the `shedadapters` `doc.go`.
  - No spec documents the escalation record's keys, so there is no spec to update.
  - Older binaries unmarshal the YAML without strict mode, so they ignore the key.
- **Operator ways forward in the Reason, notice and brief of a marked round**
  - Covered: the Reason (`escalationReason`) and the notice (`noticeWayForward`).
  - Not covered: the brief's `decide_options` still renders `bouncer-fragment-decide-capped.md`, which says the round "can only be accepted". At cause `decision`, the `decide_verbs` in the decision fragment still offer accept alone.
- **`ArbiterSeam.AwaitsOperator`, the driver's `facts`, `decideDrive`, `classOf` and `ensureTracked`**
  - Covered: the `sheddriver` `doc.go` list, the `ClassOperatorStep` comment, the `stopclass` table (`operatorAlways`), and the `role-autonomy.md` `settle: operator` handling, which needs no change.
  - The `stopclass` package doc's operator-column text stays true.
- **Arbiter-failure question in `arbitrate`**
  - Covered: the `sheddriver` `doc.go`.
  - Affected but not described: `arbitrate` is shared, so batten's drive (`battencli/drive.go:628` wires an arbiter) now sends the question too. The change description's blast radius `loom` leaves batten out.
- **PATTERN entries**
  - `PATTERN-config-key-names`: met, since the key name is rendered through `configengine.KeyName`.
  - No PATTERN entry is declared changed.
- **Commit trailers**
  - Each fix commit carries a `Root-Cause:` trailer. There is no `Pattern-Departure:` or `Loosened-Check:` trailer.

**Findings**

1. **MEDIUM, design.** `contracts/stencils/bouncer/bouncer-fragment-decide-capped.md:5`, as `renderEscalation` uses it (`internal/shedadapters/bouncer.go`, the fragment choice).
   - The brief of a round marked `awaits_operator` still tells the fork that "the segment can only be accepted" and gives `lym loom circling accept` as the round's one option.
   - That contradicts the operator ways forward appended in `cause_detail`, and the new doc comment's claim that the brief names "the operator's ways forward, not an accept".
   - At cause `decision`, `decideVerbs` likewise still offers accept alone at the hard cap.
   - Evidence: the fragment choice in `renderEscalation` is `if b.atHardCap(round) { fragmentName = "bouncer-fragment-decide-capped" }`, and nothing there checks `awaitsOperator`.

2. **LOW, consistency.** `internal/shedadapters/bouncer.go:1861`, `:1863` (`noticeWayForward`), and the closed-scope `recordAnswer` in `escalationReason`.
   - The closed-scope parent notice still says "the task's scope is closed, so no decision enters the record" and "file each call as a board note".
   - That contradicts the bug-entry exception the brief now names. The notice is the first text the parent reads.

3. **LOW, consistency.** `contracts/stencils/loom/loom-template-arbiter.md:75`, `contracts/orchrole/role-autonomy.md:22-23` and `contracts/orchrole/orch-role.md:293`.
   - Each still states without exception that `lym loom decision add` refuses once the scope is closed, or that every call becomes a board note.
   - None names the bug-entry `No test seam` / `No bug fixed` exception the verb still takes.

4. **LOW, consistency.** `_lym/landing/summary.md`, `## Merge danger` blast radius `loom`.
   - The `arbitrate` change in `sheddriver` is shared with batten's driver (`internal/battencli/drive.go:628` wires the arbiter seam), so batten's hand-backs also gain the question notice.
   - Fix: change the blast radius to `shed`.

No throwaway repositories created.

Tool calls:
1. Grep of the specs, orch role, stencils and overview for `operator-step`, "can only be accepted", `live_red` and bug-entry texts: the manifest held no search of these documents for the changed wording.
2. Grep for documents describing the settlement table or the escalation record, and for closed-scope wording in the orch role and arbiter stencil: needed to find the texts that state the verb refuses.
3. Read of the spans of `role-autonomy.md`, `orch-role.md` and `loom-template-arbiter.md`, and of the `stopclass` and `sheddriver` doc lines: needed to confirm the wording the grep located.
4. Read of the `stopclass` `doc.go` operator-column text: needed to check it stays true with the driver now classing operator-step itself.
