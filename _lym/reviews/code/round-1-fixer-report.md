---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The proposed wording says drift verify ran under `ede59689a`, but drift verify began at 09:49:10, before the 09:49:35 replacement; the report says the binary was replaced during drift verify and that code review and every later step began after it."
  - id: F3
    disposition: fixed
---

# Code review round 1, fixer report

## Changes

- **F1** (`c4ef1a0ec`): added the third rerun's line to the preamble outcome of `docs/research/area-trial-sandboxes-round-3.md`.
- **F2** (`4a7374741`, line wrap in `8e42fdff1`), fixed differently:
  the first Setup bullet of `docs/research/trial-step3-rer-c9a015-decisions.md` now names the replacement of `lym` by a build of `ede59689a`.
  Read for it: `go version -m` of the installed binary gives `ede59689a073`, unmodified, with tenter v0.13.1;
  its mtime is 09:49:35 UTC;
  `e9d520791` is an ancestor of `ede59689a`;
  the `cs` hub's `_bolt` commit `3b29bc3` at 09:49:36 UTC names `ede59689a073`.
  Not verified: the commit of the binary before the replacement, so the report keeps it as read at the run's start.
- **F3** (`4a7374741`): "34 tenter starts" is now "34 checks of a tenter start".
  `runCheck` in `internal/tenting/tenting.go` logs both trace lines.

No test was added or changed, so nothing was red-checked.
`lym gate test --guards` passed before each commit;
its diff scope was empty, so only the guard tests ran.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, over-long Setup line in the new report: fixed (`8e42fdff1`).
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
