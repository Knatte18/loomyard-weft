```yaml
lens: code-affected-set
outcome: reported
```

## code-affected-set: what each change reaches, and whether the diff keeps it correct

1. **`TranscriptRead.FreshSubagent`** (`internal/shuttleengine/transcriptread.go:98`)
   - Its one setter is Claude's `ReadSession` (`claudeengine/transcriptread.go:326`). Covered.
   - `shuttleengines.transcriptsAdapter.ReadSession` (`shuttleengines.go:336`) passes it through unchanged. Covered.
   - Claude is the only `TranscriptReader`, so no other engine has to set it. Covered.
   - Package doc `claudeengine/doc.go:641-642` states it. Covered.
   - Its one reader is `fillFromTranscripts`. Covered.
   - `SessionRead.Forks` doc (`shuttleengine/transcriptread.go:131`) still says "fork transcripts". The field is documented on `TranscriptRead`, so this is acceptable. Covered.
2. **`isFreshSubagent` extraction** (`audit.go:381`)
   - The fork audit's `ForkReport.FreshSubagent` (`audit.go:403`) gives the same predicate as before. Covered.
   - `burlerengine/cluster.go:992` reads the audit field, which is unchanged. Covered.
   - `shuttleengine/forkaudit.go:39,54` docs stay true. Covered.
3. **`shedrun.ForkUsage`, the `forks` key on `SessionUsageRecord`, and `SubagentRole`** (`internal/shedrun/usage.go`)
   - The writer is `fillFromTranscripts`. It is the only writer, which agrees with `PATTERN-run-records` "Run usage record" (`pattern/PATTERN-run-records.md:25-30`). Covered.
   - `ParseRunUsage` decodes the key through `json.Unmarshal` and accepts unknown keys (`PATTERN-tolerant-records`). Covered.
   - `WriteSessionUsage` drops `forks` on a rewrite by this binary, since the field is now declared. Covered.
   - Readers: `reportengine.costSplit.addRun` (via `sessionParts`) is covered. `priceRun` and `sessionSpans` use only the top-level totals, which are unchanged. Covered.
   - Rendered role names reach `costmarkdown.shareRows`/`nameOrNoData` (`costmarkdown.go:51,67`). **Not covered when the session role is empty** (finding 1).
   - Doc `docs/overview.md:176` describes `_lym/usage/` only as one file per session, which is still true. Covered.
4. **The split's change of behaviour: forks count under their own roles** (`costsplit.go`, `cost.go:119-121`)
   - `reportengine/doc.go:192-194`: covered.
   - `reportcli/cost.go` help text: covered in content. Its wrapping is inconsistent (finding 2).
   - `docs/overview.md:1079`: covered.
   - Test `TestComputeCostSplitsSpendByRoleAndModel`: covered.
   - `costmarkdown.go` headings and columns are unchanged and need no edit. Covered.
5. **`tallyTranscripts` renamed to `tallyTranscript`, plus new `sumTallies` and `mergeTallies`.** No reference outside `sessionusage.go`; the grep found no stale name. Covered.
6. **Research docs that say "forks included"** (`docs/research/*`). These are measurement reports and are exempt. No finding.
7. **Repository rules.** The directive declares no PATTERN changes, so there is nothing to check under "Declared PATTERN changes landed". The range's commits carry no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and none is required: the change is a feature, not a bug fix, and no test check is loosened. No stencil changed.

## Findings

1. **LOW, design.** Location: `internal/shedrun/usage.go:63` (`SubagentRole`), as the cost report renders it in `internal/reportengine/costmarkdown.go:67`.
   - `SessionEnd.Role` is documented as "empty when the spec named none" (`internal/shuttleengine/sessionend.go:13`).
   - For such a session, `SubagentRole("", …)` returns the bare `-fork` or `-subagent`. The report prints that literally as a role. The session's own empty role prints as the report's no-data label, so the fork row reads as a role named `-fork` with no owner.
   - Evidence: `sessionend.go:13`, `usage.go:63-68`, `costmarkdown.go:66-70`.
2. **NIT, consistency.** Location: `internal/reportcli/cost.go:35-40`, the help text.
   - The rewritten paragraph re-wraps unevenly. The line ending "…the split can total more than the cells over the same window. A part of unknown cost adds" runs well past the roughly 80-column width of the surrounding help lines.
   - This is CLI help output, not a comment, so the rubric's comment-wrapping exemption does not apply.
   - Evidence: diff piece `002-internal-reportcli.diff` lines 25-31.

## Tool calls
- Grepped docs, internal, pattern and specs for stale wording such as "fork counts under" and "forks included", and for `tallyTranscripts`. My context lacked the doc readers outside the diff.
- Read the "Run usage record" section of `pattern/PATTERN-run-records.md`, the files that describe usage records, and the uses of `FreshSubagent`. The manifest named that section's rule but not its text.
- Listed the `ReadSession` implementations, the `SessionRead` doc, the docs naming `report cost`, and the `shedrun` doc. This checked for other engines and for doc readers.
- Read `shuttleengines.transcriptsAdapter` and the usage-record lines of `docs/overview.md`. This confirmed the adapter forwards `FreshSubagent` and that the overview has no stale description.

No throwaway repository was created.
