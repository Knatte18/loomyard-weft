# shuttle run: take a repeatable --skill as shuttle open does

`lym shuttle run` had no way to preload skills.
With `claude.session_scope` on, the claude engine turns a plugin on only when the session preloads one of its skills,
so a session started with `lym shuttle run` got every plugin off,
and the Skill tool answered Unknown skill for `scribe:*` and `ly:*` skills.

## Change

- `lym shuttle run` takes a repeatable `--skill`, the same flag `lym shuttle open` takes, and sets `shuttleengine.Spec.Skills` from it in the order given (`internal/shuttlecli/run.go`).
- The verb's help text says how the skills load and why a run that needs a plugin's skills names them.
- `docs/overview.md` notes the flag beside `lym shuttle run --model`.

## Design decisions

- The check that each preloaded skill was loaded is the one every run with `Spec.Skills` already gets:
  the runner awaits the load turn, asks once more for each skill the session did not load, then skips it with a logged warning before typing the prompt.
  An engine without the skill-loader capability refuses a run that names skills at start.
  So the flag needs no check of its own in the CLI.
- `--role` on `lym shuttle run` stays a strand-name token and adds no role skill list; only `--skill` names skills.

## Tests

`TestRunCmd_FocusFlag` in `internal/shuttlecli/cli_test.go` gains a `SkillsInOrder` row and a `Spec.Skills` assertion on every row.
On the base the row fails, since cobra refuses the unknown `--skill` flag.

## Merge danger

**Door:** two-way
**Blast radius:** shuttlecli
