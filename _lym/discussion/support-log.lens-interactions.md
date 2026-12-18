```yaml
lens: interactions
outcome: reported
```

Interactions lens: I checked each pair of the record's decisions that act on the same state, plus each criterion and constraint against the decisions it touches.

**Findings**

1. MEDIUM, D2 × D3: the record does not say how a one-repository base and a second clone combine, and D3's fold contradicts D2's.
   - D3 says the copy "pushes it as today", meaning `refs/heads/&lt;branch&gt;` of the records bare.
   - D2 says the build check and the fold must follow the board's own upstream under `refs/lym/`.
   - For a registration with both marks, D3's step as written takes the path D2 says is wrong.
   - `CloneSecond`'s own doc treats a one-repository second clone as a different, one-URL clone, so the clone call differs too.
   - Fix: either D3 states it uses D2's upstream-following fold and the one-URL clone for a one-repository base, or D2 and D3 state that a registration cannot carry both marks.

2. MEDIUM, D2 (the new closed shape) against the existing shape keying: the new shape collides with the existing two-origin `.` shape.
   - `Shape.name()` is `Anchor + "+" + pairs`, so the new one-repository `.` shape with no pair has the name `.+`, the same as the two-origin `.` shape.
   - `shapeRegistrations` and `templateSlots` both key on that name. `CopyHub` would hand out whichever template was built first, or `slotFor` would fail with "two different registrations share the key".
   - D2 must say the one-repository mark is part of the shape's name and key. The same applies to a registration's base, since failure messages cite the base name.
   - Evidence: the `template.go` code the writer read, the `name()` and `shapeRegistrations` definitions.

3. MEDIUM, D8 × D1/D4: D8's rationale for "the cap never rises" misses new call sites.
   - D8 says moving a pair into a build function keeps its call site.
   - D4 also adds sites: each new registration's `Build` body (`AddPairWith`), and a `CopyRegistered` call at each use, or in a helper.
   - Tests that keep per-test `AddPair` for one-offs keep their sites too.
   - `scankit.RequireFixtureBuilderCap` counts every hubforge call site, so `fabricengine`'s count can go above 66.
   - D8 then forbids raising the cap, so part 1 could fail its own tier0 test.
   - Fix: D8 either states the bound as "the count may not rise above the cap, so the move consolidates helpers", or allows a stated rise.

4. MEDIUM, D2/D3 × D7: a hubforge change made in part 1 can raise the costs of packages the part does not move.
   - If D2's upstream-following fold adds git calls to every copy, for example a `rev-parse @{upstream}` or a `for-each-ref`, every package that copies templates pays them.
   - That includes `loomcli`, `battencli` and the parts 2–4 packages.
   - D7 forbids a baseline raise, and any touched package that rises past its baseline fails cost judging.
   - Fix: D2 states that the two-origin copy path's git calls per copy do not change, or that the upstream is resolved once at build time and stored on the template.

5. LOW, the acceptance criteria for D1, D4 and D5 against the existing `battencli` registrations.
   - "Every registration is copied by at least two tests or table rows" reads as covering registrations this task does not create, such as `battencli`'s six in `hubtemplates_integration_test.go`, and `loomcli`'s, which is out of scope.
   - Fix: limit the criterion to registrations this task adds or changes.

**Pairs checked**

| Pair | Verdict |
|---|---|
| D1 × D2 (base pairs on a one-repository base) | held |
| D1 × D3 (build runs before the second clone) | held |
| D2 × D3 (fold and clone for a combined registration) | broken (finding 1) |
| D2 closed shape × the existing shape keying | broken (finding 2) |
| D3 × `requireBoardAtUpstreamTip` (check on the first board only; the second clone is made after it) | held |
| D3 × D5 (each test gets both hubs privately) | held |
| D4 × D5 (shared registration, private copies) | held |
| D4 × D7 (two-copy floor against the targets; the missed-target clause covers it) | held |
| D4/D1 × D8 (call-site count) | broken (finding 3) |
| D2/D3 × D7 (copy cost and other packages' baselines) | broken (finding 4) |
| D6 × D7 (merge-base "before" figure per part) | held |
| D6 × D9 (doc in part 1, preamble in part 4) | held |
| D5 × `SharedHub` (no shared form for registrations; the new one-repository shape becomes shareable through the closed set) | held |
| AC D2 × D2 (two-origin and one-repository rows) | held, given finding 2's fix |
| AC D3 × D3 | held, for a two-origin base only (finding 1) |
| AC for D1, D4, D5 × existing registrations | weak (finding 5) |
| Constraint "never a copy of another template" × D3 (second clone is a fresh `CloneAndWire`) | held |
| Constraint tier 2 figures × D7 table | consistent |

Further tool calls: none.
