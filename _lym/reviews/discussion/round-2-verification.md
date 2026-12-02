---
round: 2
entries:
  - key: d3-letter-list-default-narrows-auto
    status: closed
    finding: F27
    reason: "The record (decision-record.md) now leaves claude.account_letters unset by default in D3 (line 72-75), with D9 (line 175) and D12 (line 229) naming the unset-list case, D1 (lines 38-45) visiting every entry with an account value and committing list additions in the hub-wide step before any rename, and the tier0 and tier1 criteria (lines 314-319) pinning the A and B case, commit order, held rename and account-only entry; the fixer's map-aware letter set instead of positional letters is sound."
  - key: open-risks-skew-bullet-still-present
    status: closed
    finding: F28
    reason: "The Open risks section (decision-record.md line 306) holds only the equal-share and pre-change status-line bullets, the config-version-skew bullet is gone with no replacement, and both added entries (lines 273-283) are intact."
---
