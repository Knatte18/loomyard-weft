# Setting a task back to draft answers ok while its run has already started

`draft-after-start` · Task · bug, board, dobby, batten · running · Code-Burler-Review

## What was seen

On 2026-12-24 four released tasks, `rewrite-part-5` to `rewrite-part-8`, were set back to `draft` with `lym board set-status`.
The dobby had started each run's first pass 14 to 25 seconds earlier.
The board had no run status on them yet, so each call answered `{"ok":true}` and the entries showed `[draft]`.
The runs went on, wrote their own status over the draft, and three of them reached their first agent.
The orch had told the operator that the four were held back.

## Workaround used

`lym tender pause <slug> --hold` on each run, once the status showed that they were running.

## Expected

- `set-status` to `draft` on an entry whose run has started, or is being started, refuses and names the way forward, such as the pause.
- A start that has not yet made its worktree may instead give way to the draft. In no case does the call answer ok while the run goes on.
