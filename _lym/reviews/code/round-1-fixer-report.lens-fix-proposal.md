```yaml
lens: fix-proposal
outcome: reported
```

Lens fix-proposal: I challenged the two proposals the fixer carried out as written (F1 and F2).

**F1:** no findings.
- The probe sits in the same env block as the two `5m` keys, so if Claude Code reads that block, all three keys come with it.
- The session can't produce `project-layer-read` without reading it from the environment.
- The red-check run showed the control fails when the key is absent (got `""`).
- The prompt changed from writing DONE to writing the probe value. Nothing downstream needs DONE, since the run still finished as Done and passed.

**F2:**
- **LOW** — `internal/shuttleengine/claudeengine/doc.go`, the rewritten line "An opened session outside a hub gets no scope; its settings hold the prompt-cache TTL env and the status line alone."
  - Summary: the proposed text says the status line is always there. The other rewritten line (old 540) correctly makes it conditional, so the two lines now disagree, and "alone" reads oddly after two items.
  - Evidence: `command.go:528-537` sets `statusLine` only when `lymErr == nil`. The status line is skipped with a warning when the lym binary does not resolve (`command.go:526`). `writeStandaloneOpenSettings` adds it only when it is non-empty (`command.go:639`).
  - A form that holds: "An opened session outside a hub gets no scope; its settings hold the prompt-cache TTL env and, when the lym binary resolves, the status line."

I created no throwaway repositories.

Tool calls:
- grep of `command.go` for the `writeStandaloneOpenSettings` call site and `statusLine` assignments: my context showed the function but not its caller.
- Read of `command.go:524-543`: to confirm when `OpenLaunch` leaves `statusLine` empty.
