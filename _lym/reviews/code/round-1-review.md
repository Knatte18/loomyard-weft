---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/orchrole/orch-role.md:74
    summary: The orch's role still tells it to read the forward file each [autonomy] line names, with no word on a file the module has since removed after its question settled or moved, or past the one-week bound.
    fix: "In contracts/orchrole/orch-role.md, under `## The autonomy module's mail`, after the line `Read that file and do what its instruction says.`, add one line: `A forward file that no longer exists names an item already settled or past its retention, and needs no action.` Keep the section's other lines as they are."
  - id: F2
    severity: NIT
    class: consistency
    origin: lens:code-correctness
    location: _lym/landing/summary.md:12
    summary: The change description says a file a live relay entry still names stays past the bound, but an entry written before this change carries no path, so pruneFiles (prune.go:33-37) does not count its file as live and removes it once it is a week old.
    fix: "In _lym/landing/summary.md, in the bullet on forwardRetention, change `A file a live relay entry still names stays past the bound` to `A file a live relay entry records by path stays past the bound`, leaving the rest of the bullet as it is."
---

The diff does what the Goal asks.
A question's forward file goes with its relay entry, through the one `removeForward` every settle path calls.
Any other forward file goes a week after its last write.
An answerer's directory goes as soon as no answerer entry names it, which is sooner than the bound and covers an answered question, a hand-on and a start that crashed before its record was written.
The prune runs last in the dobby's module `Tick`, under the same `m.mu` that `Hand` and every other forward or answerer writer holds, so it cannot race with a writer.
A file written in the current tick has a fresh modification time, so the age test keeps it.
The tests extend the two existing broad module tests rather than adding new ones.
The retention test sets file times from the fake clock and checks both sides of the bound: an expired run-post file goes, and a live question's file stays.
The docs and the research preamble and its index entry agree with the code, and "a week" matches `forwardRetention`.

### [LOW] The orch's role gives no handling for a forward file that is gone

**Location:** contracts/orchrole/orch-role.md:74

**Issue:** The role says each `[autonomy]` line names a forward file and tells the orch to read it.
The diff now deletes a question's file once its relay entry goes, which includes a question settled or moved before the orch reads the line, and any other file a week after its last write.
An orch that reads such a line finds no file and has no instruction for that case.

### [NIT] The change description overstates which live files stay past the bound

**Location:** _lym/landing/summary.md:12

**Issue:** `pruneFiles` counts an entry's file as live only when the entry's `Path` is set (`prune.go:33-37`).
An entry written before this change has no path, so its file goes after a week even while the entry stands.
The description mentions those older entries in a later bullet, but this bullet's claim is broader than the code.

## Rejected

- Missing `Root-Cause:` trailer: the board entry is labelled enhancement and cleanup, and it asks for a retention feature, not a fix of a defect in code that exists, so the "Root cause of a bug fix" check does not apply.
- A live forward entry or answerer entry keeps its file or directory past the bound: an answerer entry ends at its deadline (`answerer.go:340-347`), and a forward entry ends once creel settles or moves its original, so neither outlives the bound by more than those settles. Keeping a live question's file is also what the orch needs to answer it.
- The research report's body still says forward files are never pruned (`bug-hunt-sessions.md:87`): the body records the hunt's dated finding, and the preamble and index entry carry the outcome, as `PATTERN-research-preamble` requires.
