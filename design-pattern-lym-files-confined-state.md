# Admit per-worktree state a confined session must not reach in PATTERN-lym-files

`pattern-lym-files-confined-state` · Task · enhancement, reed · starting · Worktree-Create

Depends on: [`reed-replay-rewr-followup-f23a98`](design-reed-replay-rewr-followup-f23a98.md)

PATTERN-lym-files says a worktree's never-tracked state lives under `.lym`,
and the machine-wide section takes only facts of the machine.
Run `reed-replay-rewr-followup-f23a98` put reed's launch scripts in a lymdirs directory outside `.lym`,
because a confined session is granted the worktree's `.lym` and must not reach the scripts;
it landed with a Pattern-Departure trailer naming PATTERN-lym-files.

## Idea

Amend PATTERN-lym-files to admit per-worktree state that a confined session must not reach,
kept under the per-user lym state directory in a named lymdirs directory.
Update PATTERN.md's entry line and the Durable and ephemeral state and Machine-wide state rules in `pattern/PATTERN-lym-files.md`,
and drop the departure once the rule covers it.
