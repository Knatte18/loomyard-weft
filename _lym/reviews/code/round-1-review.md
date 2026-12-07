---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/websterengine/keynames.go#renameChecksKeyName
    summary: The new renameChecksKeyName renders language.rename_checks from the string literals "language" and "rename_checks", which breaks PATTERN-config-key-names (rendered from named constants) and PATTERN-code-conventions (one named constant); languageconfig already declares both as moduleName and renameChecksKey.
    fix: "In internal/languageconfig/config.go add an exported function `RenameChecksKeyName() string` returning `configengine.KeyName(moduleName, renameChecksKey)`, with a doc comment, and use it for `key` in `CheckRenameTools` (internal/languageconfig/renamecheck.go). Delete `renameChecksKeyName` from internal/websterengine/keynames.go and call `languageconfig.RenameChecksKeyName()` in `CheckRenameTooling` (internal/websterengine/renametooling.go), which already imports languageconfig. The older renameToolsKeyName predates this diff and is not part of this finding."
  - id: F2
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/languageconfig/renamecheck.go#RunRenameCheck
    summary: The rename check runs with lym's inherited environment only (nil env to verifyrun.Run), while the implementer strand that runs the tool gets the hub's env.yaml variables in its pane (hubgeom paneEnv), so a hub whose uv setup depends on env.yaml (cache dir, index URL, Python pick) gets a check that fails where the agent would succeed, or passes where it would fail.
    fix: "Give the check the environment a strand pane gets. Add an env parameter to the runner: change `RunRenameCheck(command, dir string)` into a constructor `RenameCheckRunnerWithEnv(env []string) RenameCheckRunner` (or an `env []string` argument) that passes env to `verifyrun.Run`. In internal/loomcli/wiring.go (Weaver's `Rename`) and internal/webstercli/wiring.go `wireHub` (Webster's `c.rename`, which today leaves `Run` nil), load `envconfig.LoadConfig(fabricengine.ConfigDirs(loc))` and pass `append(os.Environ(), cfg.Entries()...)`, as internal/gatecli/run.go `gateEnv` does. Unverified: whether webstercli already imports fabricengine and envconfig, and the exact ConfigDirs call each wiring site has in scope. Keep the nil-Run fallback in CheckRenameTooling running with the inherited environment."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/websterengine/renametooling.go#CheckRenameTooling
    summary: When language.rename_tools lists a rule and language.rename_checks is empty (the template default, and every existing hub including the Python hub that hit the issue), a symbol-Rename batch starts with no check and no report, so the entry's ask that lym check the configured tool is runnable and report it before the card starts holds only on hubs whose operator adds a check.
    fix: "The parent chooses one of two: (a) accept that the check is opt-in through language.rename_checks, and have the operator set on the Python hub, from the prime, language.rename_tools to the rule docs/python-hub.md now shows (rope through `uv run --no-project --with rope python <script>` from the worktree root) and language.rename_checks to `uv run --no-project --with rope python -c \"import rope\"` (a hub-wide write a task session cannot make); or (b) build a report for the unchecked case: in CheckRenameTooling, when rename.Tools is non-empty and rename.Checks is empty, return a notice (or a refusal) naming language.rename_checks, surfaced by begin-batch and recover-batch and by Weaver before the first strand."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/languageconfig/renamecheck.go#renameCheckOutputTail
    summary: On the Weaver path the refusal reaches stopReason, whose truncateCause keeps only the first 600 bytes (stuckReasonBytes) before the way forward, so the about 300 bytes of prefix plus a 1000-byte output tail lose the output's last lines, the ones that name the error.
    fix: "Lower renameCheckOutputTail so the whole refusal before its way forward fits within Weaver's 600-byte stuckReasonBytes, e.g. to 250 bytes, and update the long-output row of TestCheckRenameTools in internal/languageconfig/renamecheck_test.go to expect the shorter tail. Alternatively keep 1000 and, in internal/weaverengine/run.go runBatch, log the full refusal with logger.Warn before returning it; unverified whether the stuck reason points the reader at that log."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/languageconfig/template.go#ConfigTemplate
    summary: The ConfigTemplate doc comment still says the template holds an empty language.skills list and an empty language.rename_tools list, while template.yaml now also holds rename_checks.
    fix: "Change the second line of the ConfigTemplate doc comment to name all three empty lists: language.skills, language.rename_tools and language.rename_checks."
  - id: F6
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:52
    summary: "The change description's blast radius `webster` names less than the diff can break: a wrong or failing check also stops Weaver rows (internal/weaverengine/run.go runBatch) through loom's wiring."
    fix: "In _lym/landing/summary.md under ## Merge danger, replace the line with `**Blast radius:** loom`."
  - id: F7
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/languageconfig/renamecheck.go#CheckRenameTools
    summary: A check shell killed by an outside signal returns exit code -1 with a nil error from verifyrun.Run, and the refusal then reads "exited -1" although nothing exited.
    fix: "In CheckRenameTools, when code is -1 and err is nil, word the refusal as `was killed by a signal` instead of `exited -1`, still quoting the output tail."
---

### [BLOCKING] Key name rendered from literals in websterengine

**Location:** `internal/websterengine/keynames.go` `renameChecksKeyName`
**Issue:** The function the diff adds builds `language.rename_checks` from the literals `"language"` and `"rename_checks"`.
`PATTERN-config-key-names` requires the full key name to be rendered by `configengine`'s helper from named constants, and `PATTERN-code-conventions` requires one named constant for a name that can go stale.
`languageconfig` already declares `moduleName` and `renameChecksKey`, and `CheckRenameTools` renders the same name from them, so the name now lives in two places.

### [MEDIUM] The check runs without the env.yaml variables the implementer gets

**Location:** `internal/languageconfig/renamecheck.go` `RunRenameCheck`
**Issue:** `RunRenameCheck` passes a nil env to `verifyrun.Run`, so the check sees only lym's inherited environment.
The implementer strand that later runs the tool gets the hub's `env.vars` in its pane (`internal/hubgeom/hubgeom.go` `paneEnv`), and gate runs get them too (`internal/gatecli/run.go` `gateEnv`).
A hub that points uv at a cache, an index or a Python through `env.yaml` gets a check that disagrees with what the agent will see, so the check can refuse a runnable tool or pass an unrunnable one.

### [MEDIUM] Hubs without rename checks get no check and no report

**Location:** `internal/websterengine/renametooling.go` `CheckRenameTooling`
**Issue:** The entry asks lym to check that the configured rename tool is runnable and report it before the card starts.
The diff checks only what `language.rename_checks` lists, and its default is empty, so a hub with a rename rule and no check, the Python hub where the issue arose among them, behaves as before.
That hub also keeps its old rope rule, since lym ships no Python rule and a task session cannot write the hub-wide config.
Whether an opt-in check meets the entry, or lym must report the unchecked case, is the parent's call.

### [LOW] Weaver's stuck reason drops the end of the quoted output

**Location:** `internal/languageconfig/renamecheck.go` `renameCheckOutputTail`
**Issue:** `CheckRenameTools` quotes the last 1000 bytes of a failed check's output, but Weaver's `stopReason` clips the text before the way forward to its first 600 bytes.
After the sentinel texts, the pair, the card, the command and the directory, only the head of the quoted tail survives, and the closing error line is lost.

### [LOW] ConfigTemplate's doc comment misses the new list

**Location:** `internal/languageconfig/template.go` `ConfigTemplate`
**Issue:** The comment describes the template as two empty lists; the template now has three.

### [LOW] Blast radius names only webster

**Location:** `_lym/landing/summary.md:52`
**Issue:** The check also gates every Weaver batch with a symbol Rename pair, wired in `internal/loomcli/wiring.go`, so `webster` names less than the diff can break.
The `two-way` door holds: an older binary only warns on the unknown `rename_checks` key (`internal/configengine/config.go` `warnUnknownKeys`), and the diff deletes no data and pushes nothing.

### [NIT] A killed check reads as "exited -1"

**Location:** `internal/languageconfig/renamecheck.go` `CheckRenameTools`
**Issue:** `verifyrun.Run` returns `(-1, nil)` for a shell killed by a signal, which the refusal formats as an exit code.

## Focus verdicts

- Rope invocation: `docs/python-hub.md` and the `languageconfig` package doc name `uv run --no-project --with rope python`, and the check imports rope through the same invocation.
  `--no-project` leaves `pyproject.toml` and `uv.lock` alone.
  The webster stencils render the hub's own rule verbatim and name no tool, which is right under the no-hard-coded-language rule; the unchanged hub rule is F3.
- Check coverage: begin-batch checks before anything is recorded, recover-batch before any strand is prepared, and Weaver before its first attempt.
  Weaver has already saved the begun partition when the check refuses, but sets no stop record, and a re-run keeps the begun batch and checks again, so it stays retryable.
  The plan gate's `rename-tool-missing` check is unchanged and needs no runnable tool.
- Unchecked hubs: F3.
- Check execution: shell selection, the process-group kill on timeout and the wait delay come from `verifyrun`, as for the landing deploy command.
  No engine here registers its verify-style commands with `runproc`, so the untied run matches the existing direct callers, and the allowlist and `PATTERN-gate-slot` background record the new caller.
  The environment is F2, the reporting F4 and F7.
- Config trust: `rename_checks` is `CategoryExecutable`, which the local layer refuses, and only `CategoryMachine` opens the machine layer, so a checkout or an agent's local override cannot set it; the config test pins the local refusal.

## Rejected

- The code-correctness lens's note that Weaver checks after the begun partition is saved: the lens itself judged it retryable, and no stop record is left behind.
