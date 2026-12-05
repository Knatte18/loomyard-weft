---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

## Changes

- F1: `_lym/landing/summary.md` line 18 now says "all nine runs, three of each of netprobe, proxyprobe and folders.sh".
  `lym loom validate-description` returned ok.
  Not committed: the file sits under `_lym`, which the fixer never commits.
- F2: the report's preamble outcome now reads "open; nothing has yet acted on the study, and Multipath TCP passing the port rule is unaddressed.", the index entry's text.
- F3: the report's Go 1.24 sentence links the release notes' net section.
  I fetched `https://go.dev/doc/go1.24` first: it says "`ListenConfig` now uses MPTCP by default on systems where it is supported (currently on Linux only)".
  The curl and git clause now says no probe here checked it.
- F4: the table cell now reads "exit 9: connection to `127.0.0.53#53` failed: permission denied".
- F2, F3 and F4 touch one file and went in one commit, `bd831df72`.
  `lym loom lint-comments` returned ok.
  No test was added or changed, so no red-check applied.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
