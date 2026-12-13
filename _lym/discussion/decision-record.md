## Goal

```markdown
## Seen

Registering a Claude account links `settings.json`, `plugins` and `CLAUDE.md` of `~/.claude` into the account directory (`linkSharedEntries` in `internal/shuttleengine/claudeengine/accountregistry.go`).
The agent policy grants the session write on `${account_dir}`, which Claude Code needs:
it writes `.claude.json` through a temporary file renamed into the directory.
With that write a tented session can replace a link, so a later host session on the account loads a planted plugin or hook.
A link cannot be made read-only, so the start guard in `internal/shuttleengine/tenter.go` refuses every tented start under a registered account:
"the tenter policy lets a start write or redirect ~/.claude-account1/plugins, ~/.claude-account1/settings.json".
Found in lyt's tented trial; no tented session with a registered account has started.

## Decision

lym guards the links itself (operator, 2026-12-13); tenter gets no change.

- The start guard accepts a link in the account directory when it is one of the shared entries lym makes,
  and it points at the shared entry of `~/.claude`; any other writable or redirectable trusted path still refuses the start.
- Before each tented start lym checks each shared link, and refuses the start when one does not point where it should.
- After each tented session ends, lym checks them again.
  A link that was removed, replaced or retargeted is put back to its target, and lym reports it:
  a line in the session's log and a creel mail to the orch naming the session, the link and what stood there.
- The remaining window, a host session started on the same account while a tented one has a link replaced, is accepted.

## Tests

- A changed link is restored after the session and reported.
- A start with a wrong link is refused.
- The guard still refuses any other trusted path the policy can write.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - account-own-file-passes-tented-start (class design, severity MEDIUM, open in rounds 1)
  - finalize-early-returns-skip-repair (class design, severity MEDIUM, open in rounds 1)
  - opened-and-revived-sessions-not-guarded (class scope, severity MEDIUM, open in rounds 1)
  - repair-runs-while-kept-session-alive (class design, severity MEDIUM, open in rounds 1)
  - stop-verb-runners-send-no-repair-mail (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
