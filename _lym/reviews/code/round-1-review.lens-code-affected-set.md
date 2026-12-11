```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: each changed signature, output, key and behaviour, what reads or describes it, and whether the diff keeps that correct.

**Affected set per change**

1. **`langtable.Row.Session` and `session.settings` (a new key in the language file)**
   - `docs/languages.md` row overview (line 10) and the new session-group section: covered.
   - `internal/langtable/doc.go`: covered.
   - Shipped-row and malformed-table tests in `langtable_test.go`: covered.
   - The kinds/registries rule in `PATTERN-language-table`: does not apply, because the setting is data and adds no kind or registry.
   - Literal scan: does not apply, because no file-name fact is involved.
   - No other `Row` consumer needs a change.
2. **`hubgeom.paneEnv` / `sessionEnv`: pane env is now the row's settings under `env.vars`**
   - `reedengine/geometry.go` `PaneEnv` comment: covered.
   - `hubgeom.go` Geometry comment: covered.
   - `reedengine/doc.go:59` and `panebin.go:8`: neutral wording, still true.
   - `envconfig/doc.go`: covered by the added line 13.
   - The `PATTERN-language-table` rule that a consumer reads the row through its gate config load: complied with (`gateslot.LoadConfig` → `Language()`).
   - `reedengine/panebin.go:72` Warn text ("could not read the hub's env variables"): left stale, see finding 3.
   - `geometry_integration_test.go`: covered.
3. **`hubgeom.EnvEntries` output now includes the row's settings**
   - Callers: `loomcli/wiring.go:904` and `webstercli/wiring.go:252` (rename checks through `RenameCheckRunnerWithEnv`). Their behaviour is consistent: they get what a pane gets.
   - Their failure path widens: a gate config that fails to load now fails the rename check at `renamecheck.go:58-60`. No doc states otherwise. This is a correctness matter, which belongs to another lens.
   - No test asserts `EnvEntries`.
4. **Docs' reach claim about gate calls**
   - Gate local unconfined runs: `run.go:235` `gateEnv(os.Environ(), …)` inherits the session env. Covered.
   - Gate confined runs: `tenting.go:33-34` with `confinedEnv` → `gateSetEnvNames(hubEnv, ownEnv)` re-sets only `envconfig` names, the tier's or build's own and lym's names. `hubEnv` is `envconfig.LoadConfig` only (`run.go:91`). The session setting is dropped, so the claim is wrong here.
   - Farm runs: `farmattempt.go:469` (`farmEnv`) drops session entries passed on unchanged, so the farm never gets the setting. The claim is wrong here too.
5. **npm behaviour claims**
   - `docs/typescript-hub.md:72-76`, `docs/languages.md:80-84`, `languages.yaml` comment, `docs/research/README.md` outcome, `typescript-hub-trial.md` preamble. Checked against the npm installed here, see finding 1.
6. **Research preamble and index (`PATTERN-research-preamble`)**: `acted-on` is one of the allowed statuses. The index outcome opens with no status word, as an `acted-on` entry requires. Covered.
7. **Commit trailers**: one `Root-Cause:` trailer and no `Pattern-Departure:` or `Loosened-Check:`. Trailer judgement belongs to another lens; nothing to apply here.
8. **Declared PATTERN changes**: the directive declares none, so there is nothing to land.

**Findings**

1. **MEDIUM, consistency.** Location: `docs/typescript-hub.md:72-76`, together with `docs/languages.md:81-84`, the `internal/langtable/languages.yaml` session comment, the `docs/research/README.md` outcome and the `docs/research/typescript-hub-trial.md` preamble outcome.
   - What the text claims: with `npm_config_yes=false`, npx "refuses a package the project does not hold" and `npx tsc --noEmit` "fails, naming the missing package, rather than running the unrelated `tsc` package".
   - What npm 9.2.0 on this machine does (`npm --version`), as seen in the handler's runs:
     - An uncached package (`npx cowsay`) fails with only `npm ERR! canceled`; the package is not named.
     - `npx tsc --version` in an empty project still ran the `tsc` package already cached in `~/.npm/_npx/1d6e82a4126006c4`, printing "This is not the tsc command you are looking for".
   - So the docs state behaviour the setting does not deliver.
2. **LOW, consistency.** Location: `docs/languages.md:79`, the sentence "They reach every command the session runs, its gate calls included."
   - A confined gate shell gets only the names the gate sets: the env module's, the tier's or build's own, and lym's (`internal/gatecli/tenting.go:33-34`, `internal/tenting/tenting.go:281-285`, `internal/gatecli/run.go:91`).
   - A farm run drops session entries that arrive unchanged (`internal/gatecli/farmattempt.go:469`).
   - So the row's setting reaches neither a confined gate shell nor a farm run.
3. **NIT, consistency.** Location: `internal/reedengine/panebin.go:72`.
   - The Warn text says "could not read the hub's env variables". `PaneEnv` now also fails when the gate config fails to load (`internal/hubgeom/hubgeom.go`, `sessionEnv`).
   - The wrapped error names the language row, but the log message still describes only the env module.

**Tool calls**
- Grep of docs, the env template, stencils and `pattern/` for pane-env, row-group and code-conventions text: the context held no search outside the changed lines or of `PATTERN-language-table`.
- Read of the env template and the head of `envconfig/doc.go`: both were absent from the context.
- Grep of `PATTERN-code-conventions.md` for the `doc.go` rule, to judge the line added to `envconfig/doc.go`: not in the context.
- Grep for tests that read `EnvEntries` or `PaneEnv`, and `git log` trailers over the range: needed to settle which tests and trailers belong to the affected set.

I created no throwaway repositories.
