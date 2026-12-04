```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the fixes cover every site under each finding that names a set (F7, F8, F9).

**Findings**

- **LOW — F7 left a site stale.** `internal/gateslot/template.yaml:54` still reads "The build a gate.tiers.<tier> entry with shared_build runs once per call". This is the `build` key's own template comment, the twin of the `shared_build` text the fixer changed at line 17. A tier run sent to the farm runs the build again, so this line still says what F7 called false. The fixer changed only line 17 and left this one.
- **LOW — F7 left a second site stale.** `docs/dotnet-hub.md:68` still reads "which lym runs once per call before it". It gives no mention of the farm build run on each farm run of the tier. The change description cites this guide as stating a build per farm run (`docs/dotnet-hub.md:109` per F3), so a reader of line 68 gets only the local figure. `docs/overview.md:1093` already got the "again on the farm" line, so this guide is the one site of the set without it.

**Checked and covered**

- F7: `internal/gatecli/doc.go:252` says "run once per call". The farm paragraph that follows it covers the farm run, so it stays consistent.
- F7: `internal/gatecli/build.go:1` says "once per call". It describes the local build step, which is true.
- F7: `docs/overview.md:1093` already says "and again on the farm", so it is covered.
- F8 and F9: I found no other sibling list of runs that stay on the hub's machine, and no other passage on `wait`/`wall`. I searched the `once per call` pattern across `*.go`, `*.md` and `*.yaml`; nothing else matched that bears on these two.

**Unchecked**

- F1, F10 and F11 premises are single sites, not sets.
- F4 and F5 are single-site design findings. I did not rerun a caller search for `farmRunRequest` or `callEnvEntries`.

**Throwaway repositories:** none created.

**Tool calls**
1. `grep -rniE` for `once per call` and similar phrases across the repo: my context held only the edited files, not the other sites that say it.
2. `sed -n` on `docs/dotnet-hub.md` lines 66-72, `docs/overview.md` lines 1091-1096 and `internal/gateslot/template.yaml` lines 52-55: to read the context of the three grep hits my context lacked.
