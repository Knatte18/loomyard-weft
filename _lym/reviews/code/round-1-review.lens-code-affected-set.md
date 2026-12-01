```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each behavior the diff changes, I listed what calls, reads, asserts or describes it, and flagged any of those the diff leaves wrong.

**What each change affects, and whether it is covered**

1. **`forEachTranscriptLine` now delegates to `decodeTranscriptLines`** (`audit.go:193-232`).
   - Callers at `audit.go:117`, `:310` and `:399` keep the same signature and behavior. Covered.
   - `audit_streaming_test.go:1,38,61,131` still exercises the function through its unchanged entry point. Covered.
   - Its doc comment (`audit.go:177-192`) still justifies streaming and `bufio.Reader.ReadString` over `bufio.Scanner`. The `ReadString` call that rationale defends has moved to `decodeTranscriptLines`, whose doc does not carry it. **Not covered** (F1).
2. **`SessionNameDrift` reads through `nameScans`** (`sessionname.go:48`).
   - Interface contract at `reedengine/namerepair.go:46-48` ("logs why and answers false") is unchanged in behavior. Covered.
   - Production wiring goes `shuttleengines.SessionNamers` (`shuttleengines.go:246-256`) → `NewForWorktree` → `NewFromConfig`, which now sets `nameScans`. It is built once per watched session at `reedcli/watchdog.go:369`. Covered.
   - Fake namers (`namerepair_test.go:33`, `shuttleengines_test.go:276`) are untouched by the change. Covered.
   - `pattern/PATTERN-shuttle-provider-seam.md:20` says only how a namer reaches reed, and that still holds. Covered.
3. **`Claude` gains a `nameScans` field** (`claudeengine.go:44-69, 75-91`).
   - The struct doc's sentence on shared mutable state was updated in the same diff. Covered.
   - The `cmd/lym/testonlycode_linux_test.go:61` entry for `New` ("unexported state included") still holds. Covered.
   - The bare `&claudeengine.Claude{}` at `shuttleengines_test.go:346` calls only `InstructionFiles`, so the nil field cannot affect it. Covered.
4. **Docs describing how the name check reads transcripts.**
   - `docs/research/hub-services-cpu-profile.md:22,148-150` describes whole reads. The document declares itself a measurement report that is not kept current (line 3), so the prose rule's measurement-report exception and the rubric's quoted-figure bullet exempt it. Covered.
   - No other doc, stencil or fixture describes the name check's reads. Covered.
5. **Declared PATTERN changes:** the directive declares none, so there is nothing to land.
6. **Commit messages and departures** (3cd960e9e, 8366717c5): neither carries a `Pattern-Departure:` or `Loosened-Check:` trailer, and no listed PATTERN entry forbids this change's approach. No departure finding from this lens.

**Findings**

- **F1.** Severity: LOW. Class: `consistency`. Location: `internal/shuttleengine/claudeengine/audit.go:190-192` and `:204-210`.
  - Summary: the reason for choosing `bufio.Reader.ReadString` over `bufio.Scanner` stays on `forEachTranscriptLine`, but the `ReadString` call now lives in `decodeTranscriptLines`. A reader of `decodeTranscriptLines` loses the warning that `Scanner`'s 64 KiB token cap would break long transcript lines.
  - Evidence: `audit.go:190-192` (rationale on the wrapper), `audit.go:211-214` (the moved `bufio.NewReader` and `ReadString`), `audit.go:204-209` (the new doc, which lacks it).
  - Fix: move the `ReadString`/`Scanner` paragraph onto `decodeTranscriptLines`' doc comment.

Tool calls:
- grep of Go and Markdown for whole-transcript, name-repair, `nameReads` and `custom-title` mentions: to find docs and comments describing the changed reads, which the manifest did not cover.
- grep of the claudeengine package doc, `audit_streaming_test.go` and the two PATTERN backgrounds: to check the package doc, the streaming test's claims and the seam rule's wording, none of which the manifest held.
