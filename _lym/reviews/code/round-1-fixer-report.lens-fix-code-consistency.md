```yaml
lens: fix-code-consistency
outcome: reported
```

No findings.

The two searches I ran for F1's set found no site left on the old wording.
- **Sites changed:** all five (spec, both `--help` texts, `internal/loomcli/doc.go`, the `RenumberResult` doc) now say a frozen reference keeps the numbering it was written with. They also say `frozen_mentions` can miss a line an earlier call left stale.
- **Sites left alone:** `loom-plan-spec.md:312` ("read against the numbering before the call") covers unfrozen text only, where it still holds. `internal/planparser/doc.go:28-29` and the `frozen` parameter docs on `InsertCard`/`RemoveCard` make no claim about numbering.
- **F2:** `ProseMention` now says it is a plan line left holding a card reference the renumber did not rewrite. That covers both uses, `ProseMentions` and `FrozenMentions`.

Throwaway repositories created: none.

Tool calls:
1. `grep` for `frozen_mentions`, `FrozenMentions` and "before the call" across the Go, markdown and YAML files. My context showed only the sites the review named, not the whole set.
2. `grep` for "frozen" near renumber, reference and mention terms in non-test Go and markdown files. This looked for sites that describe the rule without those exact words.
