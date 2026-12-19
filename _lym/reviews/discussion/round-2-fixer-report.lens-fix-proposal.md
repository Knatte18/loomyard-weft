```yaml
lens: fix-proposal
outcome: reported
```

fix-proposal lens: I challenged the two proposals the fixer carried out as written, F1 (D4) and F2 (D7).

1. **MEDIUM. The new D4 hider rule can't express the hider shapes its own evidence cites.**
   - **Changed text:** `decision-record.md`, D4, root-package bullet: "and one hider type per capability set a test needs absent, embedding only the `Engine` interface over a `fakeEngine`".
   - **Summary:** A test that needs one capability absent while others stay present (for example, paste kept but signal parsing hidden) needs a hider that also embeds the kept capability interfaces and wraps a capability wrapper, not a plain `fakeEngine`. The proposed wording forbids that shape, so the parserless and clearless paste branches lose their route.
   - **Evidence:**
     - `internal/shuttleengine/session_test.go:603-610`: `parserlessPasteEngine` embeds `Engine`, `TextPaster`, `InputBoxReader`, `InputBoxClearer`, `SessionCycler` and `RemoteController`.
     - `session_test.go:613-619`: `clearlessPasteEngine` is the same without `InputBoxClearer`.
     - `session_test.go:663` and `:665`: both wrap `slash`, a `slashPasteEngine` (`session_test.go:526`), not a plain `fakeEngine`.
     - The review's F1 fix itself cites `session_test.go:604` and `:614` as types that reach absent branches today.
   - **Concrete case:** under the new D4, the rig can't build an engine that has `TextPaster` but no `SessionSignalParser`. The only admitted hider exposes `Engine` alone, which hides the paste path too, so the parserless-paste branch becomes unreachable.
   - **Change that closes it:** "embedding the `Engine` interface and the capability interfaces the set keeps, over a rig engine".

2. **LOW. D7's pass condition has no way forward when the before call fails.**
   - **Changed text:** D7: "a call counts as a measurement only when it passed with no failed package."
   - **Summary:** If the unchanged packages fail their `tier1` run before the first change (a flake, or a test that is already broken), D7 has no before figure. The run is told neither to retry nor to record the gap.
   - **Evidence:** Text in context only; this is a gap in the condition, not a contradiction with the code. "Passed" already implies no failed package, so the extra clause adds nothing.

I created no throwaway repositories.

Tool calls:
- `session_test.go:596-630`, the `fakeEngine` assertions and the `struct{ Engine }` hiders: my context lacked the shape of the `Engine`-embedding types at `:604`/`:614` that the review cites.
- grep for `slashPasteEngine` and the call sites that build `parserlessPasteEngine`/`clearlessPasteEngine`: my context lacked what those hiders wrap.
