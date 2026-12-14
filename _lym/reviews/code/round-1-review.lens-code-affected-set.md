```yaml
lens: code-affected-set
outcome: reported
```

I reviewed the code-affected-set lens. The one stale member is the review step stencil's prior-findings rules, which the diff did not update.

**Affected set, per change:**
- **`writePriorFinding` takes a new `rulingsListed` parameter:** its only caller is `priorFindingsBlock` at `internal/burlerengine/prompt.go:537`, which the diff updates. Covered.
- **New `narrowedByRulingMark` and the closing "A ruling wins…" line in the prior-findings block:**
  - Asserted by `TestComposePrompt_PriorRounds` (both rows updated). Covered.
  - Described in `internal/burlerengine/doc.go:87-88`, updated. Covered.
  - The stencil that renders the block, `contracts/stencils/burler/burler-step-review.md:38-60` ("Rules for the prior findings"), was not updated. **Not covered (F1).**
  - `contracts/stencils/burler/burler-step-fix.md:96-121` (parent ruling rule): a ruling now reaches the fixer quoted in a carried finding's fix, so it is ordinary finding work. Nothing there goes stale. Covered.
- **`RoundContext.Rulings` field:**
  - Filled by `BuildRoundContext` and documented in `internal/shedadapters/doc.go:228` and `roundcontext.go:138`. Covered.
  - `internal/burlercli/validate.go:138` builds the context through the same function. The round check never reads `Rulings`. Covered.
  - The round-check section of `internal/burlerengine/doc.go:340-355` lists only the fields the check uses, so it needs no line. Covered.
- **`roundSnapshot.RulingDigests` / `ruling_digests` key:**
  - Written in `recordRoundStart`, whose doc is updated; read in `BuildRoundContext`.
  - `roundsnapshot.go` writes go through `internal/state`, so PATTERN-tolerant-records holds.
  - No doc under `docs/` or `contracts/` names the snapshot keys. Covered.
- **`discussionparser.RecordedRulings` / `RecordedRuling`:**
  - Callers are `rulingDigests` and `rulingsSincePreviousSnapshot`.
  - The package doc and file header are updated.
  - It lives in the discussion format's sole parser, so PATTERN-sole-parsers holds. Covered.
- **Commit message:** the `Root-Cause:` trailer names the defect the diff removes: `BuildRoundContext` never carried the rulings. There is no `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed. Covered.
- **Declared PATTERN changes:** the directive declares none. Nothing to check.

**Findings:**

F1 — MEDIUM, consistency, `contracts/stencils/burler/burler-step-review.md:46-49`
- **Summary:** the review step's prior-findings rules were left unchanged and now contradict the block the diff adds to the same prompt.
- **Evidence:**
  - The in-scope rule (line 48-49) says "Resolve it once the code does what it asks; otherwise mark it `open` and carry it". The new `narrowedByRulingMark` (`internal/burlerengine/prompt.go:445-446`) says to carry only what the rulings leave and "resolve the finding when they leave nothing to build", even though the code never did it.
  - The held rule (line 46) allows resolving a held finding "only by quoting… the title of a listed added entry". The new closing line (`internal/burlerengine/prompt.go:580`, "A ruling wins over an earlier call on the finding it bears on") invites resolving a held finding on a ruling, which is not an added entry.
  - `roundcheck.go:224` refuses that resolution through `quotesAddedTitle`.
- **Fix:** extend the stencil's rules so both match. An in-scope finding that a listed ruling leaves nothing to build is resolved, and the `answer` quotes that ruling. A held finding that is not in scope still resolves only through an added entry, whatever the rulings say. Alternatively, scope the prompt's closing line to in-scope findings.

No throwaway repositories created.

**Tool calls:**
1. Grepped for `writePriorFinding` callers, the stencil holding the prior-findings rules, and docs naming the snapshot keys. My context had only the definitions, not all callers or stencils.
2. Grepped `burler-step-review.md`, `burler-review-format.md` and `docs/` for lines about rulings, held findings and in-scope findings. My context did not have the review step stencil.
3. Read `internal/burlerengine/doc.go:338-360` and `contracts/stencils/burler/burler-step-review.md:36-60` in full, to quote the rules exactly. My context had only grep hits.
