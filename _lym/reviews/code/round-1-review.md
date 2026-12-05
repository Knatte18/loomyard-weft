---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/weaver/weaver-template-batch.md:88
    summary: "The on-demand `Uses:` read (\"only when an edit needs it\") sends the implementer back to read between edits of one card, which the shipped round-of-edits instruction the same session gets forbids (read everything the round needs in one message; never spread an edit, a read and another edit over turns)."
    fix: "In contracts/stencils/weaver/weaver-template-batch.md:88 and contracts/stencils/webster/webster-body-implementer.md:63, replace the `Uses:` sentence with one that keeps the bound but moves the read into the up-front message, for example: \"Of a `Uses:` entry, read in that same message only the spans the card's edits need, never the whole file it lies in, and decide which before the card's first edit.\" In contracts/stencils/webster/webster-body-implementer.md:8, change \"what it only uses when an edit needs it\" to \"of what it only uses, the spans its edits need\". In _lym/landing/summary.md, change the matching bullet (\"A `Uses:` entry is read only when an edit needs it ...\") to the same wording. Keep the Weaver label spelled `**Uses:**` and the Webster one `Uses:`. This sentence is also F3's site: make both edits as one rewrite."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/fslink/linkcalls_enforcement_test.go:29
    summary: "Commit 117927ce1 adds `account-dir-trials/` allowlist entries the board entry does not ask for; main already carries both, and the fslink entry's `Why` differs from main's, so `git merge-tree main HEAD` reports a content conflict in this file. Neither the commit message (subject only) nor _lym/landing/summary.md names the change."
    fix: "Replace the branch's line at internal/fslink/linkcalls_enforcement_test.go:29 with main's line byte for byte, Why included: {Key: \"docs/research/platform/account-dir-trials/\", Why: \"the account-directory trials are //go:build ignore binaries built only by their run.sh; they link a stand-in config directory's files to measure Landlock grants and a Claude Code session over linked files, and make no lym link\"}, (read from `git show main:internal/fslink/linkcalls_enforcement_test.go`, line 29). Leave internal/lymcwd/enforcement_test.go as it is: its entry already matches main's text. Add one line to _lym/landing/summary.md, outside `## Merge danger`, saying the branch carries the guard allowlist entries for the account-directory trial binaries its base brought in, the same entries the parent branch carries."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: contracts/stencils/weaver/weaver-template-batch.md:86
    summary: The bound names neither the read of a package target's files nor of a file or package `Uses:` entry in a way an implementer can follow before its first edit; it cannot know which package files its change touches without looking, and a `Uses:` file entry has no enclosing file to stop short of.
    fix: "In contracts/stencils/weaver/weaver-template-batch.md:86 and contracts/stencils/webster/webster-body-implementer.md:61, change \"and of a package target the files your change touches\" to \"and of a package target the files the card's text says it changes, found by listing the package's directory before that read when the card names none\". In the `Uses:` sentence F1 rewrites (weaver :88, webster :63), say that a `Uses:` member is read as its span and a `Uses:` file or package entry only as the spans the edits need from it. The plan spec lets `Uses:` take the target bullet shape (contracts/specs/loom-plan-spec.md:96)."
---

### [MEDIUM] On-demand `Uses:` reads contradict the one-read-message round rule

**Location:** `contracts/stencils/weaver/weaver-template-batch.md:88`, `contracts/stencils/webster/webster-body-implementer.md:8` and `:63`

**Issue:** Both stencils now say to read a `Uses:` entry "only when an edit needs it".
The Webster header frames it the same way: "what it only uses when an edit needs it".
Read literally, the implementer edits, finds it needs a `Uses:` span, reads it, and edits again.
The standing instruction lym ships to the same session (`internal/heddleengine/shipped.json:13`) counts a card as a round.
It says to read everything the round needs in one message and never to spread an edit, a read and another edit over turns.
The span bound is what the board entry asks for; the timing is what conflicts.
Moving the `Uses:` spans into the card's one up-front read keeps the bound and removes the conflict.

### [MEDIUM] Out-of-scope allowlist commit conflicts with main

**Location:** `internal/fslink/linkcalls_enforcement_test.go:29`

**Issue:** The board entry asks only for the read bound in two stencils.
Commit `117927ce1` also adds `account-dir-trials/` entries to the fslink and lymcwd guard allowlists.
They fix a guard break the merge base `07a2b723b` brought in, which the branch's gate needed.
Main fixed the same break in `3229d5a47`.
The lymcwd entry matches main's text and merges cleanly.
The fslink entry's `Why` differs, and `git merge-tree --write-tree main HEAD` reports `CONFLICT (content)` in this file.
The commit carries no body, and the change description does not mention it.

### [LOW] Package targets and file-shaped `Uses:` entries have no followable read

**Location:** `contracts/stencils/weaver/weaver-template-batch.md:86`, `contracts/stencils/webster/webster-body-implementer.md:61`

**Issue:** "Of a package target the files your change touches" names files the implementer cannot know before it has looked at the package, and the step gives no way to find them.
"Only the span the edit needs, never the whole file it lies in" assumes a `Uses:` entry is a member.
`contracts/specs/loom-plan-spec.md:96` lets `Uses:` take the target bullet shape, so it can name a file or a package.

## Focus verdicts

- Both stencils carry the bound in the same terms: member span, file whole, a package's touched files, no read for a nonexistent `Create` target, `Uses:` as spans. No other line in either stencil still asks to read every target and `Uses:` file. Weaver line 59 already says to read code per card.
- The journal `Reads:` starting span, the single-message read and the no-re-read-after-a-rename-tool rule survive in both stencils. The Webster no-slices rule is kept at line 64. Weaver never carried those rules in step 2, so it drops none.
  Webster's old "a file whole when you need most of it, otherwise every span" is replaced by "each file target whole", which the board entry's own idea names ("the files the card changes in full"). Not a defect.
- "Bounded as step 2 says" resolves to Webster's step 2, which holds the read rule. A card's code read happens before that card's first edit, and the header's "before you edit anything" now covers only the card files. The two agree.
- Label spellings match each stencil's own convention: `**Create:**`/`**Uses:**` in Weaver, `Create`/`Uses:` in Webster. The package and `Uses:` shape gaps are F3.
- `docs/research/platform/account-dir-trials/` exists and holds `session/main.go` and `grants/main.go`, both `//go:build ignore`, calling `os.Getwd` and `os.Symlink`. Both `Why` texts are true: scankit scans `.go` files only, so `run.sh`'s `--show-toplevel` is out of the lymcwd scan. The scope and conflict question is F2.
- The second commit's message explains nothing about the out-of-scope change (F2). The first commit's message matches the diff.

## Rejected

- None of the lens findings was rejected. The code-tests lens reported no findings: the stencil prose is exempt, and both allowlist rows are pinned by their guard tests' scan and stale-entry checks.
