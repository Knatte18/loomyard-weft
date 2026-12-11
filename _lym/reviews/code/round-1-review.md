---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: internal/langtable/languages.yaml:204
    summary: npm_config_yes=false does not stop npx running a stranger already in npx's cache, so npx tsc in a fresh worktree on this machine still runs the trial's tsc@2.0.4
    fix: "Make the typescript row's session guard stop npx from running any package the project does not hold, cached or not, and re-run the check in the Issue to show `npx tsc --version` in a directory with no node_modules no longer prints the tsc package's banner. Verified on npm 9.2.0 here: with npm_config_yes=false plus npm_config_cache pointing at a directory that holds no _npx entry, `npx tsc --version` ends with `npm ERR! canceled`, since npx keeps its installs under <cache>/_npx. Candidate ways: (a) add a cache setting to the row whose _npx is empty, weighing that a static row value moves the whole npm cache for every command a session runs, an unconfined local gate build's `npm ci` included (internal/gatecli/run.go gateEnv inherits os.Environ()), and that the row grammar holds no placeholder for a per-session path; (b) take one of the board entry's other options, an install or build before the first writer session, in place of or beside the setting. Unverified: the npm version the hub's sessions resolve on other machines, and whether a newer npm treats a cached npx package differently."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: docs/typescript-hub.md:72
    summary: the docs and research outcome claim npx refuses every package the project does not hold and names it, but npm 9.2.0 runs a cached one and refuses an uncached one with a bare npm ERR! canceled
    fix: "Once F1 settles the mechanism, rewrite every statement of what the setting does to what it does on the npm the hub runs: docs/typescript-hub.md lines 72-76 (drop 'naming the missing package' unless the npm in use names it, and the claim that npx tsc fails rather than running the unrelated package while that holds only for an uncached package), docs/languages.md lines 81-84, the comment above session.settings in internal/langtable/languages.yaml, the outcome in docs/research/typescript-hub-trial.md's preamble and the matching outcome line at docs/research/README.md:278, keeping preamble and index in agreement as PATTERN-research-preamble asks. Observed here on npm 9.2.0: `npm_config_yes=false npx cowsay hi` prints only `npm ERR! canceled` and the log path."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/hubgeom/hubgeom.go:179
    summary: a gate config that exists but fails to load now drops the hub's env.vars from every strand pane and fails every EnvEntries rename check, where neither depended on the gate config before
    fix: "In sessionEnv, on a gateslot.LoadConfig error other than ErrConfigAbsent, log it with logger.Warn (hubgeom already imports internal/logger), naming that the language row's session settings are left out and carrying the error, and return env with a nil error, so the env module's variables still reach the pane and the rename checks. Update sessionEnv's doc comment and the summary's design-decision bullet to the new behaviour. This covers an invalid value, a retired key and the *configengine.NewerBuildError that classRefusal returns while a newer build has reconciled the hub (internal/gateslot/config.go LoadConfig, classRefusal)."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/languages.md:79
    summary: the claim that session settings reach every command the session runs, its gate calls included, is false for a confined gate shell and for a farm run
    fix: "Replace the sentence with one stating the reach the code gives: the settings reach the commands a session runs and an unconfined local gate call's children, which start from the session's environment (internal/gatecli/run.go gateEnv), but not a gate shell run inside tenter, which gets only the names the gate sets itself (internal/gatecli/tenting.go confinedEnv), nor a farm run, which drops an entry the session holds unchanged (internal/gatecli/farmattempt.go farmEnv)."
  - id: F5
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/reedengine/panebin.go:73
    summary: the pane-env Warn says it could not read the hub's env variables, while PaneEnv now also fails on the language row's gate config load
    fix: "Reword the logger.Warn message in paneEnvExports to name the pane's variables in general, such as 'reed: could not read the variables strand panes export, launching strand pane without them'. If F3 lands as proposed, a gate config failure no longer reaches this path and the message may stay; then drop this finding's change."
---

### [BLOCKING] The setting leaves a cached stranger runnable, the trial's own tsc included

**Location:** `internal/langtable/languages.yaml:204`

**Issue:** The board entry's hazard is that npx "executes a package nobody chose".
With `npm_config_yes=false`, npm 9.2.0, the npm on this machine, refuses only a package it would have to download.
A package already in npx's own cache, `~/.npm/_npx`, runs without a prompt.
That cache holds `tsc@^2.0.4` (`~/.npm/_npx/1d6e82a4126006c4/package.json`), left by the trial the entry reports.
In `.scratch/npxtry`, a directory with no `node_modules`, `env npm_config_yes=false npx tsc --version </dev/null` printed "This is not the tsc command you are looking for" and exited 1.
A project `.npmrc` setting `yes=true` made no difference, so the environment spelling does win over the project file, but the cache bypasses the setting either way.
With `npm_config_cache` also pointing at an empty directory, the same command ended with `npm ERR! canceled`.
So the exact incident recurs on the machine that reported it, and on any machine where some session once fetched the package.

### [MEDIUM] Docs and research outcome state behaviour npm does not deliver

**Location:** `docs/typescript-hub.md:72`

**Issue:** The docs say npx with the setting refuses a package the project does not hold, and `docs/typescript-hub.md` says `npx tsc --noEmit` fails "naming the missing package, rather than running the unrelated `tsc` package".
On npm 9.2.0, `npm_config_yes=false npx cowsay hi` prints only `npm ERR! canceled`, naming nothing, and a cached package still runs, as F1 shows.
The same claim sits in `docs/languages.md`, the `languages.yaml` comment, the study's preamble outcome and its index entry; an agent reading them would trust a guard that is not there.

### [MEDIUM] A broken gate config now strips every pane of the hub's env variables

**Location:** `internal/hubgeom/hubgeom.go:179`

**Issue:** `sessionEnv` returns an empty config and an error for any gate config load failure but absence.
`paneEnvExports` (`internal/reedengine/panebin.go`) then exports nothing, so a hub value such as `COMMONLIB_REPO` disappears from every strand launched while `gate.yaml` holds a bad value or a newer build has reconciled the hub.
`RenameCheckRunnerWithEnv` (`internal/languageconfig/renamecheck.go:58-61`) fails the webster and loom rename checks the same way.
Neither path read the gate config before this change, and the env module itself loaded fine.
No test drives this path; under the rubric's test economy that alone is no finding.

### [LOW] The reach of session settings is overstated

**Location:** `docs/languages.md:79`

**Issue:** A local unconfined gate call starts its children from the session's environment, so they see the setting.
A gate shell inside tenter gets only the env module's names, the tier's or build's own and lym's (`internal/gatecli/tenting.go:33-34`), and a farm run drops a session entry passed on unchanged (`internal/gatecli/farmattempt.go:469`).
The sentence "They reach every command the session runs, its gate calls included." is wrong for both.

### [NIT] The pane-env warning names only the env module

**Location:** `internal/reedengine/panebin.go:73`

**Issue:** The Warn reads "could not read the hub's env variables", while `PaneEnv` can now fail on the gate config load; the wrapped error names the row, but the message does not.

## Rejected

- Scope: every change traces to the entry's third option or is forced by one; the entry offers the options as alternatives, so leaving the first-build type check to the gate call is no scope gap (code-scope lens, confirmed).
- PATTERN-research-preamble: `acted-on` is a listed status and the index outcome opens with no status word, as that status asks; whether the status is still true is folded into F2.
- PATTERN-code-conventions on the line added to `internal/envconfig/doc.go`: it states this module's place in the precedence the doc already describes, so it documents its own package.
- Row session names are not checked against the shell name grammar `envconfig` applies; the table is lym's shipped data, read by lym's own tests, so a bad name is caught by `TestShipped_SessionSettingsOfEachRow`'s pin and is no trust-boundary gap.

## Focus departures

- "The behaviour claimed for npm_config_yes=false: settle ... which other npm commands a session or a gate build runs read the same setting." I settled npx with and without a project `.npmrc` and without a TTY, but did not drive npx with a TTY or enumerate every npm command that reads `yes`; F1 makes the setting's sufficiency the open question, and the fixer's change of mechanism decides which commands matter.
