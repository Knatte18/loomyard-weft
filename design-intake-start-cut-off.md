# An intake start cut off midway leaves an idle agent nobody notices

`intake-start-cut-off` · Task · bug, board, shuttle, dobby · running · Code-Burler-Review

## What was seen (2026-12-25)

`lym board intake start` was killed about a minute before its end, when the operator stopped the orch's tool call.
By then it had opened the strand `ly:intake`, and the session had loaded its skills and answered `ok`.
Its task was never sent, and no intake record was written.

- The session stood live and idle for half an hour, with no issue taken in.
- Nothing named it: no notice, no report and no `failed` line.
- The operator found it by looking at the window.

The transcript ends at the `ok`:
`/home/knatte/.claude-account1/projects/-home-knatte-Code-loomyard-LYMHUB-loomyard/076e346b-90ac-42b0-987e-e0cda624f488.jsonl`

Workaround: `lym reed remove <guid>`, then `lym board intake start` again.

## Expected

A start that is cut off between the opened session and the sent task leaves nothing behind that looks like an agent at work:
either the start finishes without its caller, or the dobby finds the session without a task, ends it and says so.

## Check

Other starts that open a session first and send its task after may share the fault, such as the triage and tidy agents.
Fix it in the shared start where they do.
