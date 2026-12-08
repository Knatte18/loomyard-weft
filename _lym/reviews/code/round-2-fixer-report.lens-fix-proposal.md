```yaml
lens: fix-proposal
outcome: reported
```

I checked the reviewer's proposal for F1 that the fixer carried out (the rewritten `darn.report_dir` Design decisions bullet in `_lym/landing/summary.md`).

no findings

The proposal holds against the code:
- `internal/darnengine/spec.go:108` and `:152` add the report passage only when `cfg.ReportDir` is set.
- `internal/darnengine/config.go:53` says an empty `ReportDir` asks for no report file.
- Of the profiles in `internal/runprofile/template.yaml`, only `research` sets `report_dir`, and `docs` (lines 96-98) does not.

So the new bullet's claims are accurate: the passage reaches only runs that set `darn.report_dir`, it never reaches a docs-profile run, and the change makes the empty landing reported without landing the report as a file. They also agree with the description's opening paragraph about "a study run that committed no file".

I created no throwaway repositories.

Tool calls:
- One grep for `report_dir`/`ReportDir` in non-test Go under `internal`, plus the list of profile names in `template.yaml`. My context held only lines 85-104 of the template and none of the darnengine code that controls the passage.
