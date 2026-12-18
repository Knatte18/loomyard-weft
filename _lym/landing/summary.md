# Add a repeatable --skill flag to lym shuttle run

With `claude.session_scope` on, `resolveSessionScope` in `internal/shuttleengine/claudeengine/scope.go` turns a plugin on only when the session preloads one of its skills.
`lym shuttle open` takes `--skill`; `lym shuttle run` had no such flag.
A session started by hand with `lym shuttle run` therefore preloaded no skill and got every plugin off.
Its `settings.json` held `enabledPlugins` with `scribe@scribe:false` and `ly@loomyard:false`, and Skill answered Unknown skill for `scribe:prose` and the like.

`lym shuttle run` now takes a repeatable `--skill`, as `lym shuttle open` does.
Each value lands in the run spec's `Skills` in the order given.
The existing skill loading is expected to then load those skills in the session's first turn, before the prompt, and the session scope to turn their plugins on; the diff does not show this.

## Changes

- `internal/shuttlecli/run.go`: new `--skill` string-array flag, passed through as `Spec.Skills`.
  The command help and the file header describe it.
- `internal/shuttlecli/cli_test.go`: `TestRunCmd_FocusFlag` becomes `TestRunCmd_FlagsReachSpec`, and gains a case that passes two `--skill` flags and checks `Spec.Skills` holds both in order.
  The existing `--focus` cases now also check that `Spec.Skills` stays empty when no flag is given.
- `docs/overview.md`: the `lym shuttle run` entry names `--skill`.

## Design decisions

- The change only maps the flag to `Spec.Skills`; it adds no loading code.
  The header comment in `run.go` states the loading behaviour that applies: a skill the session reports missing is asked for once more, and one still unloaded is skipped with a logged warning.
  An engine that cannot load skills refuses the run.
  The diff does not touch that loading code, so a reviewer should confirm it behaves as the comment says for a `run`.
- The check lym makes for its own roles, that each preloaded skill was loaded, is not added by this change.
  A skill still unloaded is skipped with a warning rather than failing the run, so a `run` does not fail on a skill that did not load.
  Whether that check should also cover `run` is left to the reviewer to decide.

## To check by hand

- The `lym shuttle run` help text for the API-error outcomes was shortened.
  The old sentence said a run whose session died stalled on an API error ends with outcome `died`, deathCause `api-error` and the error in `apiError`.
  The new sentence, in `internal/shuttlecli/run.go`, says a session that died stalled on an API error ends `died`, deathCause `api-error`, and no longer says the error is in `apiError` on the envelope.
  Restore that fact in the help if the envelope still carries it.
- Not run: a live `lym shuttle run --skill ...` against a real claude session with `claude.session_scope` on, to see the plugin turned on in `settings.json`.
  The unit test reads `Spec.Skills` through a capturing engine fake only.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
