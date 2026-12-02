---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/cardfixer.go#earlierCommitList
    summary: the earlier-commit list is read through git on every card gate test call with a fixer configured, before the gate runs, so a passing call pays one git spawn per branch commit for a list only a red verdict uses
    fix: "In internal/gatecli/cardfixer.go, change the cardFixerKit field earlierCommits from a string to a func() string, and set it in newCardFixer to a closure that calls earlierCommitList(location), so the git read no longer runs when the kit is built. In internal/gatecli/detachfixer.go#cardFixerSpec, fill \"earlier_commits\" with kit.earlierCommits(). cardFixerSpec runs only from fixAndRerun, after a red verdict (detachfixer.go:122-125). In internal/gatecli/cardfixer_test.go, have the fixer rig's kit set earlierCommits to func() string { return earlierCommitsOfRig }. Keep earlierCommitList's warn-and-fallback path unchanged. Update the newCardFixer and cardFixerKit doc comments to say the list is read when the fixer is spawned."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/gatecli/cardfixer_test.go#TestRunWithFixer
    summary: "the RedCallIsFixedAndRerun want list adds \"## A guard's stale allowlist entry\", a new assertion on a stencil fragment's static heading, which the rubric's test economy rule names a finding"
    fix: "In internal/gatecli/cardfixer_test.go, TestRunWithFixer's RedCallIsFixedAndRerun case, remove \"## A guard's stale allowlist entry\" from the want slice. Keep earlierCommitsOfRig and the other wants. A missing include is already refused at render by stencilstore (internal/stencilstore/engineblock.go:116-117), and the shuttleparity producer renders the real card body."
  - id: F3
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/fabricengine/beamline.go#BeamLineCommits
    summary: BeamLineCommits and LineCommit still describe their contract as a beam pair's first-parent line, and the refusal names lym beam create, while the diff gives it a caller that runs it on any task pair
    fix: "In internal/fabricengine/beamline.go, reword the doc comments of LineCommit and BeamLineCommits, and the file header, to speak of a worktree pair's first-parent line beyond its parent branch, a beam pair among them. Reword the matching sentence in internal/fabricengine/doc.go:55 the same way. Leave the refusal text and its way forward unchanged: only a beam caller reaches it, since gatecli's caller hands off only for a pair whose origin record exists (internal/gatecli/run.go:590-600)."
---

The diff does what the board entry asks.
The card fixer's prompt now lists the task branch's commits beyond its parent branch, oldest first.
A shared fragment tells every cold fixer that changes code to update a stale allowlist entry, never to change product behaviour to satisfy a guard, and to name the choice when it cannot tell.
The fragment reaches all four code-changing cold fixer bodies (card, darn, Webster verify, Weaver verify).
The plan and discussion fixers edit no code and do not include it.
Every finding below is LOW or NIT.

### [LOW] Earlier-commit list is read on every card gate call, red or green

**Location:** `internal/gatecli/cardfixer.go#earlierCommitList`
**Issue:** `runWithFixer` builds the kit through `seams.cardFixer` before the gate runs (`internal/gatecli/detachfixer.go:112`), and the kit uses the list only after a red verdict (`detachfixer.go:122-125`).
`newCardFixer` now calls `earlierCommitList` while it builds the kit.
That call runs `ReadOrigin`, then `rev-parse`, `merge-base`, `rev-list` and `log`, then one `CommitDetail` per branch commit (`internal/fabricengine/beamline.go:74`).
So every passing card gate call with a fixer configured pays a git cost that grows with branch length, for a value it discards.

### [LOW] New assertion on a stencil fragment's static heading

**Location:** `internal/gatecli/cardfixer_test.go#TestRunWithFixer`
**Issue:** The want list now asserts that the prompt contains the fragment heading `## A guard's stale allowlist entry`.
That is static stencil prose, which the rubric's test economy rule names a finding.
The include itself needs no prose check: an include that does not resolve is refused at render.

### [NIT] BeamLineCommits doc still names a beam pair

**Location:** `internal/fabricengine/beamline.go#BeamLineCommits`
**Issue:** The function reads any pair's first-parent line, and the change summary says so, but its doc, `LineCommit`'s doc and `fabricengine/doc.go:55` still describe a beam pair's line.
The new `gatecli` caller makes that contract wider than the doc states.

## Rejected

- The `found` return of `ReadOrigin` is ignored in `earlierCommitList`: not a defect, since `handsOff` runs only with a slug that `originSlug` returns for a found record (`internal/gatecli/run.go:590-600`), and an empty parent branch would still fall back to the unread text.
- Fragment rule "change neither, leave the failure" against the fixers' other rules: no conflict found. The card and darn bodies already let a fixer leave a failure and name it in its reply, every body's clean-worktree rule holds when nothing is changed, and the re-run judging the fix is unchanged.
- `FillOptional` and the values `none` or the unread text: both are non-empty, so the required-marker check accepts them, and every producer that renders `gatefix-body-card` fills `earlier_commits`.
- `TestRenderEarlierCommits`: no existing test covers `renderEarlierCommits`, since the fixer rig injects a fixed list; its expected values are literals.
- `internal/gatecli/doc.go` naming the plan's cards and the task branch: the repository is lym itself, so those names are its own subject.
- `Root-Cause:` trailer on `2aa410577`: it names the missing earlier commits and the missing rule in the card fixer's prompt, which the diff adds.
- Change description's `two-way` door: the diff changes stencils and the card fixer's prompt, deletes no data, changes no record format or config meaning, and pushes nothing outward.
