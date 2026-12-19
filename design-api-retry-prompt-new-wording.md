# Revive misreads Claude Code's new API-error retry prompt as a draft

`api-retry-prompt-new-wording` · Task · bug, shuttle, tender · running · Code-Burler-Review

## What was seen

On 2026-12-19 `lym tender revive creel-machine-mail-link-gate` refused the strand `ly:creel-machine-mail-link-gate:code-burler-review` with
`the input box holds a draft: "Send a message to try again"`.
The tender left the run stopped and named clearing the pane's input box by hand as the way out.

## Cause

`apiErrorRetryPrompt` in `internal/shuttleengine/claudeengine/session.go` matches only `Resend your message to try again`.
Claude Code now leaves `Send a message to try again` in its input box after an API error,
so `holdsOnlyAPIErrorPrompt` no longer knows it and the readiness check reads it as a draft someone typed.

## Fix

Recognise both wordings as Claude Code's own retry prompt, with a test of each,
so a revive clears and resends after an API error with no one at the pane.
