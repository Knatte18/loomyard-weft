# Fill tenter's account_dir placeholder and cut tented Claude's telemetry

A tenter policy (`_tenter/grants.yaml`) may now declare an `account_dir` placeholder.
lym fills it with `--set account_dir=<dir>` at every start inside tenter,
naming the config directory of the Claude account the started program runs on.
tenter refuses a declared placeholder with no value and no default,
so before this change a policy could not grant a session its own account directory by placeholder.

Every Claude session lym starts inside tenter, relaunches, restarts and revivals included, now also gets `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`.
So does a code run lym starts inside tenter in a hub whose engine keeps accounts, for the Claude an llm-tier test starts;
a tented code run outside a hub has no account reader and gets no such variable.
lym sets it by name inside tenter rather than leaving it to the policy,
so a policy that grants no telemetry host still lets Claude Code run.
Untented sessions and code runs are unchanged.

## Which account fills the placeholder

- A session launch, a relaunch and a tenting-switch restart pass the account the engine's launch record in the run directory names.
- `lym claude run` and `lym claude login` pass the account of the operator launch: `OperatorLaunch` now carries `AccountDir` and `TentEnv`.
- A revival through `shuttleengine.RevivalWrap` (the reed, batten and area resumes and relaunches)
  passes the account of the shuttle run its strand's GUID finds through `findRunByStrand`.
  Reed's revival rewrite is now told that GUID: `SetRevival` takes `func(strandGUID, line string)`.
- A strand with no shuttle run but an opened session passes the account that session launched on.
  `Runner.Open` now writes a `strand.json` naming the strand's GUID into the opened session's directory,
  and `findOpenSession` matches by that GUID.
- A code run (`CodeRunConfinement`, used by the gate and `hubgeom.CodeRunConfiner`) started from a session
  resolves `LYM_STRAND_NAME` to the live strand's GUID through reed's state under the anchor,
  then takes that strand's account as a revival does, never the `CLAUDE_CONFIG_DIR` it inherits.
  Resolving the name through reed's state means a record a dead strand of the same name left behind is never read.
- A strand or code run shuttle neither ran nor opened, or code started outside every session,
  passes the account a fresh launch of the worktree would take now (`NextTentAccount`).
  That question judges the stored usage readings and sends no usage request:
  `launchConfigDir` and `unboundAccount` gain a `takeReadings` flag, which the launch and resume paths keep on;
  only `NextTentAccount` turns it off.

A start refuses, naming `lym claude account register <n>`, when the account is neither the default account
nor registered in the machine-wide account registry.
A start whose policy declares `account_dir` and that names no account refuses with a line naming the placeholder,
never an empty or guessed value.
A lookup that meets an unreadable run record, open record or reed state refuses too.
A policy that does not declare `account_dir` resolves no account at all.

## Design decisions

- The placeholder is resolved lazily: `tenting.ForAgent` and `AgentConfinement` take an `accountDir func() (string, error)`
  called only when the policy declares the placeholder, so an undeclared policy never triggers an account lookup or its refusals.
- Account reading is an optional engine capability, `shuttleengine.TentAccountReader` (`TentEnv`, `LaunchedTentAccount`, `NextTentAccount`),
  implemented by claudeengine in `claudeengine/tentaccount.go`.
  `hubgeom.TentAccounts` reaches it through the registered account keeper.
- `tenting.Confinement` gains `Env`, variables set by name inside tenter whatever the policy passes on; an empty value unsets.
  `LineWithEnv` and `Argv` emit every `env -u` ahead of every assignment.
  Every tented start that resolves an account (session launch, relaunch, tenting-switch restart, revival and code run)
  gets that account's `CLAUDE_CONFIG_DIR` inside tenter:
  set to the account directory for a numbered account and for every account inside a closed area,
  and removed with `env -u` for the default account outside one, since setting it to `~/.claude` would move Claude Code's `.claude.json`.
  So a tented session on the default account outside an area now has a line whose `env` opens with `-u CLAUDE_CONFIG_DIR`.
- The literal `lym claude account register <n>` in claudeengine's refusals is now the constant `accountRegisterAnyCommand`.

## Tests

- `TestTentAccount` (`internal/shuttleengine/tenter_test.go`) builds the tented line for sessions, code runs and revivals against a scripted account reader.
  Its rows cover a session on a numbered and on the default account, an untented session keeping its line,
  a policy that declares no `account_dir` getting no `--set` and resolving no account, and the refusals:
  an engine that keeps no accounts, an account the engine refuses, an unreadable run record, unreadable reed state, and a run naming no account.
  Code-run rows include a live strand's run being chosen over a newer stale running record under the same strand name
  (`ACodeRunFromASessionRunsOnTheAccountOfItsLiveStrandsRunNotANewerStaleOne`) and an opened session's account.
  Revival rows cover the run the strand's GUID finds, a strand no run started, and opened sessions with and without a recorded account.
  Each tented row also asserts that the engine's variables and the account's variable appear on the line.
- `TestTentAccountReader` (`internal/shuttleengine/claudeengine/tentaccount_test.go`) covers claudeengine's reader:
  numbered, default, legacy-default, closed-area and unregistered accounts, a record naming no account, and a fresh launch's pick.
  It also asserts that `TentEnv` is `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`.
- Rows in `internal/tenting/tenting_test.go` cover the placeholder being filled, never resolved when undeclared, and refused when no account or a failing account is named.

## To check by hand

- Not yet observed on a live hub: whether a code run started by a verb that itself runs inside tenter
  can read reed's state and the session's run record it needs, under the policy's grants.
  Run a gate from inside a tented session on a numbered account with a policy declaring `account_dir`
  and confirm the code run gets that account's directory.
- A policy that declares `account_dir` must grant that path itself; no policy in this change declares it yet.

## Merge danger

**Door:** two-way
**Blast radius:** tenting

Every tented start changes: shuttle session launches, relaunches and restarts, reed, batten and area revivals
(through the new `SetRevival` signature), gate code runs, and `lym claude run` and `login`,
since each line built by `tenting.Confinement.LineWithEnv` and `Argv` can now carry `Env`.
A wrong account lookup refuses those starts or hands them the wrong account directory; untented starts are untouched.
