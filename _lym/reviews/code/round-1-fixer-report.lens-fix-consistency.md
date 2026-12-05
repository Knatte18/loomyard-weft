```yaml
lens: fix-consistency
outcome: reported
```

No findings.

Notes on what I checked:
- **F2:** `docs/languages.md:65-66` and `internal/loomcli/doc.go:181` already describe `loom fmt` through the language rows. The new `docs/overview.md` text agrees with both.
- **F2, edit directive:** the edit-directive stencils and `internal/editdirective/doc.go` say "A Go file's formatting is fixed with `lym loom fmt`". That is still true, since Go is a row with a formatter.
- **F3:** no other copy of the "`.go` or `.cs` one" glyph-unit rule remains outside archived research prompts. `contracts/stencils/loom/loom-rubric-plan-review.md:106` lists "`.go` or `.cs`" as example source-file targets of an `Edit` card. That is a different rule, so I left it.
- **F4:** only `pattern/PATTERN-language-table.md` states the exempt set, so there is no twin.
- **F7:** the new empty-extension refusal text matches the style of the neighbouring refusals. The command help at `internal/loomcli/fmtverb.go:155` already says "of a language lym ships a formatter for".

Throwaway repositories created: none.

Tool calls:
1. Grep over `.go`, `.md` and `.yaml` files for Go-only `fmt` wording and the `.go`/`.cs` rule. My context lacked every twin of the changed text.
2. Grep for `loom fmt` mentions and `internal/langtable` exemption mentions. My context lacked the other docs and stencils that describe `fmt` or the exempt set.
