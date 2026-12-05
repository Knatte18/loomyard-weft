```yaml
lens: code-affected-set
outcome: reported
```

I reviewed the affected-set lens: everything outside the changed lines that the diff's changes force.

**Per change, the set found and whether it is covered**

- **`ArbiterSeam.Judge` now takes an `ArbiterRequest`.** Covered. The callers are `internal/shedarbiter/seam.go:21`, `internal/battencli/drive.go:421`, `internal/sheddriver/arbitrate.go:167`, `drive_test.go:1168`, `stopidentity_test.go:288` and `:476`, and five call sites in `call_test.go`. No doc or spec quotes the old three-string signature.
- **`arbiterstop.CheckStop` gains a `handBack` flag.** Covered. Callers are `Check` (`arbiterstop.go:202`, passes false), `shedarbiter/call.go:277` and both tests in `arbiterstop_test.go`.
- **`Stop.TacklerHandBack` and its eligibility refusal.** Covered. `doc.go:27-28` describes it and the refusal ends with `HandBackWayForward`. The refusal names the verdict and its way forward, as `pattern/PATTERN-autonomy-table.md` asks.
- **`Input.HandBackPath`, `PromptInput.HandBackPath` and the `tackler_hand_back` marker.** Covered.
  - The arbiter stencil defines the marker (lines 12–13) and lists it under Read first (line 58).
  - `TestPrompt` checks the value and its `none` form. The stencil's text "tackler's hand-back `none`" matches the test's absent string.
  - The marker comment in `prompt.go` is updated.
  - `ArbiterAttempt` in `loomengine/arbiter.go:87` stores `CaseBriefPath` but not the hand-back path. Nothing reads either one back, so a re-run loses nothing.
- **The new settle outcome "arbiter resume of the tackler's hand-back".** Covered. `loomengine.SettlementEventDraft` (`arbiter.go:67-73`) tags it `lym-settle` with the arbiter as actor. No test, digest or fixture matches the exact text "arbiter resume".
- **`decision add --by arbiter` as the arbiter's way to record its call.** Covered.
  - `loomcli/events.go:83` records a settle event for it.
  - `SettleEventDraft` turns that into an arbiter `lym-settle` when the caller is the arbiter.
  - The repair-verb text in `arbiterprompt.go:20` already lists the verb and says it is refused once the scope closes. The new stencil section's hand-on clause covers that refusal.
- **The `tackler-hand-back` row in the settlement table.** Covered.
  - `actionOrder` and `actionTable` both carry it, and `TestDecide_ActionRows` pins it.
  - `docs/overview.md` carries the rendering, which `TestOverviewAutonomyTable_MatchesTheRenderer` holds.
  - No other committed rendering exists: a search for the table's marker found only `stopclass/actions.go`, `orchengine/autonomytable_test.go` and `docs/overview.md`. The orch's text fills its marker at runtime.
- **`TakesHandBack` wiring.** Covered. The loom seam sets it in `loomcli/drivewiring.go:159` and batten's seam does not. `docs/overview.md:1950-1956` describes batten's stop chain and stays correct.
- **The arbiter side moved into `arbitrate.go`.** The file-length ratchet entry of 1214 matches `wc -l` of `drive.go`, and `arbitrate.go` has 238 lines, under the cap. The change description says the move is "unchanged"; see finding 2.
- **Stencils.**
  - Tackler stencil: the acceptance criterion holds, with the `question` key and the `hand-back` bullet both asking for the recommended option first.
  - Arbiter stencil: the new section conflicts with the existing `## When you hand on` rule; see finding 1. The rules under What you never do ("Move or resume the run", no goto verb) agree with the new section, since the resume and goto go through the verdict file.
- **Other docs.** `docs/reference/weaving-glossary.md:116` and `contracts/specs/implementer-spec.md:62` describe the tackler without naming where its hand-back goes, so neither is made stale.
- **Declared PATTERN changes.** The directive declares none, so there is nothing to land.
- **Commit messages.** Neither commit carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed. Their claims match the diff: the row's levels and its unread-as-off answer, the ratchet value 1214, and the wiring.

**Findings**

1. **MEDIUM · consistency** · `contracts/stencils/loom/loom-template-arbiter.md` lines 180–182, `## When you hand on`.
   - The existing rule tells the arbiter to hand on "a choice between designs the board entry leaves open".
   - The new section (line 155) tells it to take the tackler's option "even where the board entry leaves the choice open".
   - `## When you hand on` was not changed to except a tackler's hand-back, so the stencil now gives two opposite rules for the same case.
   - D6 licenses the arbiter's call within the entry's goal and record. The general rule should therefore name the hand-back case as the exception, or the new line should point to the general rule.
   - Evidence: `loom-template-arbiter.md:182` against `:155`.
2. **LOW · consistency** · `_lym/landing/summary.md`, the bullet "`drive.go` is split".
   - It says the arbiter side "moves unchanged" into `arbitrate.go`.
   - The moved code did change:
     - `ArbiterSeam` gains `TakesHandBack`.
     - `Judge` changes signature.
     - `arbitrate` now takes a `TacklerEnvelope` instead of a case-brief path, appends the tackler's question, and picks a new settle outcome.
     - The `AttemptEnvelope` comment is reworded.
   - The claim should say the side moves with this change's edits.
   - Evidence: the diff piece `009-internal-sheddriver.diff`, `arbitrate.go` lines 18–42 and 136–201 against the removed `drive.go` lines 770–959.

No throwaway repositories were created.

Tool calls:
1. Searched for every `Judge`/`CheckStop` caller and every doc naming the seam's paths, to find callers beyond the manifest.
2. Searched for the "arbiter resume" outcome text, tackler mentions in the orch role, specs and docs, and the arbiter stencil's section and verdict lines. The manifest held only the diff hunks of the stencil.
3. Read the arbiter stencil's What you decide and When you hand on sections and grepped the docs for tackler hand-back lines, to check the new section against the rules it sits beside.
4. Read `docs/overview.md:1944-1956`, grepped `loomcli` for how `decision add` records its event, and grepped the glossary and specs for tackler wording, to see whether any described stop chain went stale.
5. Searched for other renderings or enumerations of the settlement table's rows, to confirm the new row reaches every rendering.
