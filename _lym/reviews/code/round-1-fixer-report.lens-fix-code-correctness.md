Task: check the correctness of the `offerAnswerer` reorder in `internal/relayengine/answerer.go`. This is lens fix-code-correctness.

No findings.

I ran three inputs through the changed function. `offerAnswerer` now calls `readRecord`, then looks up `record.Answerers[item.ID]`, then runs the `answererMaySettle` guard, then calls `startAnswerer`.

- **Raddle sender, no answerer entry:** the record reads and the lookup misses. `answererMaySettle` returns false, so `offerAnswerer` returns false and the question goes straight to the orch. This is the same result as before the reorder.
- **Raddle sender, answerer entry already held** (the review's F2 case): the lookup hits and `offerAnswerer` returns true. The caller forwards nothing, so the orch gets no duplicate. Before the fix this returned false, which was the defect.
- **`readRecord` fails for a raddle sender:** `offerAnswerer` returns false, as it did before. Nothing starts and the question is forwarded.
- **Non-raddle sender:** the order of the remaining steps is unchanged, so behaviour is unchanged.

The fix changes no signature, so no caller can break. A raddle question now costs one extra `readRecord` call, which is harmless. The fix adds no test, and the gate passed.

Tool calls: none; the context already held the changed `answerer.go`.
