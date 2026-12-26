```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that were carried out as proposed. Two concrete breakages; nothing else found in F1, F2, F4, F6-F8 or F10-F13.

1. **MEDIUM (F3)**: `namesDottedUnit` / `sourceFileRow` in `internal/planparser/reflanguage.go`, and the matching carve-out added to `contracts/specs/loom-plan-spec.md`. In a `language: python` or `csharp` plan, a root-level member of a language whose units are file paths is now read as the plan's own dotted name.
   - Case: a python plan whose card targets `build.rs#main` (or `vite.config.ts#default`) and names no `build.rs` elsewhere.
   - Before, `sourceFileRow` read it as rust. Now the python alphabet parses it (the new test shows it parses `app.rs#load`), so it names no source file.
   - `readRefLanguages` then records no rust row at all, `memberAlphabets` yields python only, and resolve looks for a Python module `build.rs`.
   - The way out is to name `build.rs` under `Uses`; naming it as a target beside the member trips `redundant-file-target`.
   - The proposal's "unless some card also names the unit" accepts this trade. A narrower rule would keep the file reading when the unit exists as a file, or when the other language spells units as paths and nothing suggests a module; at least the trade belongs in the report.
   - I traced this through the code and did not run it.

2. **MEDIUM (F9)**: the `!namesOtherRowsOnly(plan, ref)` branch in `RefReadings`. The review said `createHandleReadings` "needs no change", but it picks its path by the parse error's language.
   - Go has `namesRejectedBodies: true` (`internal/planglyph/alphabet.go:55`), so a Go `Create` handle body that Go's parser rejects is still sent to quarry, which answers the draft from the head. C# has no such path.
   - Case: a go plan whose card creates such a Go handle and lists a `.cs` file under `Uses`, which is an ordinary mixed card. The error is now C#'s, so the handle gets a blocking `handle-name-failed` reading "is not a C# glyph" where it used to be named and canonicalised.
   - The same mixed card with a malformed Go ref such as `internal/foo#Bar#extra` now gets C#'s parse error in `glyph-malformed`.
   - A sound narrowing is to use the other language's error only when the body is not path-unit shaped (no slash in the unit), or when Go's rejected-body path does not apply.
   - I did not run a concrete Go draft body that reaches the naming path.

Calls made:
- One `grep` for `namesRejectedBodies` in `internal/planglyph` and for glyph alphabets in `languages.yaml`: my context lacked which alphabets set the flag and which rows (typescript, rust) have alphabets.

No throwaway repository was created.
