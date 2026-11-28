```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the fix's change set agrees with the text and code around it.

1. **LOW**, `_lym/landing/summary.md`, `## Tests`. The paragraph was left as it was while the change added tests and behaviours.
   - It lists what `TestFlow_Retile` drives as "…a full home, a failed apply, a held lock and an unsupported tiling setup".
   - The change added rows for a trimmed window, a window already on a full home keeping its zone, a put-back (including a failed one), an omitted or not-landed window, an ended context, another screen and a newer window. It also added `TestRetileWindowMode` and `TestRetileVerb_RefusesOutsideAHub`.
   - Its last sentence, that the real-desktop contract test was not run, still holds for the two-window version.

2. **LOW**, `internal/kwinplace/retile.go`, `recordRetiled`'s doc. It still says "records each window put back as last seen on its home".
   - The same change rewrote `Retile`'s doc from "The windows put back are recorded" to "The windows put on their home are recorded".
   - It also gave "put back" a new meaning: "A window that did not get to its home is put back into the grid built on the desktop it sits on."
   - Those put-back windows are exactly the ones `recordRetiled` does not record, so its doc now reads as the opposite of the code.

3. **LOW**, `_lym/landing/summary.md`, the rewritten bullet "its home has no zone left once the desktop's other windows are counted; a window already on its home keeps its zone over one coming from elsewhere." The line is well over 120 characters, which breaks the prose line-length rule. It should break at the semicolon.

I found no other disagreement. `internal/reedcli/doc.go:30`, `docs/overview.md:349`, the `kwinplace` package doc and the verb's help still agree with the changed behaviour as far as they describe it.

Tool calls:
- One `grep` for "retile" and `ApplyOrder.Moved` across the Markdown, `doc.go` and YAML files: the context did not show which other documents describe the retile.
