---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/codexengine/manifest.go#claudeFileCandidates
    summary: The Codex launch manifest still records the working directory's CLAUDE.md beside a heddle-rendered AGENTS.override.md as native, though after this diff Codex neither reads it (the override wins) nor receives it through the render
    fix: "In claudeFileCandidates (internal/shuttleengine/codexengine/manifest.go), when dir == launched.workDir and heddleRendered(filepath.Join(dir, agentsOverrideFile)) holds and the file is not in launched.unread, emit the CLAUDE.md item as shuttleengine.DeliveryOmitted with a Reason such as \"written for Claude Code; heddle's codex-file render holds the instructions written for Codex\", instead of DeliveryNative. Both helpers are unexported in package codexengine, the same package. Extend claudeFileCandidate (or add a branch beside it) to build that omitted item, and correct its doc comment, whose \"one Codex reads itself is native\" no longer covers this file. Change the AutonomousSpecWithSkills row of TestPrepare_WritesTheManifest (internal/shuttleengine/codexengine/manifest_test.go:111) to expect item(shuttleengine.ChannelInstructionSource, \"CLAUDE.md\", shuttleengine.DeliveryOmitted). Unverified: that the shuttleparity seat and producer tests stay green; pattern/PATTERN-engine-parity.md:31 says the comparison matches by channel and key whatever the delivery, but the parity tests were not run."
  - id: F2
    severity: BLOCKING
    class: decision
    origin: lens:code-affected-set
    location: pattern/PATTERN-engine-parity.md:3
    summary: A Codex session in a heddle-rendered worktree now goes without the repository CLAUDE.md a Claude session of the same role gets, which contradicts PATTERN-engine-parity's rule, and the diff lands no PATTERN change and no Pattern-Departure trailer
    fix: "The parent rules between two choices. (a) Accept the exception: the parent declares a PATTERN-engine-parity change, and the diff lands it as a sentence in pattern/PATTERN-engine-parity.md. The sentence states that a repository CLAUDE.md beside a heddle-rendered AGENTS.override.md reaches a Codex session as an omitted instruction-source item with its reason, since it is written for Claude Code. F1's omitted item is the manifest side of the same choice. (b) Keep the constraint as written: the parent withdraws the Added after Discussion entry, and the Codex session gets the file again by another channel, such as the instruction-file pointers."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:43
    summary: "The Blast radius line names heddle, but the diff changes what every Codex session in a heddle-rendered worktree receives: the repository's CLAUDE.md rules no longer reach it"
    fix: "In _lym/landing/summary.md, change the line `**Blast radius:** heddle` to `**Blast radius:** codex`, one word covering the Codex sessions whose instructions the diff changes."
---

### [BLOCKING] The Codex launch manifest marks an undelivered CLAUDE.md as native

**Location:** `internal/shuttleengine/codexengine/manifest.go:311-338`, `claudeFileCandidates` and `claudeFileCandidate`

**Issue:** `claudeFileCandidate` gives `DeliveryNative` to every `CLAUDE.md` the pointers do not name.
In a directory, Codex reads the first of `AGENTS.override.md`, `AGENTS.md` and `CLAUDE.md` that exists (`instructionfiles.go:37`).
So with a heddle-rendered override in the working directory, Codex never loads the `CLAUDE.md` beside it.
The pointers skip that file (`instructionfiles.go:119-120`).
Before this diff the render copied the file in, so `native` was loosely true; now nothing delivers it.
The manifest therefore reports a delivery the session does not get, which breaks `PATTERN-engine-parity`'s definition of a native item as "one the provider loads itself".
It also keeps the omission out of the manifest's `Verdict`, which lists omitted items only.
`TestPrepare_WritesTheManifest/AutonomousSpecWithSkills` (`manifest_test.go:111`) writes a marked override beside `CLAUDE.md` and pins the false `native`.
Three lenses reported this defect: correctness, affected-set and tests.

### [BLOCKING] Engine parity no longer holds for the repository CLAUDE.md on Codex

**Location:** `pattern/PATTERN-engine-parity.md:3`

**Issue:** `PATTERN-engine-parity` requires a session on one engine to get every instruction file a session of the same role gets on another engine.
A Claude session reads the repository `CLAUDE.md`.
After this diff, a Codex session in a heddle-rendered worktree gets it neither through the render nor through a pointer.
This is what the record's `Added after Discussion` entry asks for.
The prompt's rule is that a constraint wins over anything else it conflicts with, and that the conflict is reported.
This is such a conflict between a listed constraint and the parent's decision.
The fixer cannot settle it with code, so it goes to the parent as a `decision`.
The range carries no `Pattern-Departure:` trailer, and the directive declares no PATTERN change.

### [LOW] The blast radius understates what the change reaches

**Location:** `_lym/landing/summary.md:43`

**Issue:** The diff changes the instruction text every Codex session in a heddle-rendered worktree starts with.
A repository with a `CLAUDE.md` and no `AGENTS.md` loses all of its rules on Codex.
What can break is those sessions' behaviour, not heddle alone.
The `two-way` door holds:
the dropped `codex-file-imports.json` is a never-tracked cache that an older binary reads as absent or stale with no harm, and the diff changes no tracked record or config meaning.

## Rejected

- The scope lens raised nothing, and the deletion of `importrecord.go`, `RenderRequest.Root` and the import-driven re-render goes no further than dropping the fallback requires; no finding.
- The removed tests (`CodexFileRecordsItsImports`, `TookInRendersTheCodexFileOnAChangedImport`, `RenderRecordsTheImportsInsideTheWorktreeRoot`) asserted only the deleted import behaviour, so no check is loosened; no finding.
- The code-tests lens's MEDIUM on `manifest_test.go:111` is the same defect as F1, whose fix updates that row; merged into F1.
