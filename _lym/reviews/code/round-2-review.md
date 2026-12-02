---
verdict: BLOCKING
prior:
  - id: F1
    status: resolved
    answer: "claudeFileCandidates now emits the working directory's CLAUDE.md beside a heddle-rendered override as DeliveryOmitted with the reason \"written for Claude Code; heddle's codex-file render holds the instructions written for Codex\", its doc comment states the omission, and the AutonomousSpecWithSkills row expects DeliveryOmitted with the verdict listing CLAUDE.md; lym gate test over codexengine and shuttleparity passed at tier0 (370 passed, 8 skipped)."
  - id: F2
    status: open
  - id: F3
    status: resolved
    answer: "The Blast radius line reads codex. Only Codex sessions' instructions change: the claude-file render, its re-render paths and the Claude launch are untouched by the diff."
findings:
  - id: F1
    carries: F2
    severity: BLOCKING
    class: design
    location: pattern/PATTERN-engine-parity.md:3
    summary: A Codex session in a heddle-rendered worktree still goes without the repository CLAUDE.md a Claude session of the same role gets, against PATTERN-engine-parity's rule, and the range lands no change to pattern/PATTERN-engine-parity.md and no Pattern-Departure trailer
    fix: "The parent ruled this in scope: the record's Added after Discussion entry asks for the exception, so the background must state it. In pattern/PATTERN-engine-parity.md, under `## The launch manifest`, after the bullet that opens `An item's delivery is delivered, native or omitted.`, add a bullet stating that a repository CLAUDE.md beside a heddle-rendered AGENTS.override.md in a Codex session's working directory is written for Claude Code alone, so a Codex launch omits it, neither carried in the render nor named by the instruction-file pointers, and lists it as an omitted instruction-source item with its reason. Unverified: whether a background-file sentence needs a PATTERN change declared in the directive; this round's directive declares none, and PATTERN.md's one-line entry text is left unchanged by this fix."
---

### [BLOCKING] PATTERN-engine-parity still lacks the CLAUDE.md exception the diff makes

**Location:** `pattern/PATTERN-engine-parity.md:3`

**Issue:** The rule reads "A session launched on an engine gets every skill, standing passage, instruction file, guard, hook and directive that a session of the same role gets on another engine."
Before the diff, a Codex session in a heddle-rendered worktree got the repository `CLAUDE.md` through the `codex-file` render.
After it, `fileText` no longer carries that file, `claudeFileIsUnread` keeps it out of the pointers, and `claudeFileCandidates` (`internal/shuttleengine/codexengine/manifest.go:321`) records it as omitted.
A Claude session of the same role still gets it natively (`internal/shuttleengine/claudeengine/manifest_test.go:146`).
The parity tests stay green only because the comparison matches by channel and key whatever the delivery (`pattern/PATTERN-engine-parity.md:31`), so an omitted item counts as present.
The commits in the range carry no `Pattern-Departure:` trailer, and `pattern/` has no diff.
The parent ruled the prior finding in scope, so the gap is the background's missing sentence, carried here as `design`.

## Focus notes

- Focus 1: the working directory's `CLAUDE.md` beside a heddle-rendered override is now reported as omitted with a reason, not as delivered or native.
  The `claudeFileCandidate` doc comment stays true, since that helper builds only the pointed and native items, and `claudeFileCandidates`' doc names the omitted case.
  The `AutonomousSpecWithSkills` row and the verdict check expect the omitted item.
  Not a defect.
  The `!pointed` guard in the new branch never fails, since `claudeFileIsUnread` returns false for that same file; it is harmless and below this incremental round's bar.
- Focus 2: carried above as F1.
- Focus 3: `codex` covers every session whose instructions the diff changes; prior F3 is resolved.
