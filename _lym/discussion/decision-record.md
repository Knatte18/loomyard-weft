## Goal

```markdown
## Seen

On the sandbox hub lyt (area-trial-lyt, 2026-12-14 20:47) the tented darn agent of dummy-r2-greet died mid-run.
Its pane ends with tenter's line: a process outside the start replaced, removed or renamed `~/.claude-account2/.credentials.json`, a read-only path or pin, so its mount no longer holds; the start is ended.
The agent policy pins the login read-only (`account-login`, `${account_dir}/.credentials.json`, `missing: refuse` in `internal/tenting/agentpolicy/grants.yaml`),
and the proxy route reads the access token from the same file.
Claude Code renews its OAuth login by replacing that file, and any unconfined session on the same account, such as an orch in a prime, does so on its own schedule.
So every tented agent on an account dies at the next renewal by any other session on it: a tented run cannot finish while another session shares its account.

## Idea

Keep the start alive across a renewal of the login by a process outside it.
Either the session gets no mount of the real file at all, since the proxy route already puts the token on each request from the file on the host,
or tenter learns a pin that follows a replacement of the file by an outside writer, which is ten:orch's to build.
The start still must not let the session replace the account's login or plant a token.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-15): Narrow to a clear halt; the real fix waits on tenter

Decision: Take (b). This run makes no policy change and keeps tenter at v0.7.0. When tenter ends a tented start because the account login was replaced from outside, lym reads that cause and halts the run with a reason naming it: the login was renewed by another session on the same account, and the way forward is lym loom resume, which starts a fresh session on the renewed login. The pane line and the halt reason say the same. No retry loop and no auto-resume in this run. The tenter feature (a pin that follows an outside replacement, or a header route that reads a refreshing token) is filed with ten:orch by the orch, and lym's adoption of it is a separate entry.

Rationale: The asker showed option 1 fails at tenter v0.7.0 and option 2 is tenter work not yet released; the narrower reading is the lym-only change.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class design, severity BLOCKING, open in rounds 1)
  - F4 (class decision, severity MEDIUM, open in rounds 1)
  - cause-only-on-seat-table-producer (class scope, severity MEDIUM, open in rounds 1)
  - pane-line-vs-halt-reason (class decision, severity MEDIUM, open in rounds 1)
  - stale-end-line-misattributes-death (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-51d73c -->
- Ruled by arbiter on 2026-12-15, on finding F4, at round 1 at Code-Bouncer of run tent-login-refresh-kills-start: Accept tenter's own end line as the pane line; it and the halt reason (ErrAgentDiedOnLoginReplaced) both name the login file replaced from outside as the cause, which meets the decision's "say the same", so no lym line is written to the pane.
<!-- /lym:ruling arbiter-r1-51d73c -->
