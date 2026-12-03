---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    location: pattern/PATTERN-file-length.md:26
    summary: The background states "No file joins the list" under a (test) entry, but the guard cannot tell a new ratchet entry from an old one, and the Bound line does not say so.
    fix: "In pattern/PATTERN-file-length.md, below the existing `- Bound:` line at the end of `## Enforcement`, add a line: `- Bound: the guard cannot tell a new ratchet entry from one listed when the cap came in, so a new file past the cap with its own entry passes; review holds the list closed.` Change no other line."
    origin: handler
---

### [LOW] The background's "No file joins the list" rule has no stated bound

**Location:** `pattern/PATTERN-file-length.md:26`

**Issue:** The `## Rule` section says "No file joins the list", and the `PATTERN.md` index line marks the entry `(test)`.
`fileLengthFailures` in `cmd/lym/filelength_test.go` checks each file against whatever entry the map holds.
A change that adds a 1200-line file together with a `fileLengthRatchet` entry of 1200 therefore passes the guard.
The only `Bound:` line covers which files are left unscanned, not this gap.
A reader of the background would take the closed list as guard-enforced, when only review holds it.

## Rejected

- Tightening ratchet fails only at landing (handler): a change that trims a listed file without lowering its entry passes the card gates and first fails at Parent-Align. `pattern/PATTERN-test-speed.md` accepts this bound for every whole-tree `cmd/lym` guard, and the change description states the tightening as a design decision, so it is not a defect.
- Tightening goes beyond the entry's wording (lens:code-scope, raised and dismissed there): requiring the entry to be lowered keeps "listed with their current length" true and makes "may only shrink" hold against regrowth. It is within the entry's scope.
- Vacuous scan also reports every entry as "no such production Go file" (lens:code-correctness, noted as noise): `RequireFloor` still names the real cause, and the verdict is right.

## Ground truths checked

- Every one of the 41 ratchet entries equals its file's current `wc -l` count. The over-cap set from `git ls-files` is exactly the map's key set.
- The filesystem walk finds 2258 production files under `internal/` and `cmd/`, the same as `git ls-files`, with no untracked or ignored Go files. So the scan covers exactly the tracked production files.
- The diff touches only the guard file, `PATTERN.md` and the new background file, and it splits no file.
