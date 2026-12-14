---
verdict: CONTINUE
rationale: "Round 1 carries 3 BLOCKING findings (F1, F2, F3) and 8 further design findings at MEDIUM (F4-F11), so the gate is not met"
---

The decision rule asks for `CONTINUE` while the latest round carries a BLOCKING finding or a `design` finding at MEDIUM or worse.
This round carries both.

- **BLOCKING:** F1 (the plugin-tree install condition can reinstall without end), F2 (a pre-change hub's start script still swaps the farm), F3 (offering on a differing build id leaves a partial install unrepaired).
- **MEDIUM, `design`:** F4, F5, F6, F7, F8, F9, F10, F11.
- **LOW:** F12 and F13 (`design`), F14 (`consistency`).

No finding was relabelled in class or severity.
The review has no `## Focus departures` section, so there is no departure to ratify or reject.
No finding cites a violation of a `PATTERN.md` entry.
This is the first round, so there is no earlier ledger and no recurring key.
