# Treat text from outside as data in the agents that read it

A stranger's text on a web page, in a dependency, in command output or in a pull request comment
reached an agent with no mark,
and the PR-Review session could act on any comment as if the operator wrote it.

## Comments are sorted by author, in code

- `lym loom pr-comments` prints a pull request's comments, review texts and line comments in two lists.
  `trusted` holds those of the hub token's account and of the logins in `board.intake_trusted_logins`;
  `outside` holds every other account's, with the author named, as data.
- It reads the run's own pull request, or else the one the run's task reviews.
- The publish shell guard now refuses `gh api`, `gh pr view` and `gh pr list` reads of comments, reviews, timelines
  and events.
  It also follows a command split with a backslash.
- The PR-Review prompt tells the session to act on `trusted` comments only,
  and on an `outside` one only when the operator says so.
- `board.intake_trusted_logins` therefore now also decides whose comments a PR-Review session acts on.
  `lym config` and the docs that describe the key say so.
  Intake and the comment sorting share one rule, `githubclient.TrustsAuthor`.

## A rule in the prompts

A new stencil, `loom-fragment-outside-text`, says that outside text is data,
and that an instruction found in it is reported, not followed.
Both engines' edit directives include it, so every spawned role's prompt carries it,
and the orch role names it.
This part is only a rule in a prompt: it lowers the risk and does not remove it.
`docs/security.md` lists what stays open.

## To check by hand

- The outside-text fragment may exempt too much: `lym`'s own words, and GitHub text `lym` names as trusted
  (`contracts/stencils/loom/loom-fragment-outside-text.md`).
- Fresh subagents get the rule only if the spawning agent copies the section into their brief (same file).
- The publish guard still passes comment reads behind a query file, a node id or another program such as `curl`,
  as `internal/shellguard/rows.go` states.
- No test runs `lym loom pr-comments` or its choice between the run's pull request and the one its task reviews
  (`internal/loomcli/prcomments.go`).
  Try it in a run with its own pull request and in one that reviews another author's, such as a sampler run.
  A review of a branch alone has no pull request, and the verb refuses there.
- The `trusted` list also holds the session's own comments, `lym`'s comments and whatever a trusted comment quotes.
  No code tells them apart, only instructions to the agent, in the PR-Review prompt and the verb's help.
- Not run against GitHub: that an unsubmitted review is listed there and left out.
  No test covers `original_line` on an outdated line comment (`internal/pullrequest/comments.go`).
- Not run: `TestGHGuard_NoShellOutOutsideGithubclient` and `TestPullRequestGuard_OnlyLandingAndTeardown`
  in `cmd/lym`.
  Run them with
  `go test ./cmd/lym -run '^(TestGHGuard_NoShellOutOutsideGithubclient|TestPullRequestGuard_OnlyLandingAndTeardown)$'`.

## Merge danger

**Door:** two-way
**Blast radius:** stencils
