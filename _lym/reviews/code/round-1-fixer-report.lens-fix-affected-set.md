```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the sets the round-1 fixes had to cover.

**Unchecked findings:** none of the set findings (F1, F2, F4, F7, F8) were left unchecked. I ran no separate search for F3, F5 or F6, whose premises are single sites.

**Findings**

1. **LOW**: the help text at `internal/gatecli/cli.go:91` and the `RunsWhole` doc at `internal/gateslot/tiers.go:149` weren't updated alongside the fixed sibling in `internal/gatecli/doc.go`.
   - The fix changed the doc's Scope section to except "a tier that sets `gate.tiers.<tier>.diff_only`" from the whole runs, and made such a call record `base`.
   - `cli.go:91` still says "all runs every tier whole bar --diff and --tier0-base".
   - `tiers.go:149` still says a scope `all` key's "call runs every tier over the w[hole tree]" (line truncated in my search output).
   - A `finalize` call with a `diff_only` tier contradicts both.

2. **LOW**: `internal/gateslot/template.yaml:18`, a line the change added and the fix rewrote, still names the keys by leaf ("A tier may hold diff_only: true …; refused beside carry: false").
   - This falls under F1's premise, that new doc text must name the key in full as `gate.tiers.<tier>.diff_only`. The review's `fix` didn't list this site.
   - The neighbouring template lines use leaf names inside a `gate.tiers.<tier> entry`. I couldn't verify whether the config-key-names rule exempts templates.

**Checked, with no gap**
- F8: the guard wrong-tier wording is covered in `cli.go`, `impactset` and `PATTERN-test-speed`. The remaining "tier2 or tier3" hits (`planparser`, `shellguard`, `tmuxkit`, `PATTERN-test-isolation`) are about other rules.
- F7: I found no other doc counting four tiers. The "`tier0` through `tier3`" hits in `impactset` and `planglyph` describe build tags passed to package loading.
- F4: in the search of `internal` and `cmd`, the non-test uses of `ScopeForm` I saw only record or format it.

**Tool calls**
1. Branch diff, added `diff_only` lines: I didn't have the full list of sites the branch added.
2. `git grep` for tier2/tier3 wrong-tier wording: needed repo-wide twins for F8.
3. `git grep` for four-tier statements: needed repo-wide members for F7.
4. `git grep` for guard step, scope form and `tier0-base` statements: needed sites outside the files in context (F2, F4).
5. `git grep` for scope-form consumers and whole-run claims (its last `template.yaml` pattern errored): consumers weren't in context.
6. `cat pattern/PATTERN-config-key-names.md`: the rule text wasn't in context, and no file exists at that path.

I created no throwaway repositories.
