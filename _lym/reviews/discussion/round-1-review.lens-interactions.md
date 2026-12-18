```yaml
lens: interactions
outcome: reported
```

Pairs checked:
- D1 × D2 (shape name, slot key, unchanged fields): **broken** — D2 claims the one-repository mark separates slots, but a registration's slot is keyed by `Registration.Key`, never by the shape name.
- D2 × D3 (one-repository base with a second clone): held — D3 names the one-URL clone and has every step follow the board's own upstream.
- D3 fold × D3 second-board catch-up (one board branch): **broken** — the amend makes the pushed tip a non-descendant of the second board's HEAD.
- D3 × D4 (second-clone registration vs two-copy floor): **broken** — no second-clone start hub in the seven packages is copied twice.
- D2 × D4 (one-repository registrations vs floor): held — `fabricengine`'s `newBroadOneRepoHub` has two callers, `battencli` catch-up two rows.
- D3 × D5 (writers take copies; second clone in the copy): held.
- D3 × D8 (second-clone builders vs `builderCallCap`): held — a registration replaces the `CloneSecond` site.
- D4 × D8 (registrations beside helpers vs folding into helpers): held.
- D4 × D7 (per-test leftovers vs targets; miss names tests): held.
- D6 × D7 (each part's merge base includes earlier parts): held.
- D6 × D9 (study preamble in part 4 only): **broken** — parts 1–3 act on the study without updating its preamble.
- D2 bound × D2 battencli criterion: held.
- D2/D3 × Constraint fact on `push --force origin HEAD`: held as stated; both route the fold via the board's own upstream.
- AC D1,D2 × D2: **broken** — "each copy gets its own template" checks what distinct keys already guarantee, not the mark.
- AC D3 × D3: held for the end state, but inherits the fold × catch-up break.

Findings:

1. **MEDIUM, design — D3, `_lym/discussion/decision-record.md:58-61`.** The copy's fold amends the first board's tip, so the second board cannot be "brought" to the pushed tip by any fast-forward. D3 has the first board catch up to the tip (possibly the second clone's walk commit); `commitRelocatedBinding` (`internal/hubforge/template.go:478-479`) then runs `commit --amend` and `push --force`, replacing that tip with a commit that is not a descendant of the second board's HEAD. D3 says only "brings the second hub's board to that pushed tip"; a `Bolt.Pull` would see the old tip as unpushed and replay it, leaving the second board ahead of its upstream — breaking D3's "both boards clean" and the D3 criterion. Also, "keeping every commit both clones made" holds for content, not commit ids. Fix: D3 names the step that moves the second board onto the amended tip (a hard reset of its branch and tracking ref to the pushed commit) and drops the "keeping every commit" wording.

2. **MEDIUM, design — D3 vs D4, `_lym/discussion/decision-record.md:52-66` and `:71`.** D4's two-copy floor leaves D3's mechanism with no registration in the seven packages. Every `CloneSecond` start hub there is single-use: `fabricengine`'s squash flow once per hub kind (`broadsquash_test.go:36-39,59`), `fabriccli`'s single anchor row (`anchor_integration_test.go:270-272`) and `TestCommand_PullHub` (`hubpull_integration_test.go:95-97`), `pairteardown`'s `TestReadRunPulled`, whose second clone follows a per-test status write (`runread_integration_test.go:38-42`), and `boardengine`'s single row (`boltreplay_integration_test.go:536-537`). Support log Turn 1 itself calls these "mostly one-offs" and its rejected alternative "Templates for every one-off … second-clone hub" applies. D3 still adds a build step, a two-board catch-up/fold and two teardowns to hubforge, plus a tier1 criterion. Fix: name the tests that would share a second-clone registration under D4, or drop D3, its criterion and its D9 doc line, keeping `CloneSecond` per test.

3. **MEDIUM, design — D9 vs D6, `_lym/discussion/decision-record.md:126-130`.** `PATTERN-research-preamble` requires the preamble and index update "in the same change" that acts on a study. Parts 1–3 each land a change acting on `docs/research/test-git-call-sources.md`, but D9 updates the preamble only in part 4, so after parts 1–3 land the index still says "Outcome: open; nothing has yet acted on the study" (`docs/research/README.md:573`), which is false. Fix: part 1 updates the preamble's outcome and index entry to say the study is being acted on by this task's parts, and part 4 marks it `acted-on`.

4. **LOW, consistency — D2 vs D1/`Registration.Key`, `_lym/discussion/decision-record.md:41-42`, AC D1,D2 at `:155`.** D2 says the mark is part of the shape's name "which keys the template slot"; `slotFor` keys the slot by `registration.Key` (`template.go:139`), and the shape name keys only the closed set's `shapeRegistrations` (`template.go:85-91`), which D2 leaves unchanged. The mark therefore separates nothing for a registration; two registrations differing only in the mark (or only in D3's second clone) are separated by their package-chosen keys, and `slotFor` refuses a shared key (`template.go:146-148`). The criterion's "each copy gets its own template" thus checks the existing key rule, not D2. Fix: state that the registration's `Key` separates templates and that the mark only names the fixture in failures; have the criterion assert the one-repository copy's layout, not separation.

Tool calls: none. Throwaway repositories: none created.
