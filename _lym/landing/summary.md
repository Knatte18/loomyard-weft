# Tell sessions to brief each fresh subagent against `cd`

A session is told never to `cd` and to reach another directory through an absolute path, `git -C <dir>` or `env -C <dir>`.
That rule lives in the instruction file a session reads.
A fresh subagent does not reliably get it:
read-only subagents ran `cd` in their first listing call, which moves the working directory that later relative paths resolve against.

The subagent passage that both engines put in a session's prompt already says what each subagent's brief must carry, its effort and skills.
It now also tells the session to put the no-`cd` rule, with its three alternatives, in each fresh subagent's brief.

## Changes

- `internal/shuttleengine/subagentbrief.go` holds the shared sentence, `SubagentShellDirectoryRule`, so both engines word it the same.
- The Claude engine's passage (`claudeengine/subagents.go`) and the Codex engine's (`codexengine/subagents.go`) append it after the effort sentence.
- A fork shares the session's own context and already holds the rule, so the sentence names fresh subagents only.

## Design decisions

- The sentence rides on the effort sentence, so it appears whenever the passage names an effort, which the shipped agents config always does.
  A session launched without an agents config gets no effort sentence, and so no no-`cd` sentence either.
- The brief, not a shell guard, carries the rule: the slip changed no file, and the rule as written for sessions is advice to follow, not a refusal.

## Tests

- `TestPrepare_TellsTheSessionWhatItsSubagentsGet` (Claude) asserts the sentence in the appended prompt, with and without skills.
- The Codex prepare test asserts it in the subagent passage of every row that names an effort.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
