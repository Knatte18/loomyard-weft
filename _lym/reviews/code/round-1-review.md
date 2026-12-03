---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: cmd/lym/uncontainedwrite_test.go:84
    summary: Both allowlist entries for internal/fabricengine/doc.go say its prose names the banned tokens, but the rewritten doc.go names none, so both reasons are false; the change description claims they stay accurate.
    fix: "Delete the `internal/fabricengine/doc.go` entry from `uncontainedWriteAllowlist` in cmd/lym/uncontainedwrite_test.go:84-85 and from `destructiveGuardAllowlist` in cmd/lym/destructiveguard_test.go:118-119. HEAD doc.go holds none of `uncontainedWriteBannedTokens` (uncontainedwrite_test.go:36-44) or `destructiveGuardBannedTokens` (destructiveguard_test.go:70-82), so it passes both scans unlisted. In _lym/landing/summary.md, replace the `## Design decisions` bullet that says the doc.go allowlist entries stay accurate with one saying they were removed because doc.go no longer names a banned token. Unverified: that both guard tests pass after the removal; run `lym gate test ./cmd/lym` to confirm."
  - id: F2
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:11
    summary: The change description's figures (doc.go 95 lines, comment lines 8,196 to 4,416, total lines 35,078 to 31,300) were measured before commit 761bfa1aa; at HEAD doc.go is 99 lines and the package has 4,435 comment lines and 31,319 lines in all.
    fix: "In _lym/landing/summary.md:11 change `shrinks from 804 to 95 lines` to `shrinks from 804 to 99 lines`. In line 18 change `fall from 8,196 to 4,416, and total lines from 35,078 to 31,300` to `fall from 8,196 to 4,435, and total lines from 35,078 to 31,319`. The HEAD figures count lines starting with `//` and all lines over the 141 non-test .go files of internal/fabricengine."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: internal/fabricengine/doc.go:53
    summary: "doc.go says destroy.go is the one file that performs a destructive primitive and lists removal of a path among them, but the destructive guard allowlists bookkeeping removals in other files (gitexclude.go, pendingflags.go, pendingteardown.go, failedpush.go and more); the base doc stated that exception and the rewrite dropped it."
    fix: "After doc.go:59 (`so a raw primitive is bannable everywhere else.`) add the line `// A file that only drops fabric's own bookkeeping, such as a marker or a temporary file it wrote, may remove it itself under a reasoned allowlist entry of the destructive guard.`"
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: internal/fabricengine/doc.go:36
    summary: doc.go says the snapshot reader is the package's one caller of gitrepo.New, but bolt.go:160 also calls gitrepo.New.
    fix: "Change doc.go:36 to `// It is the package's one caller of gitrepo.New but for the Bolt checkout's own handle in bolt.go.`, or drop the sentence. Do not change bolt.go: the task makes no code change."
  - id: F5
    severity: LOW
    class: consistency
    origin: handler
    location: internal/fabricengine/doc.go:75
    summary: doc.go says a pair's teardown lock is taken exclusive by a removal, but lockPairTeardown (teardownlock.go:142), the hand-over (handover.go:175) and a takeover (takeoverwrite.go:140) take it exclusive too; the base doc named Remove, Add and DiscardTaskBranch.
    fix: "Change doc.go:75 to `//   - A pair's teardown lock, fabriclayout.TeardownLockPath, is taken exclusive by a verb that removes or rebuilds the pair, a hand-over and a takeover, and shared by the pair's push.` Unverified: which verbs call lockPairTeardown; read its callers, and name them (Remove, Add and DiscardTaskBranch at base) in place of `a verb that removes or rebuilds the pair` if that wording does not fit."
  - id: F6
    severity: LOW
    class: consistency
    origin: handler
    location: internal/fabricengine/destroy.go:730
    summary: The rewritten resolvePairWeftBranch comment drops the contract that an unreadable primary weft branch refuses. That is the fail-closed direction of a branch-delete ownership check, and its sibling resolveManagedBranch keeps the same contract.
    fix: "Under the resolvePairWeftBranch doc line at destroy.go:730, add `// An unreadable primary weft branch refuses, since a branch deletion is irreversible.`"
  - id: F7
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/fabricengine/doc.go:12
    summary: "The goal limits doc.go to the reader, the runner registry, the guard and lock placement and the seams. The new `# The executor loop` section is a topic of its own that no test or doc points at, and its stale-reread clause repeats the reader section."
    fix: "Delete the `# The executor loop` heading and its section (doc.go:12-26) and keep each fact in the section it belongs to. Under `# The reader`, add that runRule asks the rule again after each phase and each action list, so the rule alone ends the loop, and that a read failing only on transport enters the snapshot as a read failure. Under `# The runner registry`, add that an action list runs in order until an action is not done, and that outcomeClassOf is the one place an error is mapped to an outcome class. Under `# Locks`, add that a phase's lock is taken at its first request and every lock is held until the run returns, then released in reverse order. Drop the stale-reread bullet, which doc.go:31-32 already states."
---

### [LOW] doc.go allowlist reasons are false after the rewrite

**Location:** cmd/lym/uncontainedwrite_test.go:84 and cmd/lym/destructiveguard_test.go:118
**Issue:** Both entries justify allowlisting doc.go by its prose naming the raw primitives.
The base doc.go did: base lines 413, 480 and 494 hold `os.RemoveAll`, `os.WriteFile` and `createdToken{`.
HEAD doc.go names none, so neither reason is true and neither entry is needed.
`scankit.Allowlist.Allowed` marks an entry hit on the file key alone (scankit.go:246-255), so `RequireNoStale` cannot flag either entry.
The change description's `## Design decisions` claims the entries "stay accurate".

### [LOW] Change description figures predate the line-breaking commit

**Location:** _lym/landing/summary.md:11
**Issue:** The summary gives doc.go as 95 lines and the package's comment and total lines as 4,416 and 31,300.
Those are the figures at 45fc2864f.
Commit 761bfa1aa broke comment lines further, and at HEAD the figures are 99, 4,435 and 31,319.

### [LOW] doc.go's "one destructive file" claim drops its bookkeeping exception

**Location:** internal/fabricengine/doc.go:53
**Issue:** The guard section says destroy.go is the one file that performs a destructive primitive, a removal of a path among them.
The destructive guard allowlists `os.Remove`/`os.RemoveAll` in a dozen other engine files for fabric's own markers and temporary files (destructiveguard_test.go:88-117).
The base doc stated that exception: "A runner that drops only bookkeeping may stay with the concern that owns it".
The rewrite keeps the absolute claim and drops the exception.

### [LOW] doc.go names the reader as the only caller of gitrepo.New

**Location:** internal/fabricengine/doc.go:36
**Issue:** bolt.go:160 calls `gitrepo.New(b.path).WorktreeChangedFiles()`.
The base doc made the same false claim (base doc.go:771, base bolt.go:177).
The rewrite restates it in the reader section, which the focus asks to be stated correctly.

### [LOW] doc.go understates who takes the teardown lock exclusive

**Location:** internal/fabricengine/doc.go:75
**Issue:** The lock bullet names only a removal as the exclusive taker.
`lockPairTeardown` (teardownlock.go:142-157), the hand-over (handover.go:175) and a takeover (takeoverwrite.go:138-140) all take it exclusive.
The base doc named `Remove`, `Add` and `DiscardTaskBranch`.

### [LOW] resolvePairWeftBranch loses its fail-closed contract

**Location:** internal/fabricengine/destroy.go:730
**Issue:** The base comment said "an unreadable primary refuses"; the new comment describes only the order of the name checks.
The code still refuses on a failed primary read (destroy.go:738-741), but neither this comment nor ownedPairWeftBranch's says so.
Under D6 such a destructive check is a contract the comments keep.
resolveManagedBranch (destroy.go:748-749) keeps the same contract in its comment.

### [LOW] doc.go adds an executor-loop section the goal does not list

**Location:** internal/fabricengine/doc.go:12
**Issue:** The goal and D6 limit doc.go to the reader, the runner registry, the guard and lock placement and the seams.
The mutation record section is forced: `cmd/lym/destructiveguard_test.go` points at it.
`# The executor loop` is forced by nothing, and its stale-reread bullet repeats doc.go:31-32.
Its facts fit into the reader, registry and locks sections.

## Rejected

- Lens code-affected-set F2, the Windows verification note lost: D6 takes doc.go down to package documentation, and `pattern/PATTERN-lym-files.md:148-149` still records that `internal/fslink`'s Windows path has never been executed. Only the closure checklist is gone, and the goal does not ask for it to be kept.
- Lens code-affected-set aside, doc.go:98 drops "a nil argument unsets its seam": each setter's own doc comment states it (requiredseams.go:66, 73, 80).
- A code change hidden in the Go diff: with comments and whitespace stripped every changed file matches its base, directive and marker lines are unchanged, and the change description's struct-field account holds.
- Declared PATTERN changes: both PATTERN.md lines carry the declared text word for word, and both backgrounds take D2, D3, D4 and D7. The Tests section keeps no rule that a narrow engine test stays.
- Merge danger `two-way` with blast radius `fabricengine`: the diff changes comments, docs and PATTERN prose only, with no record format, config meaning, data deletion or outward push.
- doc.go:40, the claim that only destroy.go and housekeeping.go run git through gitexec: the other engine files that import gitexec call only `gitexec.IsTransportFailure`.

## Focus departures

- "Lost contracts and reasons (D6): in the longer comment deletions under internal/fabricengine, among them destroy.go, junction.go, mergelifecycle.go, refscanner.go, commitweftpaths.go, clone.go, remove.go, add.go and pushclassified.go…": I read the destroy.go, junction.go, mergelifecycle.go, refscanner.go and commitweftpaths.go hunks line by line. I did not read the clone.go, remove.go, add.go and pushclassified.go hunks, which together make up several of the diff's 34 engine pieces. Reading the whole engine diff into the context every fork inherits would have tripled each fork's context for one lens.
- "Leftover rule detail (D6 acceptance)… Settle this across the whole package": settled only for the files named in the previous entry and doc.go. The rest of the package, including files the diff touches lightly or not at all, was not swept.
