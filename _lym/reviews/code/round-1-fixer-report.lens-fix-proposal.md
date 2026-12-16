```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fixer carried out as proposed.

**LOW**: `internal/sandboxhub/runner.go`, doc comments on `Result` and `cappedBuffer` (F11).
The proposal replaced the name `OutputCap` with the literal "8 MiB" in both comments. The value now lives in the constant and twice more in prose, so changing `OutputCap` would leave both comments false with nothing to catch it. This breaks `prose`'s "Don't pin a perishable specific" rule. Wording such as "the output cap", with no number, would satisfy both that rule and F11.

I built no breaking case for the other proposals (F1–F7, F9, F10):
- **F1:** `driftengine.Defer` and the drift packages have no second caller-strand check that would refuse an admitted sandbox `drift defer`.

Calls made:
- One `grep` over `internal/driftengine`, `driftcli` and `fabricengine` for caller checks, plus the body of `Defer`. My context lacked the engine side of `drift defer`.

No throwaway repositories created.
