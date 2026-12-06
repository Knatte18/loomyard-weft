## Goal

````markdown
## What was seen

On the sandbox hub `lyt`, after `area-usage-other-hubs` landed, `lym area start` succeeded and `lym beam start` inside the area failed:

```
lym beam start: prime: shuttle: start: shuttle: the provider never became ready — ... outcome "died";
the last pane capture was saved to startup-capture.txt; ... no session-start line in the events file
```

The capture (`lym-test/.lym/shuttle/<run>/startup-capture.txt`) shows Claude Code's first-run screen,
"Let's get started. Choose the text style that looks best with your terminal", and the pane's first line is
`bash: /home/knatte/.bashrc: Permission denied`.

Area sessions keep their own Claude config dir under the hub (`claudeengine.accountLaunch`), by design,
so the first boot of an area meets Claude's onboarding and its login, which no lym verb or message names.
The error says only that the provider died.

## Work

- Make an area hub's first boot reach a working session, or stop with a way forward that names the operator's exact step.
  Choose the narrower design within the area contract:
  seed the onboarding state in the area account's config dir so the theme screen never shows,
  and either name the login step (which command, in which pane or worktree, for which account) or provide a verb for it.
  Never grant the area write on the host's `~/.claude*`.
- When shuttle's startup capture shows Claude's onboarding or login screen, the error names that and its way forward,
  in place of "the provider never became ready".
- The pane's shell reads `~/.bashrc` and is refused: either grant read on it in the derived contract or start the pane's shell without it; choose and document.
- Document the first boot of an area hub in the area docs.

Delivers: `lym beam start` on a fresh area hub either brings the orch up or names the one step the operator takes.
````

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - setup-screen-still-driver-bounded-transient (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
