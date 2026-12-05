## Goal

```markdown
## Seen (docs/research/platform/landlock-trials-2026-12.md, trial 5)

Inside the closed area an agent gets write on its account directory (`~/.claude-account<n>`), which holds the `settings.json` and `plugins` symlinks into the shared `~/.claude`.
The agent cannot write through either link, but it can replace the `settings.json` link with a file of its own by rename and remove the `plugins` link.
The next Claude Code session on that account then loads the agent's own hooks and plugins instead of lym's, so lym's guards stop holding inside the area.

## Aim

Find, with measurements, a layout and Landlock grant set under which no process in the area can change what the next Claude Code session on its account loads, while that session still runs and keeps its login.
The report recommends one design, with the evidence for it, and names every difference from the closed area's decision record (`lym board get closed-area --record`, D10).

## Questions

1. Which paths a Claude Code session reads its configuration from: settings, hooks, plugins, skills, agents, commands, `CLAUDE.md`, output styles, MCP servers in `.claude.json`, and any other file that changes what a session loads.
2. Which paths a session writes in its account directory during start, a turn, a token refresh and its end, and how: in place, by rename into the same directory, or by creating a file.
   Settle whether `.credentials.json` and `.claude.json` are replaced by rename, which would need write on the directory itself.
3. Whether a grant set that gives write only on the named subpaths and files a session writes, and none on the account directory itself, lets a real session start, take a turn and keep its login.
4. Which other layouts close the hole when 3 fails, each tried: Claude Code's managed settings under `/etc/claude-code` and their hooks-only-from-policy setting, the links moved into a directory the area may only read, Landlock's `REFER` right withheld, or another the trials point to.
5. For each file from question 1, whether an area process can replace or remove it under the recommended design.

## How

- Standalone Go test binaries, as `landlock-trial-binaries` built them under `docs/research/platform/landlock-trials/`, run outside every hub; no lym code changes.
- Watch a session's file access with `strace -f -e trace=file` or `inotifywait`, never Python.
- The report goes to `docs/research/platform/` beside `landlock-trials-2026-12.md`.

## Cap

- One machine: Neve, on its current kernel.
- One Claude Code version: the installed one.
- Real Claude Code sessions: at most six, each one start, one short turn and its end, on one account.
- Each trial binary runs twice; a result that differs between the two runs once more.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F10 (class design, severity BLOCKING, open in rounds 2)
  - F11 (class decision, severity MEDIUM, open in rounds 2)
  - session-binary-single-run-vs-cap (class decision, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
