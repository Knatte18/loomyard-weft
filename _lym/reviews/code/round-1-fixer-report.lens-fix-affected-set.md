```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check — rerun the set-premised findings' searches and confirm the fix covers every member.

Unchecked findings: none of the set-premised ones (F1, F2, F5, F6, F7, F9). F3, F4 and F8 are single sites with no set to rerun.

no findings

- F1/F2: every `accountLaunch` consumer either takes only the launched account or applies the env through `wrap`, `statement` plus `withStateHome`, or `env.dir`. Both `wrap` callers and `OpenLaunch` are covered.
- F5: the `claude-state` copies are the Go constant and the template, now tied by the test, plus test literals and prose that agree.
- F6/F7/F9: the non-test sites naming `XDG_STATE_HOME` or `~/.local/state` that state the lookup order or what lym reads are updated or already correct. The rest are the way-forward texts the review rejected, or research records.

Outside my scope: the operator launch in `accountregistry.go:322` sets only `CLAUDE_CONFIG_DIR`, so `lym claude login` inside an area gets no state home. The fix did not change this.

Tool calls:
1. grep for `XDG_STATE_HOME` across non-test files: my context held only a package-limited search.
2. grep for `.local/state`, `claude-state` and the launch-env callers across the repo: the callers of `accountLaunch` had not been listed.
3. Read `accountregistry.go` around line 314 and grepped for `env.` uses: that caller's use of the env was not in context.

No throwaway repositories created.
