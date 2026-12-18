```yaml
lens: fix-proposal
outcome: reported
```

Lens fix-proposal: challenge the F2 rewrite of the `summary.md` design bullet that begins `A halted child whose driver strand was live when a pass first saw the halt`.

**Finding 1: LOW.** The bullet at `_lym/landing/summary.md:41-44` is right about the code, but it sits two bullets below `summary.md:32`, which now reads as its contradiction.
- Changed text: "A strand that appears after a `none` revived marker is revived only at the next status write or due re-step, which never comes for a hand-back halt."
- Sibling text at line 32: "A strand found dead after a `none` marker is still revived once."
- `reviveDeadDriver` (`internal/battenshed/innerrun.go:985`) does revive a dead strand after a `none` marker, because it only skips when the result is found and is not `none`. So line 32 is true of a pass that runs.
- `HaltQuiet` (`internal/battenshed/innerrun_haltquiet.go:97-101`, through `readReviveResult` and the `!tried` check) counts `none` as tried. The halt then reads quiet and that pass is skipped. That is the delay the new bullet states.
- A reader of the summary sees "still revived once" at line 32 and "revived only at the next status write or due re-step… never" at lines 43-44, with nothing saying that a quiet halt skips the pass that would revive.
- The fix would be to qualify line 32, for example "…is still revived once when a pass runs; see the design bullet on the quiet halt". This is not a defect in the proposal itself, so the fixer can accept or reject it.

**Checks that held, with no finding:**
- **Live strand on the first pass:** `reviveDeadDriver` writes no marker (`innerrun.go:982-983`, the `default` arm). `HaltQuiet` then reads false for lack of a revived marker, so passes continue and a later death is caught. This matches "live when a pass first saw the halt … keeps its probe passes."
- **Re-step wording:** `HaltQuiet` goes false once the re-step check falls due (`!restep.Off &amp;&amp; !restep.NextAt.After(now)`). It never does when the re-step is off, as in a hand-back halt. The "due re-step … never comes" wording holds.
- **Rendering:** the line stays under the 120-character cap, and `lym loom validate-description` returned `ok`.

**Tool calls (2):**
1. `grep` on `innerrun_haltquiet.go`, to find where `none` is handled.
2. `sed` on `innerrun_haltquiet.go` lines 55-130 and a `grep` for `reviveResultNone`, to read `HaltQuiet`'s spent-revive logic.
3. `sed` on `innerrun.go` lines 960-1010, to read `reviveDeadDriver`'s handling of a `none` marker. My context did not hold these files.

No throwaway repositories created.
