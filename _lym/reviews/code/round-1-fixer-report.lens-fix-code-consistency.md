```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the round-1 fix change set for consistency with its surroundings and for members of each finding's set left unfixed.

**Sets left unchecked:** none.

**Findings:**

1. **LOW.** `parseMachine`'s new `probe_env` refusal is missing from its twin, the `Parse` doc.
   - The comment above `Parse` (`internal/langtable/langtable.go:~670-676`) lists the parser's refusals, including the `NAME=value` rule for farm run settings and session settings.
   - Its machine-block line still says only "must name each program's docs and a route or the fact it requires".
   - `parseMachine`'s own comment and `docs/languages.md` both got the `probe_env` rule.

2. **LOW.** The `Item.Fix` doc does not cover the new `accountRegistryFix`.
   - `internal/machinesetup/report.go` says `Fix` is "the step that brings the item: an install, a login, or for a program found only in its bin_dir, a new shell".
   - `accountItems` now also sets it to "fix the account registry file the error names, then run `lym machine setup` again", which is none of those three.

Everything else I checked agrees:
- Every `Deps.Run` and `RunProbe` caller has the new signature.
- The summary, `machinesetup/doc.go` and the verb's help text do not contradict the token or `probe_env` changes.
- The `languages.yaml` header never listed `probe`, so leaving out `probe_env` makes it no staler.
- My search for toolfloor's prober names found no other stale statement.
- `TestShipped_FarmBlocksOfEachFarmLanguage` also discards the found flag, but it fails loudly on a nil `Farm`.

**Tool calls:**
1. Grep for other statements naming toolfloor's probers: my context held only `toolfloor/doc.go`.
2. Grep for machine-block, `probe` and `bin_dir` references: my context had no repo-wide list.
3. Read the `languages.yaml` header, the `Parse` doc, `langtable/doc.go`, the verb help and the overview lines: my context had none of these spans.

I created no throwaway repositories.
