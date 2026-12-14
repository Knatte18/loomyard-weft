```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the round's fix change set.

**Sets left unchecked:** none. F9 is a single site, not a set.

**Findings**

1. **LOW.** `docs/rust-hub.md:24`, "run in the tier's `dir`" (scoper section): F1's set is not fully covered.
   - This is a third config key in short form in the same new prose.
   - `PATTERN-config-key-names` requires `gate.tiers.<tier>.dir`.
   - The review named only `all_targets` and `finalize`, and the fix changed only those two.

2. **LOW.** "A target's source file belongs to its member wherever it lies", in `docs/rust-hub.md`, `internal/rustimpact/doc.go` and `_lym/landing/summary.md`.
   - The sentence follows "of several the deepest one owns a file" ("belongs to the one whose directory lies deepest" in `doc.go`).
   - None of the three says that such a file also selects the member whose directory holds it, so a reader would take it as an exception that moves ownership.
   - `owners` in `derive.go` returns both, and the `AFileClaimedUnderAnotherMember_SelectsBoth` row pins that.

**Outside the lens:** `docs/research/harness-gap-survey.md:10` still mentions "the whole scope" for the rust row. It is a dated research record, so I don't count it.

**Tool calls**
- grep for the old `--package=<name>` / selects-by-name wording (F5): my context did not show other files.
- grep for "rust … whole/none" claims (F4): my context showed only the template and the changed files.
- grep for path-dependency, tool-path and `[patch]` wording (F2, F6, F7): other docs were not in context.
- grep for short-form keys in `docs/rust-hub.md` and rust/crate mentions in `docs/languages.md` and `docs/overview.md` (F1, F7): my context showed the guide only as first read plus edits, and neither of the other two docs.

No throwaway repository was created.
