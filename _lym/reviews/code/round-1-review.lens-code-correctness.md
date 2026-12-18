```yaml
lens: code-correctness
outcome: reported
```

**Task:** code-correctness lens. I traced each branch the diff adds or changes, using concrete inputs.

**Per function or branch: the case I ran, and whether the result is correct**

1. `prepareEntrySettings` (`internal/boardcli/runsettings.go:51-131`)
   - Create `{"slug":"trial",…,"profile":"plain"}` with no stored entry. `runSettingsChanged` is false and the profile changed from "", so `settingsChanged` is true. `accountChanged` is false, so `profileAlone` is `{plain, blocks}`. **Correct.**
   - `run_settings` present and equal to the stored value, plus a profile change. `sameRunSettings` gives true, so `runSettingsChanged` is false and `profileAlone` is set. **Correct:** only the profile changes.
   - `run_settings` changed and no profile. `profileAlone` is nil, so the generic refusal follows. **Correct.**
   - Profile present and equal to the stored one, `run_settings` changed. `profileAlone` is nil, so it is refused. **Correct.**
   - Account present and equal to the stored one, plus a profile change. `accountChanged` is false, so `profileAlone` is set. **Correct.**
   - Account changed alongside a profile change. `profileAlone` is nil, so it is refused. **Correct.**
   - Promote payload `{slug, account}` (`cli.go:265-267`). `accountChanged` is true and `profileAlone` is nil, so it is refused as before. **Correct.**
   - Empty clear `profile:""` over stored `"plain"`. `chosen` stays nil, `profileAlone` is `{"" , nil}`, and it passes on a sandbox. **Correct as documented.**
   - Profile `""` over stored `""`. Nothing changed, so it returns early. **Correct.**
   - Lookup of an unknown profile fails before any caller check. The error keeps its way forward. **Correct.**

2. `refuseRunSettingsCaller` (`runsettings.go:189-223`)
   - Strand empty or slug-less: returns nil. Triage strand: returns nil. These paths are unchanged. **Correct.**
   - Non-orch run session with nil `profileAlone`: generic refusal. **Correct.**
   - Non-orch run session with `profileAlone` set: delegates to `refuseSandboxProfile`. **Correct.**
   - Slug-carrying orch (a beam orch): the beam path is unchanged and never consults the sandbox permit. **Correct**, and it matches the summary's claim.

3. `refuseSandboxProfile` (`runsettings.go:237-253`)
   - Permit false (own hub, an unlisted hub, a hub with no shortname, or a nil `location`): returns the generic refusal. `sandboxhub.permits` covers own hub with `name.Shortname == target` and unlisted hubs with `slices.Contains` (`sandboxhub.go:36,43`). **Correct.**
   - Permit true with profile `plain`: `autonomyBlock` gives false, so it returns nil. **Correct.**
   - Permit true with profile `auto` (`darn: {beam: {autonomy: full}}`): returns `("darn", true)` and a refusal naming the profile, recipe, key and way forward. **Correct.**
   - Permit true with `beam: {autonomy: null}`: the key is present, so it is refused. That is conservative. **Correct.**
   - Permit errors, for example when the owner's `creel.yaml` does not parse. The output reads `&lt;refusal …; way forward: the operator, the hub orch or the orch of the entry's beam makes the change&gt;; whether the session's hub owns this hub as a sandbox cannot be settled: &lt;cause&gt;`. The way-forward clause no longer trails, and it never says to fix the cause. The sibling task-creation guard orders the same case as cause, then `way forward: resolve the cause above, or …` (`internal/boardengine/taskguard.go:186-188`). **Misordered.** See finding 1.

4. `autonomyBlock` (`runsettings.go:257-265`)
   - nil profile: no keys, returns `("", false)`. **Correct.**
   - Several recipes set the key: the first in sorted order is returned, so the result is deterministic. **Correct.**
   - The type assertion on the module value always holds, because `decodeProfile` already requires each module to be a `map[string]any` (`internal/runprofile/runprofile.go:296-299`). The `beam` module is the only module that holds `autonomy`, since dobby's spec is named `beamsetting.Module` (`internal/dobbyengine/config.go:198`). **Correct.**

5. `Board.SandboxOwnerRun` (`internal/boardengine/board.go:96-104`)
   - nil closure: `(false, nil)`. **Correct.**
   - Set closure: forwards its result and error. **Correct.**
   - The closure built by `sessionOf` (`runsettings.go:328-334`) reads the same `LYM_STRAND_NAME` that `prepareEntrySettings` gets through `strandNameFromEnv()`, so the session judged and the session permitted are the same. **Correct.**

6. Batch and merge upsert paths (`cli.go:781`, `cli.go:1190`): each task's payload runs the same function, and the permit closure is re-read on every call. **Correct.**

**Findings**

1. **LOW · design** · `internal/boardcli/runsettings.go:240`
   - **Summary:** When the sandbox permit cannot be read, the refusal puts its cause after the `way forward:` clause. The way forward it names (the operator or an orch makes the change) never says to resolve the cause. The board's task-creation guard words the same failure as cause, then `way forward: resolve the cause above, or …`.
   - **Evidence:** `internal/boardcli/runsettings.go:198,240`; `internal/boardengine/taskguard.go:186-188`.

No other wrong result, swallowed error or inconsistent failure state turned up on the changed branches.

**Tool calls:** none. My context already held every definition and call site I needed.

**Throwaway repositories created:** none.
