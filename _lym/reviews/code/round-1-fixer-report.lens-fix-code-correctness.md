```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code the fix changed (lens fix-code-correctness).

**1. BLOCKING: a missing root-level source file of a language with dotted units is no longer reported by `path-missing`.**
- **Changed text:** `selfReadings` and `readsAsDottedName` in `internal/planparser/reflanguage.go`, and the new `readsAsDottedName` skip in `checkPathMissing` (`validate.go`). This is the F2 fix.
- **Trace:** take a `language: go` plan with one card `Edit: Program.cs`, where the file is not on disk.
  - The target canonicalizes to `Program.cs#`.
  - `readRefLanguages` puts `dotnet` in `beside["Program.cs#"]`, because the ref is itself a `.cs` file.
  - `selfReadings` takes the Go path reading. `isDottedName("Program.cs")` is true and C# units are no paths, so it appends the C# namespace reading.
  - That reading has no `UnitPath`, so `readsAsDottedName` is true and the finding is skipped.
- **Result:** before the fix this was `path-missing`. A missing `setup.py`, and a `Uses:` of either file, behave the same, with no other language's file anywhere in the plan.
- **Scope of the accepted cost:** F2 accepted only that a file such as `README.md#` goes unreported beside a C# or Python file, not the source file itself.
- **Side effect:** `selfGlyphsHold` also gets a namespace or module reading `Program.cs` or `setup.py` for a plain file target.
- **Likely fix:** in `selfReadings`, add no dotted reading when `sourceFileRow(plan, ref)` reports a source file, so the guard reads `if !isDottedName(unit) || isSource`. Then add a `path-missing` row with a go plan and a missing root `Program.cs`.
- **Evidence:** read from the code, not run. The existing row "csharp: a slash-free self glyph has no path to check" shows that the C# alphabet takes `README.md#` as a name.

I found nothing else:
- The F1 `ownSeen` branch, the re-sign reading loop, the F9 error choice, the mismatch wording and the `namesGoFile` callers held on the inputs I traced.
- The new tests were each shown failing with their defect in place.

Tool calls: none.
