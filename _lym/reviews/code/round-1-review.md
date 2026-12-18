---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: handler
    location: PATTERN.md:22
    summary: Three shortened entries drop an exception their background keeps, so the overview line now forbids what the rule allows (cli-cobra lym farm, hub-view in-process board writes, run-relay stale bypass)
    fix: "In PATTERN.md restore each dropped exception in short form, keeping the rest of the new wording. Line 22 PATTERN-cli-cobra: append `; `lym farm`'s modes run ahead of that root` after the cliwire clause. Line 23 PATTERN-hub-view: append `, board writes in process` after `as children`. Line 49 PATTERN-run-relay: insert `; with its tick record stale, straight to the orch` before `, with one orch prompt`. Then re-measure PATTERN.md with wc -c and update the byte figures in _lym/landing/summary.md to match (each restored clause adds about 30 to 45 bytes, well inside the 2,230-byte margin)."
  - id: F2
    severity: MEDIUM
    class: design
    origin: handler
    location: PATTERN.md:50
    summary: PATTERN-dobby-runs drops the `only` from `front tasks only via fronttask`, weakening a prohibition the goal asks to keep unchanged
    fix: "In PATTERN.md line 50 change `front tasks via `fronttask`` to `front tasks only via `fronttask``."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: PATTERN.md:73
    summary: PATTERN-tent-exits now reads `untented mail only to its hub's orch`, which can be read as mail from an untented strand instead of mail to one
    fix: "In PATTERN.md line 73 change `untented mail only to its hub's orch` to `mail to an untented strand only to its hub's orch`."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/specs/loom-discussion-spec.md:49
    summary: The new trigger `would take PATTERN.md past its headroom line` misses the case the lint also fails, growth of an overview that already stands above the line
    fix: "In contracts/specs/loom-discussion-spec.md:49-50 and contracts/stencils/pattern/pattern-directive-designer.md:21, word the trigger as `would grow PATTERN.md past its headroom line, or grow it at all while it stands above the line`, keeping the rest of each sentence."
---

### [MEDIUM] Dropped exceptions turn three overview lines into stricter rules

**Location:** `PATTERN.md:22`, `PATTERN.md:23`, `PATTERN.md:49`

**Issue:** The goal asks to shorten entries while leaving the rules unchanged.
The overview line is the text the directives render as a binding constraint, and reviewers judge code against it.
Three rewrites drop an exception rather than detail, so the line now forbids what the background's rule allows:
- `PATTERN-cli-cobra` drops the gate farm server's modes, `lym farm`, which run ahead of the root (`pattern/PATTERN-cli-cobra.md:3`, `:41-43`).
  The line now reads as if every CLI module were a subtree of that root.
- `PATTERN-hub-view` drops "board writes in process" (`pattern/PATTERN-hub-view.md:17`).
  The line now says its actions run lym verbs as children, with no in-process board-write exception.
- `PATTERN-run-relay` drops the stale-tick bypass (`pattern/PATTERN-run-relay.md:25`) and adds "only" ("to the orch only via the run relay").
  A run post that goes straight to the orch when the relay is stale now contradicts the overview.

The other dropped clauses are detail, which the backgrounds state at the same strength; these three are exceptions, so the summary's claim that no rule changed does not hold for them.

### [MEDIUM] PATTERN-dobby-runs loses an `only`

**Location:** `PATTERN.md:50`

**Issue:** The old line read "front tasks only via `fronttask`"; the new one reads "front tasks via `fronttask`".
The background keeps the prohibition ("Only fronttask files a front task", `pattern/PATTERN-dobby-runs.md:17`), but the overview line now states a route rather than a sole route.
The saved bytes are five; the change weakens a prohibition the goal asks to keep.

### [LOW] PATTERN-tent-exits: "untented mail" is ambiguous

**Location:** `PATTERN.md:73`

**Issue:** The old clause was "mail to untented strands only to its own hub's orch".
"Untented mail" reads naturally as mail from an untented sender, which inverts the subject of the rule held in `pattern/PATTERN-tent-exits.md:44` and `pattern/PATTERN-agent-addressing.md:30`.

### [LOW] The new designer trigger misses an overview already above the line

**Location:** `contracts/specs/loom-discussion-spec.md:49`, `contracts/stencils/pattern/pattern-directive-designer.md:21`

**Issue:** `pattern.HeadroomLimit` (`internal/pattern/headroom.go:11-12`) is `max(len(base), HeadroomBytes, merged)`, so with an overview already above the line any growth fails.
"Would take `PATTERN.md` past its headroom line" reads as not applying there, which is the state this task started from (15,636 against 15,564).
A designer then meets the `pattern-headroom` stop the rule exists to prevent.

## Notes on the focus

- Byte figures verified: base 15,636, head 13,334 (`wc -c`), line 15,564 (`internal/pattern/check.go:19`), margin 2,230, above 2 KiB.
- Every entry's rule text is at most 217 characters, under `MaxEntryTextChars` (280); IDs, `(test)` markers and background links are unchanged.
- Every other dropped clause was found in its background at the same strength, among them `PATTERN-github-auth`'s pull-request callers and `internal/pullrequest` import rule (`pattern/PATTERN-github-auth.md:15`, `:21`), `PATTERN-pair-remote`'s Bolt-hold yield (`:68`), `PATTERN-config-layers`'s per-task lookup (`:120`, `:130`), and `PATTERN-gate-farm`'s forced-command, masking and subuid limits (`:8`).
  `PATTERN-github-auth`'s pointer to "the callers the background names" still tells a reader when the entry applies and that other callers are forbidden.
- No untouched entry is long: the longest untouched one is 184 characters.
- No test, Go code or stencil quotes the removed wording; `docs/research` captures are measurement records.
- The new spec sentence and stencil bullet agree with `patternHeadroomWayForward`, `pattern-line-unprescribed` and the `changes` bullet shape; a local entry adds no bytes to `PATTERN.md`, so the rule rightly stays silent for it.
- Merge danger `two-way`, blast radius `pattern`: the diff changes no record format, setting meaning or data, so both hold.

## Rejected

- None.
