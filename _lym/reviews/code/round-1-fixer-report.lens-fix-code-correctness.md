```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check (fix-code-correctness lens) of the code the fix changed.

**MEDIUM: `internal/kwinplace/retile.go`, `gridOrder` truncation as used by the put-back loop.** The put-back can silently leave out the window it was run to restore.
- Zones are the moved members first, then `CurrentOrder(others)`, cut at capacity. The stranded window is one of those others, ranked by its old tile and then stacking, so it can be the one cut.
- Concrete input: `APutBackBuildsNoMoreZonesThanTheScreenTakes` with window 1 stacked above 100 and 101. The put-back's zones become `[w2, w100, w101]`.
- d2 is then rebuilt a second time without w1, which stays loose over the grid.
- The report says only `apply broke`.
- This contradicts the new text in `Retile`'s doc, `doc.go` and the summary: "A window that did not get to its home is put back into the grid built on the desktop it sits on."
- The test passes only because `planWindow(1)` has the lowest stacking, so it does not pin that the returned window gets a zone.
- A fix is to order the returned windows ahead of the other windows, or to state and report the full-desktop case.

**LOW: `internal/kwinplace/retile.go`, `trimToRoom` doc comment.** "Both results stay in zone order" is false for `left`.
- `left` is `append(sitting, coming...)[room:]`, so sitting members come before coming ones.
- With `room` 0 and members `[coming key0, sitting key1]`, `left` is `[sitting, coming]`.
- The only effect is the order of the `reasonFull` entries in `not_placed`.

I found nothing else wrong by tracing the code:
- the fixed-point trim;
- the deferred `recordRetiled`, which runs before the lock is released;
- the `NotPlaced` index lookup, which cannot be -1;
- the never-nil `moved`;
- the verb's error envelope;
- `retileWindowMode` and its test;
- the contract test changes, by reading only, since that test was not run.

Tool calls made: none.
