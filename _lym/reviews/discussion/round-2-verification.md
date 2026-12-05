---
round: 2
entries:
  - key: null-status-cannot-tell-release-from-draft
    status: closed
    finding: F10
    reason: "decision-record.md D5 lines 137-142 key the release on a nil status after the write and keep status \"\" or draft as draft, D4 lines 89-90 and 96 name the status every create write sets, and the acceptance rows at 265-266 carry the status \"\" pass and the no-status refusal; ApplyPatch json-encodes \"\" as a non-nil value."
  - key: record-not-aligned-with-arbiter-entry
    status: closed
    finding: F11
    reason: "decision-record.md now has the Goal (line 7), D3 row (72), D4 release test from lym board list (91-95), D5 without depends_on in the changeable fields plus a depends_on set refused (147) and a prompt-rule release test (143, 152), no Auto-mode depends_on bullet, Open risks None, and the boardengine refused list names a depends_on set (266)."
---
