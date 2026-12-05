```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer applied as proposed (F1–F7), using the lens fix-proposal.

**LOW — F1: `farm_language` is an unvalidated free string**
- Changed text: `Gate.FarmLanguage` and `parseRow` in `internal/langtable/langtable.go`, and `farmLanguage` in `internal/gatecli/farmroute.go`.
- Summary: a misspelt value such as `farm_language: dotnte` parses cleanly and goes to the farm as an unknown `farmwire.Language`.
- Evidence:
  - `parseRow` copies the string through unchecked, while every other fact that names a kind is checked against a declared set.
  - The review's own fix chose a string because langtable imports only the standard library. That is why no check runs against farmwire's languages.
  - `farmLanguage` returns the cast value, so `farmBar` sees non-empty and lets the run go. The farm side then receives a language it does not know.
  - Parse's stated purpose is that a misspelt fact never reads as its zero value, and this fact can still go wrong silently.
- Possible cover: one `internal/gatecli` test that every shipped row's `FarmLanguage` is empty or a language farmwire declares. I did not check whether farmwire exposes such a list.

No other finding. Checked and found sound:
- **F1, empty scoper:** `farmLanguage` still returns Go for it.
- **F1, unknown scoper:** it still returns empty, because the zero row has an empty `FarmLanguage`.
- **F6:** a second `Decode` after the first returns `io.EOF` for a single-document file, so valid tables are unaffected. I did not verify how yaml.v3 treats a lone trailing `---`; at worst such a file is refused.
- **F7:** the dropped none and dotnet red-first rows are still pinned per row in `langtable_test.go`.

I made no tool calls and created no throwaway repositories.
