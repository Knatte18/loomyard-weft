```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the fix covers every member of each set-type finding.

**Left unchecked:** F5, a single coverage gap rather than a set. F3, F6 and F9 had no fresh search; I checked them only against the context. For F3, F6 and F7 I saw no missed member. `recordNotWritten` is the only source of the sentinel.

**Checked:**
- **F1:** every path in `subtract` that drops or narrows an invocation now appends runs.
- **F2:** my search found no other new comment naming the `reuse` key bare. It found one sibling, below.
- **F10:** the template and the `gateslot` package doc both describe `reuse`. The other "tiers and scope" mentions predate the field and are not lists of everything a gate key may hold.

**Findings:**
- **LOW** · `internal/gatecli/green.go`, the doc comment on `reuses` ("A call whose gate key opts out, a tier with carry: false, a manual tier and the billed tier never are")
  - The comment names the tier config key by its bare field name, `carry: false`. This is the form F2 flags under `PATTERN-config-key-names`, on a line this change adds relative to `main`. The F2 fix rewrote the two `reuse` comments but not this one.
  - Evidence: `git diff main HEAD` shows the line as `+`. The full form is `gate.tiers.<tier>.carry`.

**Tool calls:**
1. `git diff main -- . ':!_lym'`: failed on the pathspec and read nothing. I wanted the added lines, which my context did not show as a diff.
2. grep for text listing what a gate key holds: my context held only the two files F10 named.
3. grep for consumers of `reused_from`, carried records and `tier_runs`: my context had no repo-wide view after the change.
4. read of `decodeGates`, the `reuse`/`lints`/`fixer` lines of the template, and the sentinel sites: `config.go` and the template were not in my context.
5. `git diff main HEAD` filtered for added comments naming config keys: to rerun F2's search.
6. the same diff with a pattern for `reuse:` and `carry:`: the first pattern missed the colon forms.
