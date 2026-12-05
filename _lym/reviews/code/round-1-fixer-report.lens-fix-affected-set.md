```yaml
lens: fix-affected-set
outcome: reported
```

Lens fix-affected-set: I reran each set-premise finding's search (F2, F3, F4, F7) and found one possible leftover.

**F3, LOW:** `contracts/stencils/loom/loom-rubric-plan-review.md:106` says an `Edit` card whose targets are only source file paths "(`.go` or `.cs`)" is a finding. This is the same two-extension pin as the one F3 removed from `contracts/specs/loom-discussion-spec.md:92`, so it goes stale when a row gains a glyph alphabet. It is a rubric about card targets, not the citation check, so it may be out of F3's scope. The copies under `docs/research/` are recorded bench prompts, so I leave them out as snapshots.

**F2, no findings:** no other doc says `fmt` is Go-only.
- `internal/loomcli/doc.go:183` and `internal/loomcli/fmtverb.go:130` say lym ships a formatter for Go, which is accurate.
- `docs/languages.md:109` already describes the formatter by row.

**F4, no findings:** `pattern/PATTERN-sole-parsers.md:66` describes exempt sets generically and does not list `internal/langtable`.

**F7, no findings:** the only other refusal site for a missing row is the test at `internal/loomcli/fmtverb_test.go:186`, which uses `.txt` and is unaffected. The fix adds no test for the extensionless branch, which the rubric does not count as a finding.

**F5 and F6:** not applicable to a set search, so I left them unchecked.

Tool calls (1):
- One combined `grep` across the repo for the four finding searches. My context held none of these sibling files.
