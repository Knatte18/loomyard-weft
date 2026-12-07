```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code changed by the F1/F3 fix (`displayName`, `createHandleGlyph` wording, the stricter alphabet test).

no findings

Traced:
- `createHandleGlyph` with a rejected Python body (`shapes.circle#Circle.draw(int)`): `ParseRef` returns a `*glyph.ParseError` with `Lang` python, `codeOf` returns the Python entry, `namesRejectedBodies` is false, and the detail reads "is not a Python glyph". C# reads "is not a C# glyph". Go takes the `namesRejectedBodies` branch and never prints `displayName`. The signature and the `ok` results are unchanged. The earlier grep found no other site holding the old wording.
- `TestAlphabetCodes_CoverEveryTableAlphabet`: a missing entry reports and `continue`s. A blank function field, an empty `displayName`, or an empty `rejectedBodyWay` with `namesRejectedBodies` false each reports an error. Go's empty `rejectedBodyWay` passes. Blanking Python's `resignWay` made the test fail, and after the restore `git status` and `git diff` were empty.

No further tool calls made. No throwaway repositories created.
