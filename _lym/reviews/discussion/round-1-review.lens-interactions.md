```yaml
lens: interactions
outcome: reported
```

Lens: interactions. I checked each pair of decisions that share state, then each criterion and constraint against the decisions it touches.

**Pairs checked:**
- D1 × D2 (both add to `Shape`/`Registration`, existing fields unchanged): held for the existing callers. It breaks against D2's own key claim (F1).
- D2 internal: "the mark keys the template slot" against "the closed set of `hubforge.Shapes` does not change": broken (F1).
- D2 × D3 (a one-repository base with a second clone; the one-URL `CloneSecond` path; every step follows the board's upstream): held.
- D3 × D3's copy steps (the existing fold `commitRelocatedBinding`, then bringing the second board to the pushed tip): broken (F2).
- D3 × D4 (a second-clone template against the two-copy floor): broken (F3).
- D3 × D6 (part 1 proves D3 on `fabricengine`): broken; it falls with F3.
- D2 × D4 (a one-repository template against the two-copy floor): held, narrowly. `fabricengine`'s `newBroadOneRepoHub` has two callers (archive expiry and squash).
- D4 × D5 (shared registration, private copy per writer, extra pair added per test): held.
- D3 × D5 (a private copy also holds the second hub): held. D5's "about seven git processes a copy" understates a second-clone copy, but it only feeds a rationale.
- D7 × D6 (a before run on each part's merge base; part 1 changes every template's copy path): held. The per-part before run isolates the effect.
- D7 × D4 (a missed target is excused by naming the per-test hubs D4 leaves): held as an interaction. The bound itself belongs to bound-breaker.
- D8 × D4 (registrations beside the package helpers; the cap counts call sites): held. A `Registration` literal is no call site, and copy calls fold into helpers.
- D8 × D3 (`CloneSecond` refused inside a build): held.
- D6 × D9 (part 1 writes the doc and pattern background, part 4 writes the study preamble): held.
- D6 × Auto-mode assumptions (who files the parts): broken (F4).
- D9 × PATTERN entries: held. Only the background of `PATTERN-test-isolation` changes, so no `## PATTERN changes` entry is needed.
- Constraint "a template is a CloneAndWire hub, never a copy of another template" × D3 (second clone from the template's own bares): held.
- Constraint "no wrapper type, return `*hubforge.Hub`" × D3 ("a copy hands the test both hubs"): held, provided both are returned as `*Hub`.
- Constraint "the fold's push overrides the configured refspec" × D2: held. I confirmed it in the handler's scratch run: `push --force origin HEAD` lands on `refs/heads/main`.
- Criterion D1/D2 "each copy gets its own template" × D2: broken. The criterion passes by construction (F1).
- Criterion D3 × D3: held as written, but no move in the code satisfies it unless F2 is settled.
- Criterion D2 (`battencli` before and after part 1) × D2's two-origin bound × D7's runs: held.
- Criteria D7, D8 and D6 against their decisions: held.

**Findings:**

**F1 — MEDIUM, design.** Location: `decision-record.md` D2, first paragraph, and the criterion "D1, D2".
- D2 says the one-repository mark "is part of the shape's name, which keys the template slot" and so keeps a one-repository base from sharing a key with the two-origin base.
- A registration's slot is keyed by `Registration.Key` alone (`internal/hubforge/template.go:135-150`, `slotFor`).
- `Shape.name()` keys only the closed set (`template.go:84-103`), and D2 keeps that set unchanged. So the mark keys nothing.
- What separates two registrations is the author's `Key`. That also holds for two templates that differ only in the second clone (D3), and the record never says so.
- The criterion "each copy gets its own template" then passes by construction whenever the keys differ, and pins nothing D2 adds.
- Fix: state that `Registration.Key` alone separates templates, including two that differ only in hub kind or second clone, and drop the shape-name keying claim and its criterion clause. Or put the mark in the key derivation explicitly.

**F2 — MEDIUM, design.** Location: D3, the copy steps ("it then brings the second hub's board to that pushed tip").
- The fold in `commitRelocatedBinding` (`template.go:475-480`) amends the board's tip and force-pushes it. The second board's HEAD, the template's tip, is then not an ancestor of the pushed tip, so a fast-forward or a pull cannot reach it.
- The relocation also rewrote the second board's working-tree `.lym-warp` binding (`template.go:589-595`), so that board is dirty against its HEAD before the move.
- D3 names neither the move (a fetch and hard reset onto the upstream) nor the dirty file. A plan that reaches for the hub's normal board pull or a fast-forward fails on every second-clone copy.
- Fix: D3 states that the second board is reset to the pushed tip after a fetch, discarding its relocated working-tree binding, which the pushed commit already holds.

**F3 — MEDIUM, design.** Location: D3 against D4, and D6 part 1's rationale.
- D4 declares a registration only when two tests or table rows copy it.
- Every `CloneSecond` start hub the manifest shows is copied once:
  - `fabricengine` `squashBoardFlow` runs once on a two-origin hub and once on a one-repository hub, two different templates (`broadsquash_test.go:36,39,59`).
  - `pairteardown` `TestReadRunPulled` copies it once (`runread_integration_test.go:42`).
  - `fabriccli` anchor subtest and `TestCommand_PullHub` copy it once each (`anchor_integration_test.go:272`, `hubpull_integration_test.go:97`).
  - `boardengine` uses it in one subtest (`boltreplay_integration_test.go:537`).
- So under D4, D3's mechanism yields no registration, and part 1 cannot "prove" it on `fabricengine`.
- The support log's rejected alternative ("Templates for every one-off one-repository or second-clone hub … saves nothing") and Turn 1 ("mostly one-offs") say the same.
- Fix: count the second-clone start hubs under D4's rule and record the count. If none reaches two copies, drop D3, or state which tests share one.

**F4 — LOW, consistency.** Location: D6 against `## Auto-mode assumptions`, first bullet.
- D6 says "The motif run files four parts".
- The assumption says "the parent may merge or reorder parts when it files them".
- The two name different filers of the same parts.
- Fix: name one filer in both places.

Tool calls: none. Every check above used code and records already in my inherited context. I created no throwaway repository.
