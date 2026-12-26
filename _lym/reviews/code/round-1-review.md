---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/quarrycli/move.go:55
    summary: "The move help does not say how to spell a scratch destination in a worktree anchored at a subdirectory, where `.scratch/x.go` creates a plain, unexcluded directory at the worktree root."
    fix: "In the Long text of `newMoveCmd` in internal/quarrycli/move.go, extend the sentence `A destination under the worktree's .scratch link takes a block you want out of the code.` so that it says the path is still repository-relative, for example: `Name it from the repository root too: sub/.scratch/x.go when the worktree is anchored at sub.` Keep the Long text under the 2000-byte cap `maxLongBytes` in cmd/lym/clitree_test.go; it is about 1400 bytes now. Change no code and add no test."
  - id: F2
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/quarrycli/move.go:233
    summary: "For a scratch destination that is a link to a missing file, the refusal prints the name inside the scratch directory, without its `.scratch/` prefix."
    fix: "In `replaceFile` in internal/quarrycli/move.go, print `filepath.Join(dir.Name(), name)` in place of `name` in the error `%s is a link to a missing file; name the file itself`. `dir.Name()` is the path the root was opened with, so the message then holds the full path for both the worktree and the scratch directory. Add no test."
---

The diff makes the change the goal asks for, by its first alternative: a destination under the worktree's `.scratch` link is accepted.
`lym gate test ./internal/quarrycli` passed at tier0 on this tree, 38 of 38, the new row included.
I drove no anchored hub; F1 rests on reading the code.

Verdicts on the focus entries:

- **Which destinations escape the worktree root:** only those whose cleaned path is at or below the anchor's `.scratch`, and only when it is a link.
  They are confined to the link's target by an `os.Root` of its own, so a link inside scratch that leads out of it is refused.
  Every other destination still goes through the worktree's root. No defect.
- **Steps that touch the destination:** the read, the directory creation, both same-file checks and the write all use the chosen directory and name.
  The answer's `to` keeps the caller's spelling. No defect beyond F2.
- **Anchoring:** the link is resolved at the anchor in a hub and at the working directory outside one, which matches how destinations are resolved. The wording gap is F1.
- **`ScratchLinkPath` callers and imports:** both callers are updated, and no import rule read this round bars `quarrycli` from `fabricengine` or `fslink`.
- **Tests:** the new row covers the refusal the issue reports, since the old code opened that destination through the worktree's root.
  The remaining edges are neither critical nor broken before, so the test-economy rule asks for no more rows.

### [LOW] The help leaves out the anchored spelling of a scratch destination

**Location:** `internal/quarrycli/move.go:55`

**Issue:** Destinations are relative to the worktree root (`internal/quarrycli/cli.go:72`), while the link sits at the anchor (`cli.go:73`).
The shipped edit directive tells agents to keep scratch files under `.scratch/` in the working directory and sends them to this help for the argument forms.
In a worktree anchored at `sub`, an agent that types `.scratch/x.go` therefore names a path outside the link.
`openDestinationDir` falls back to the worktree root, and `MkdirAll` creates a plain `.scratch/` there.
The exclude line covers only `/<anchor>/.scratch` (`docs/overview.md:236`), so the file can be committed by mistake, the harm the issue describes.

### [NIT] A refusal names a scratch file without its prefix

**Location:** `internal/quarrycli/move.go:233`

**Issue:** `openDestinationDir` returns the name relative to the scratch directory (`move.go:194`), and `replaceFile` prints that name.
A destination `.scratch/notes/l.go` that links to a missing file is refused as `notes/l.go`, which reads as a path in the repository.
Nothing is written, so only the message is wrong.

## Rejected

- Handler: a destination spelled `/.scratch/x.go` is accepted, since `filepath.Join` places it under the worktree root, although the code-correctness report says absolute paths are refused.
  The write stays confined to the scratch directory, and a real absolute path is still refused, so nothing is harmed.
- Handler: no test covers an anchored worktree, as the change description says.
  The case neither broke before nor risks lost data, so the test-economy rule does not admit a finding for it.
