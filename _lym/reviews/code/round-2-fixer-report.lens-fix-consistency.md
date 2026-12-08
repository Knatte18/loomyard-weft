```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the edited darn.report_dir bullet in `_lym/landing/summary.md` agrees with the text and code around it.

no findings

- The bullet says the report passage reaches only a run that sets `darn.report_dir`. That is true: `reportPassage` returns "" when reportDir is empty (`internal/darnengine/spec.go:213-215`), and `doc.go:31` says the same.
- It says the docs profile sets no `report_dir`. That is true: the `docs` row at `internal/runprofile/template.yaml:96-98` has none.
- "Bench or study run" matches the template's own comment that the research profile is "for studies, benches and spikes" (`template.yaml:14`).
- The other sections of the description still agree with the new bullet. The opening paragraph talks about "a study run that committed no file", and "What changes" says the line is always sent and names the description. No twin of the old bullet is left elsewhere in the description.

Tool calls:
1. Grepped for `report_dir`/`ReportDir` across `internal`, plus "bench" in the template, to check the gating claim and the term "bench". My context did not have the darnengine code.
2. Grepped `darnengine/spec.go` and `doc.go` for the passage's gating. That was needed to confirm "only on a run that sets `darn.report_dir`".

I created no throwaway repositories.
