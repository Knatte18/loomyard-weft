```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fix carried out (fix-proposal lens).

**Findings**

1. **MEDIUM**: `internal/kwinplace/retile.go`, `gridOrder` truncation with the put-back loop, plus the doc lines in `Retile`, `doc.go` and `_lym/landing/summary.md` (F3's proposal, "re-plan it with those members put back among its others").
   - **Defect:** the proposal does not hold on a desktop that an incoming member has filled, and the stated put-back guarantee is then false.
   - **Case:** capacity is 3. d2 holds foreign windows w100 and w101, plus hub window w1, which is homed on d3. Hub window w2 comes in to d2 from d1. d2 is applied as `[w2, w100, w101]`, then d3 fails. The put-back has four windows for three zones, so `zones[:cap]` drops whichever window `CurrentOrder` ranks last.
   - **In the new test row:** `APutBackBuildsNoMoreZonesThanTheScreenTakes` expects `[w2, w1, w100]`. So w101, a window of no hub that was tiled before the retile, is unmanaged by `buildGrid` and left loose, and no list in the report names it.
   - **Other ordering:** if w1 ranks after the foreign windows (higher stacking and no tile match), w1 itself is dropped. That is the F3 defect again, while the report reason does not say so.
   - **Docs:** they say flatly that "A window that did not get to its home is put back into the grid built on the desktop it sits on".

2. **LOW**: `internal/kwinplace/retile.go`, put-back loop (F3's and F4's proposals).
   - **Defect:** the loop assumes a stranded window is still where the first snapshot showed it.
   - **Case:** an apply can return an error after its script has already run, for example when the end marker is not read from the journal in time. `apply.js` has then moved w1 to d3. The put-back on d2 still lists w1 in `Zones` but not in `Moved`, so `zones[i].manage(w1)` runs on d2's tile for a window that now sits on d3. The report says w1 was not placed.
   - **Not verified:** what KWin does with `manage` on a window from another desktop.

No case found against the proposals as carried out for F1, F4's landed check, F6, F7, F8, F9, F10, F11, F12 or F13. For F6, `TestRetileWindowMode` does fail with the empty-slug mapping removed, going by the `TaskSettingChain` and `ParentOf` code: the prime would read `next`.

Tool calls: none.
