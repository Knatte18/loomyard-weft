# Fill tenter's account_dir and quiet tented Claude's nonessential traffic

tenter refuses a start whose policy declares a placeholder with no value.
With this change, every start lym makes inside tenter names the account it runs on.
When `_tenter/grants.yaml` declares `account_dir`, lym passes `--set account_dir=<config dir>`.
Every Claude program lym starts inside tenter also runs with `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`.

## What each start runs on

- **Session launch, relaunch and tenting-switch restart**: the account the engine's launch record (`account.json` in the run or opened-session directory) names.
- **`lym claude run` and `lym claude login`**: the account the command starts. `OperatorLaunch` now carries `AccountDir` and `TentEnv`.
- **Revival** (reed, batten and area resumes and relaunches): reed's rewrite now receives the strand's guid.
  `RevivalWrap` looks up the shuttle run for that guid (`findRunByStrand`) and uses the account in its launch record.
  If no shuttle run started the strand, the revival uses the account a fresh launch of the worktree would take now.
  The revival refuses if the lookup meets an unreadable run record, or if the run's record names no account.
- **Code run** (`CodeRunConfinement`): a code run started from a session uses the account of that session's running run.
  It finds the run by the strand name in `LYM_STRAND_NAME`, whatever `CLAUDE_CONFIG_DIR` the code run inherited.
  A code run started outside every session, or from a session no shuttle run started, uses the account a fresh launch would take now.

An account counts only if it is the default account or a number in the machine's account registry.
Any other account refuses with `lym claude account register <n>` as the way forward.
A start with no account to name refuses with a line that names `account_dir` and the way forward.
lym resolves the account only when the policy declares `account_dir`.
A policy that does not declare it gets no `--set` and no account lookup.

Inside tenter, lym also sets these variables for the program:
- `CLAUDE_CONFIG_DIR` is set to the account directory for a numbered account and for every account inside a closed area.
- For the default account outside an area, `CLAUDE_CONFIG_DIR` is removed (`env -u`), because setting it to `~/.claude` would move `.claude.json`.
- `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` is set.

Untented lines are unchanged.

## How it is built

- `tenting`
  - Adds `PlaceholderAccountDir`.
  - `ForAgent` takes an account resolver. It calls the resolver only when the placeholder is declared.
  - `Confinement.Env` holds variables set inside tenter. `LineWithEnv` and `Argv` render them, with each removal ahead of the assignments.
  - `Unwrap` reads past the quoted `'-u' 'NAME'` words.
- `shuttleengine`
  - Declares `TentAccount` and the optional engine capability `TentAccountReader` (`TentEnv`, `LaunchedTentAccount`, `NextTentAccount`).
  - `tentaccount.go` holds the resolvers for each kind of start.
  - `rundir.go` gains `findRunningRunByStrandName`.
- `claudeengine` implements `TentAccountReader` over its launch record, its account registry and the launch account decision.
- `hubgeom.TentAccounts` reaches the reader through `shuttleengines.AccountKeeper`. Its callers are `CodeRunConfiner`, gatecli's code-run confinement (in a hub only), and the three `RevivalWrap` callers.

## Design decisions

- **The account reader is an engine capability.**
  The plan had shuttleengine call a claudeengine accessor directly. That would create an import cycle, because claudeengine imports shuttleengine.
  - A Runner start reaches the reader through the launch's engine.
  - Revivals and code runs reach it through a reader that `hubgeom` hands in.
  - So `RevivalWrap` and `CodeRunConfinement` each gain a parameter.
  - `reedcli`, `battencli` and `areacli` each change one line to pass `hubgeom.TentAccounts`.
- **A code run finds its session by strand name, not by guid.**
  The code run carries only `LYM_STRAND_NAME`. It matches that name against `RunState.StrandName` among running records, newest first.
  This avoids reading reed's state from inside a tent.
- **Variables inside tenter are set by value, not by name.**
  They are set the way `TMPDIR` already is.
  The values are a directory path and `1`, not secrets. Setting them by name would need the outer shell to export each one first.
- **A revival or code run whose run has no record falls back to the fresh-launch account.**
  An opened session (`lym shuttle open`) writes no `run.json`.
- **Revivals and code runs use the hub's account-keeping engine.**
  Whatever engine the pane ran, a revival or code run gets that engine's account and variables.
- **Where each part is tested.**
  The shuttleengine table test drives each kind of start against a scripted `TentAccountReader` on the fake engine, as the package's other capability fakes do.
  The real account resolution, the registry refusal and the nonessential-traffic variable are pinned in claudeengine's `TestTentAccountReader`.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
