---
verdict: APPROVED
---

No finding survives consolidation.
The forks for code-correctness, code-affected-set and code-scope each returned none, and the handler's own candidates are rejected below.

Each focus entry, settled:

- Bullet against `internal/tenting` and `docs/tenter-network.md`: the statements hold.
  `emptyLoginFile` (`internal/tenting/tenting.go:513-517`) puts the stand-in in the system temp directory because tenter refuses a start whose grants reach a login file.
  `internal/tenting/agentpolicy/grants.yaml:140` grants `${lym_temp}`.
  `docs/tenter-network.md:20` says no grant reaches the real login.
  The bullet's conclusion names the stand-in login file, which is the case the friction note hit.
- `the PATTERN entry that places it`: in this repository that is `PATTERN-lym-files`, whose Temp root background (`pattern/PATTERN-lym-files.md:182-183`) places the stand-in login file and gives the same reason.
  A fix author reaches it from `PATTERN.md`.
  The bullet asks for every check that refuses a place, and tenter's refusal is named as the example, so the author can find both.
- Reach: `composeReviewPrompt` and `composeFixPrompt` (`internal/burlerengine/prompt.go:174`, `:219`) both render this format, so every agent that writes or applies a `fix` in a burler round reads the bullet.
- Form: the bullet follows the `for <kind of fix>, <what to read>, since <why>` shape of its siblings at `burler-review-format.md:35-40`, and the previous sibling's `.` became `;` to keep the list's punctuation.
  The tenter example is the login-file rule that the goal asks the review stage to state.
- Commit 67b0384b6: the message matches the one-file diff.
  Its `Root-Cause:` line names the defect the diff removes: the list of facts named no check on where a moved file may lie.
  It carries no `Pattern-Departure:` trailer, and none is needed.

## Rejected

- The tenter example is project-specific for a stencil that every hub receives: rejected, since the goal asks the review stage to state the login-file placement rule, and the generic rule leads the bullet with tenter as one example.
- The summary's claim that the rule reaches both halves overstates it, because the bullet addresses whoever writes a `fix`: rejected, since `composeFixPrompt` renders the same format into the fixer's files, so the claim holds as written.
- The bullet's conclusion covers a stand-in login file and not the real one: rejected, since the real login file already lies outside every grant (`docs/tenter-network.md:20`, `grants.yaml:73`) and is not a file a fix moves.
