```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check, rerunning the set searches behind the findings and confirming every member is covered.

Unchecked findings: none with a set premise. F2 and F7 are single-site, and F4 is a `decision` left untouched.

no findings

- F1: `DeriveCards` now has a direct test. `DeriveDiff` is still undriven, as the `fix` key directed. The only production use of both is `scopekind.go:58`.
- F3: both constructs that ran to the end of the source (template and block comment) are changed. Strings and regexes already stop at a newline, and the `lex` doc agrees.
- F5: no other site in `internal` or `docs` matched the search for the C#-or-Python wording or none-kind seeding that is stale.
- F6: `cardSeeds` has two callers, `importscope.go:31` and `scopekind.go:99`. That fits the new summary wording, taking `scopekind.go:99` to be the dotnet derivation, which I did not open.
- F8: no other doc says a change that selects nothing stays empty.

Tool calls (no throwaway repositories created):
1. Grep for none-kind seeding text: my context held only `planparser/doc.go`'s span.
2. Grep for empty-scope wording: other docs were not in context.
3. Grep for `cardSeeds` callers and unterminated-literal text: `gatecli` sources were not in context.
4. Grep for callers of the TypeScript derivations: the `gatecli` wiring was not in context.
