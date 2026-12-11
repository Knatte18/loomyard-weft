# Fill tenter's account_dir placeholder at every start and cut tented Claude's nonessential traffic

`tent-account-dir` · Task · feature, shuttle, claude, reed, gate, cwd · running · Code-Burler-Review

Decision record: [Sketch](decision-tent-account-dir.md)

Filed from the Sketch `area-network-policy`.

Takes: D2 and D3 whole. The placeholders are built in `forAgent` and `DeclaredPlaceholders` (internal/tenting/tenting.go), reached through `shuttleengine.AgentConfinement` from `codeRunConfinement`, `revivalLine`, `checkTenterStart` (internal/shuttleengine/tenter.go) and `claudecli/machine.go` (`lym claude run` and `login`). The launched-account record is claudeengine's unexported `account.json` (`readLaunchedAccount`, accountenv.go) and the registry is accountregistry.go. A code run carries `LYM_STRAND_NAME` and the `LYM_TENTED` mark but no run directory or strand GUID, so the code run reaches its session's run record through the strand's GUID and `FindRun` (rundir.go), which open risk 3 names. Reed's `revivalCmd` (internal/reedengine/lock.go) hands the rewrite the strand GUID; reedcli, battencli and areacli pass `RevivalWrap` by name.
Delivers: `--set account_dir=<dir>` at every session launch, relaunch, tenting-switch restart, `lym claude run`, `lym claude login`, revival and code run whose policy declares it; the refusals for an unregistered account and for no account to name; `CLAUDE_CONFIG_DIR` set or unset by name on a tented code run's env list; `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` on every tented Claude line and tented code run.
Exports: `tenting.PlaceholderAccountDir`, whose production callers are `shuttleengine.AgentConfinement` and `claudecli`'s operator launch in this part; an exported claudeengine accessor of the launched account, whose production caller is shuttleengine's revival and code-run paths in this part; the revival hook's strand GUID argument, whose production caller is reedengine's `revivalCmd` in this part.

The part changes these packages:

- internal/tenting (about 40 changed lines)
- internal/shuttleengine (about 220 changed lines)
- internal/shuttleengine/claudeengine (about 90 changed lines)
- internal/claudecli (about 60 changed lines)
- internal/reedengine (about 40 changed lines)
- internal/gatecli (about 30 changed lines)
- internal/hubgeom (about 20 changed lines)
