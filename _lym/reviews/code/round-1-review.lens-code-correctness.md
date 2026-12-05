```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I ran each function and branch the diff adds or changes on concrete inputs and list the result for each.

## Per function or branch: the case I ran, correct or not

- `Spec.validate` (`internal/shuttleengine/spec.go:277`), ContextCap −1: refused with "spec.ContextCap must not be negative". 0 passes and 100000 passes. **Correct.**
- `normalizeAttachSpec` (`internal/shuttleengine/attach.go:359`), ContextCap −1 on the attach path: it is not refused, because attach runs only selected checks and never the full `validate`. A later relaunch or resume of that run hands −1 to `Prepare`. **Gap, see F2.**
- Claude `Prepare` floor check (`claudeengine.go:223`):
  - 0: skipped. **Correct.**
  - 99999: refused before any artifact is written. Every step before it only reads: `CheckPromptEngine`, `loadAccountConfig`, `LoadRefuseRaw`, `validateEffort`, `validatePermissionMode`. **Correct.**
  - 100000: passes. **Correct.** The Claude binary 2.1.337 confirms the floor: its schema says "at least 100000", and `a_s` maps anything below it to the minimum, so the refusal matches what Claude Code does.
  - −5: passes the check, since `-5 &gt; 0` is false. **See F2.**
- `buildSettings` / `settingsDoc.AutoCompactWindow` (`settings.go:266`, `:575`):
  - 0: the key is omitted by `omitempty`, so the settings document is byte-identical to before. **Correct.**
  - 100000: writes `"autoCompactWindow":100000`. **Correct.**
  - −5: writes `"autoCompactWindow":-5`, although the doc at `settings.go:539` says only "above zero is written". **See F2.**
- Codex `codexCommand` (`command.go:126`):
  - 0: no flag, so the line is unchanged. **Correct.**
  - 90000: `-c 'model_auto_compact_token_limit=90000'`, quoted through `sh.Quote`. **Correct.**
  - −5: omitted.
- Codex `Prepare` (`codexengine.go:293`): passes `spec.ContextCap` through. It realizes the cap but has no floor and no refusal. **See F1** for what the realized value bounds.
- `PiecerSpec` (`piecer.go:219`): sets ContextCap to 100000, which passes Claude's floor exactly. **Correct** on Claude, where compaction starts before the window fills. **See F1** for Codex.
- Relaunch paths (`relaunch.go:47`, `accountrelaunch.go:255`): both re-prepare from the in-memory `run.spec`, so the cap carries over to a resume or an account relaunch. **Correct.**

## Findings

**F1: MEDIUM, design.** Location: `internal/shuttleengine/codexengine/command.go:126`, together with `internal/dobbyengine/piecer.go:48`.
- On Codex the piecer's 100k cap does not keep its context below 100k.
- `model_auto_compact_token_limit` is the token count at which Codex compacts, so the context reaches the limit before compaction starts.
- `codexengine.go:151` documents it as "the context size at which Codex compacts", and `docs/overview.md` in the diff says "Codex compacts at that token limit".
- That contradicts `Spec.ContextCap`'s contract (`spec.go:77-79`: "the provider compacts the session before its context grows past it"). It also contradicts the piecer's own claim at `piecer.go:47` and `:210` that it "stays under 100k tokens, whatever model beam.piecer names".
- The board entry asks for a cap "below 100k". When `beam.piecer` names a Codex model, the piecer gets a cap at 100k, not below it.
- Fix direction: Codex takes the cap minus a margin, or the piecer's constant is set below 100k for engines without Claude's floor. Alternatively the contract and docs say "at", not "before".

**F2: LOW, design.** Location: `internal/shuttleengine/claudeengine/settings.go:575` and `claudeengine.go:223`.
- A negative ContextCap that skips `Spec.validate` is written into `settings.json` as a negative `autoCompactWindow`. The attach path is the route that skips it (`attach.go:359`, `normalizeAttachSpec`).
- The floor guard `spec.ContextCap &gt; 0 &amp;&amp; …` lets a negative value through, and `omitempty` drops only zero.
- That contradicts `buildSettings`'s doc at `settings.go:539` ("A contextCap above zero is written … zero leaves the key out").
- No production caller sets a negative cap today; the piecer passes a constant. So this is a doc/code mismatch with no live trigger.
- Fix direction: write the key only when `contextCap &gt; 0`, or make the guard refuse `&lt;= 0` except 0.

**Note, unconfirmed, not raised as a finding.** The Claude binary's schema (2.1.337) carries a per-model `modelSettings.&lt;model&gt;.autoCompactWindow` that `/autocompact` saves and that "replaces the top-level autoCompactWindow for the model" within one settings file. I could not confirm how a user-level per-model value merges across files with the top-level key lym writes, so whether a user's `/autocompact` choice silently overrides the piecer's cap is open.

## Tool calls
1. `grep` of `.validate(` and `.Prepare(` in `internal/shuttleengine`: to confirm validation runs before `Prepare` on the start path and to find the other paths that call `Prepare`. The manifest held neither call site.
2. `dd` of the Claude binary near the minimum-window strings: to confirm the floor value and how Claude Code treats a value below it. The manifest showed only the key names.
3. `sed` of `relaunch.go` and `accountrelaunch.go`, plus a `grep` in the session files: to check whether a resume or relaunch re-prepares from a spec that carries the cap. Those paths were not in the manifest.
4. `grep` of `crashresume.go`, `attach.go` and `session.go`: to look for a path that rebuilds a spec and so might drop the cap. It found none.
5. `grep` of the piecer files for attach/resume, plus `sed` of `attach.go:355-372`: to see what the attach path validates. `normalizeAttachSpec` was not in the manifest.
6. `dd` of the Claude binary near the `autoCompactWindow` schema: to see how the setting is described and ordered. It surfaced the per-model override in the note above.

I created no throwaway repository.
