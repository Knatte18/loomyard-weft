## Goal

```markdown
Imported from [issue #397](https://github.com/Knatte18/loomyard/issues/397).

The shell guard denied a whole Bash command because it contained `rm -rf` of a directory under `/tmp` or under `~/.cache`.
The unrelated parts of the same command were denied with it.
`rm -r` of the same path was allowed.

This is abnormal because the two forms remove the same thing, so the guard's verdict depends on a flag and not on the target,
and a compound command loses its harmless parts to one refused part.
Make the guard treat `rm -rf` and `rm -r` of the same literal path alike,
and name the refused part in its refusal so the writer can resend the rest.

Provenance: task `area-account-dir-trial`, note `Darn-Write.md`.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-05): No bug fixed

Decision: lym's shell guard has no rm -rf row and treats -rf and -r alike; the deny came from the operator's own Claude Code settings (permissions.deny Bash(rm -rf /*) in ~/.claude/settings.json), and lym's guard steers already name the refused part since a3b16a709. The run changes no code and lands with no change, or with only what its writer judges needed to state this in its report.

Rationale: The writer's reading of internal/shellguard and the claudeengine denies shows no lym fault for a red-first test to reach; the settings file lies outside this repository and is the operator's to change.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
