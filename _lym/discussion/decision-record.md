## Goal

```markdown
## Why

The study `docs/research/llm-code-run-unconfined.md` (paths 9, 12, 13 and 14):
some paths lym runs outside a tent are closed only when the tent's policy keeps their files read-only.
lym agents never edit `_tenter/`, so lym cannot write that policy; it can check it.

## What to build

At the check start before each LLM session launch, probe through tenter, with the session's own config,
whether the session can write any of:

- the account's Claude plugin tree, whose SessionStart hooks lym runs;
- Bolt's `_lym/config/` and `.lym/config/`;
- the account's `settings.json` and `.credentials.json`;
- lym's install directory, which the daemons re-execute;
- the prebuilt `lym` binaries under Bolt's `.lym/gate/`, which other strands' gate runs execute (`gateslot/pool.go`);
- the `.git/config`, `config.worktree` and `hooks/` of the code repository, the records store and Bolt.

A writable path refuses the launch with an error naming the path and the policy file to change,
the same way the launch reports a tenter refusal.
Only while `shuttle.tenting` is on.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - grants-beneath-guarded-directory-unseen (class scope, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-5959d9 -->
- Ruled by arbiter on 2026-12-11, on finding F5, at round 1 at Code-Bouncer of run tent-policy-probe: Accept the gap: keep probing a directory at its own path only. The fixer states in docs/research/llm-code-run-unconfined.md's outcome, its docs/research/README.md entry, the internal/shuttleengine package doc and the internal/tenting Check and probeScript doc that a write grant on a subdirectory or file beneath a guarded directory (such as one plugin's install directory or hooks/pre-commit) is not detected.
  Follow-up work outside the run, filed as the board note tent-policy-prob-followup-5959d9 (Probe write grants beneath guarded directories).
<!-- /lym:ruling arbiter-r1-5959d9 -->
