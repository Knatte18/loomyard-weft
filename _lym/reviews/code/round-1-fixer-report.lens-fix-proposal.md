```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals that the fix carried out.

Findings:

1. **LOW**: `internal/gatecli/doc.go`, the new line "A `--card` call reads the files its cards name for `input_paths`, every file of a named symbol's package directory".
   - The claim does not hold under a C# or Python plan. quarry's `Glyph.UnitPath` returns `"", false` for both (`glyph/unitpath.go:26-27`), so `refUnit`, `RefFile` and `RefScope` all fail.
   - `cardTargetFiles` then marks the target `unknown`, and no directory is read. Every symbol card of such a plan widens to whole every tier of another row that declares `input_paths`.
   - The behaviour is on the safe side, and `docs/languages.md` mentions the unknown case. `doc.go` omits it, and the F2 proposal ("When that directory cannot be read") assumed every symbol has a directory.

2. **LOW**: `internal/gateslot/doc.go`, "Such a tier belongs to no language's tiers. A tier covers only tiers of its own language", left unchanged beside the F4 change.
   - `checkTiersTogether` now compares `TestedLanguage`, so a tier that counts another language's tests can cover, or be covered by, tiers of the language it counts.
   - Example: in a go hub, tier0 has `scoper: dotnet`, and tier1 has no scoper, `counter: vstest` and `covers: [0]`. The load refused this before (go against dotnet) and accepts it now.
   - The run stays sound, since tier1 runs whole. The package doc's "its own language" now reads against its "belongs to no language's tiers" sentence.

One note outside my lens: F10 asked both `--guards` refusals to offer `gate.tiers.<tier>.scoper` set to `go`. The non-config branch in `planTierRuns` still offers only "drop --guards", so the report should either say why or mark F10 `fixed-differently`.

I found no concrete breakage in the proposals for F1, F3, F6, F7, F8, F9, F11 or F12. I created no throwaway repositories.

Tool calls:
- `grep` of `hasFileExtension` and quarry's `UnitPath`: my context did not show how dotted C# and Python units map to files.
- `grep` of `Config.InputChange`: my context did not show whether the whole-directory listing lets inert files match `input_paths` (it does not).
