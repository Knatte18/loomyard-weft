## Goal

```markdown
## Seen (operator, 2026-12-05)

Neve now runs kernel 7.3.0-1007-oem with Landlock ABI 11, so Landlock can be tried for real.
Lym is to get the closed area in time, but no more area code goes into lym until we know in full how Landlock behaves.
A wrong ruleset in a lym process could lock lym itself out of its files and sockets.
The only proof so far is the probe `docs/research/platform/landlock-resolve-unix-probe/main.go`.

## Idea

A research run of small standalone Go binaries, each in its own directory under `docs/research/platform/landlock-trials/`,
each run on Neve in its own temporary directory outside every hub, never inside a lym process or a hub's tmux server.
Each binary tries one question the closed area's decision record (`lym board get closed-area --record`) rests on:

1. Inheritance and scope: a restricted process starts a child; the child is bound, and the parent shell and every sibling process are not.
2. Socket grants (D5, D6): connect to a granted and an ungranted unix socket under `LANDLOCK_ACCESS_FS_RESOLVE_UNIX`.
3. tmux under a domain (D6): a tmux server started inside one domain, and a client in a sibling domain attaching to its socket.
4. Toolchain under the area's allow list (D6, D10): `go build`, `git` and `claude --version` run under the ruleset, every denied path recorded.
5. Linked account directories (issue #356): a write grant on an account directory and read grants on its `plugins` and `settings.json` link targets;
   whether a write through the link is refused, and whether Claude Code writes `.credentials.json` by rename.
6. Threads and seccomp (D4): `LANDLOCK_RESTRICT_SELF_TSYNC` in a multi-threaded Go binary, with the static seccomp filter applied before it.
7. Failure modes: a rule on a missing path, a ruleset that leaves out the working directory, and what each error looks like to the caller.

The run writes a report, `docs/research/platform/landlock-trials-2026-12.md`, listing per trial what was seen and where the decision record's assumptions hold or differ.
A difference from the record is put to the operator before any area task goes on.

Cap: one machine (Neve), the seven binaries above, each run once and repeated once, no lym code changed, no hub process restricted.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - detach-e-domain-unmeasured (class design, severity MEDIUM, open in rounds 1)
  - missing-path-row-tests-helper (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
