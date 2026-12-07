# The autonomy module offers draft releases to the orch instead of releasing them

`autonomy-draft-release-orch` · Task · bug, dobby, orch, stencil · running · Code-Burler-Review

## What was seen (2026-12-07)

At `beam.autonomy: full` the autonomy module's release pass (`internal/autonomyengine/release.go`) released every draft task under the prime on its own,
with no orch in the loop:
`area-shell-bashrc` and `area-claude-login-print`, which the operator held as drafts until a research report and a design round;
`pyt-septim-farm-trial`, held until the septim farm is on;
and `codex-web-hook-probe`, while Codex is disabled.
The orch set them back to draft, and the pass released them again within seconds.
Only a park stops the pass, and only the operator sets a park.

## Operator decision (2026-12-07)

A draft task stands as a draft for a reason.
The autonomy module never releases one mechanically: an LLM, the orch, judges each release.

## Work

- The release pass no longer writes a release.
  It mails the orch each draft task it finds releasable, with what the task waits on, and the orch releases it or leaves it.
- A draft the orch leaves is not offered again until the entry changes, so the orch is not asked every tick.
- The orch's autonomy rules say the orch releases a draft only when its body records no operator hold,
  and what counts as one: an "Operator decision" passage that keeps it waiting, a wait on the farm or another machine, a disabled tool.
- Triage at full autonomy keeps making draft tasks from notes; those drafts reach the orch through the same mail.
