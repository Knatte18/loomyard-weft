---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/tenting/missinglayer.go#StartThroughReplacement
    summary: The diff removes the replaced-binary restart (StartThroughReplacement, replacedBinaryStarts, the runCheck/runCheckOnce split and the gitexec startOnce wrapper), loomyard code the record's added entry rules out with 'go.mod and go.sum alone' and 'no loomyard code changes'; the bump does not force it.
    fix: "Leave the code in place and defer this finding to the run's parent, who rules with lym loom decision rule on one of two choices: rule the removal into scope as code the v0.11.0 bump leaves without a cause (commit ee1e3813 states the reason), or have it reverted, which restores StartThroughReplacement and replacedBinaryStarts in internal/tenting/missinglayer.go, the runCheck/runCheckOnce pair in internal/tenting/tenting.go with its package-doc line, and the StartThroughReplacement call in startOnce in internal/gitexec/runner.go."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-tent-git-writes.md:108
    summary: The background still says a refusal whose lym binary was replaced during the start is tried again because tenter cannot mount a replaced binary by its name; under tenter v0.11.0 the probe mounts /dev and /dev/null, and the diff removes the retry.
    fix: "Delete lines 108-109 of pattern/PATTERN-tent-git-writes.md (the sentence opening 'Only a refusal whose lym binary was replaced on disk during the start is tried again' and its continuation 'tenter cannot mount a replaced binary by its name, ...'). Should the parent's ruling on F1 revert the removal, delete only the clause after the colon on line 109, since v0.11.0's probe no longer mounts the binary in either case. Leave the Held-by list unchanged."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: internal/tenting/hostgit_test.go#TestHostGitStartRefusal
    summary: The new test calls only the refusal's error constructor, HostGitStartRefusal, with a hand-written cause; the test-economy rule says such a test does not reach the refusal, and the case neither broke before nor guards a critical break.
    fix: "Delete TestHostGitStartRefusal from internal/tenting/hostgit_test.go and the \"errors\" import the diff added for it (line 6; no other use in the file). The missing-layer refusal then goes untested, as the test-economy rule allows for a non-critical refusal no broad test reaches. Unverified: whether the parent wants that refusal pinned anyway; if so, F2's Held-by note changes to name this test instead."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/tenting/hostgit.go:164
    summary: The missing-layer refusal's way forward opens with running the same command again, advice that fit the replaced-binary race v0.11.0 removes; a missing layer now means the machine changed.
    fix: "In HostGitStartRefusal in internal/tenting/hostgit.go, replace 'way forward: run the same command again, and if it is refused again, make the machine enforce the layer as before; ' with 'way forward: make the machine enforce the layer as before; ', keeping the rest of the message. No test asserts the removed wording (grep of internal for the phrase)."
---

### [MEDIUM] Replaced-binary restart removed beyond the record's bump-only scope

**Location:** `internal/tenting/missinglayer.go#StartThroughReplacement`, with `internal/tenting/tenting.go:801` and `internal/gitexec/runner.go:189`

**Issue:** The record's added entry fixes scope at "the tenter module bump from v0.10.0 to v0.11.0 in go.mod and go.sum alone" with "no loomyard code changes", and the Goal says "loomyard only bumps the module".
The diff also deletes the restart workaround and its two call sites.
The removal is sound on its own terms: the tenter command runs inside the lym binary, so the bump reaches every start, and v0.11.0's probe no longer produces the refusal the restart caught.
But nothing forces it, since the code compiles and runs with the restart left in place, and no ruling licenses it.
Only the parent can settle that, so the finding is deferred to them.

### [MEDIUM] PATTERN background still describes the removed retry

**Location:** `pattern/PATTERN-tent-git-writes.md:108`

**Issue:** Lines 108-109 say a refusal whose binary was replaced during the start is tried again, because tenter cannot mount a replaced binary by its name.
v0.11.0's `runNamespacesProbe` mounts `/dev` and `/dev/null` (module cache diff of `cli/namespace_linux.go`), and the diff removes the retry, so both sentences are now false.
The lens also proposed adding `TestHostGitStartRefusal` to the Held-by list; that part is dropped in favour of F3.

### [LOW] Constructor-only test of the missing-layer refusal

**Location:** `internal/tenting/hostgit_test.go#TestHostGitStartRefusal`

**Issue:** The test feeds `HostGitStartRefusal` a literal line and checks the message and `errors.Is`.
The test-economy fragment says a test that calls only a refusal's error constructor does not reach the refusal, and that a case gets a test of its own only when it broke before or guards something critical.
The test does not reach `Confinement.Argv` or any start path, and since the cause is a hand-written literal it would not catch a change in tenter's real line either.
The broad test's old refusal assertion was dropped because the bump reverses that behaviour, which the record names as the proof, so that removal is not a loosened check.

### [LOW] Missing-layer way forward still advises a retry

**Location:** `internal/tenting/hostgit.go:164`

**Issue:** The retry advice covered the transient replaced-binary case.
Once v0.11.0 is in place, a missing-layer refusal comes from a machine that stopped enforcing a layer, and running the command again does not clear it.

## Rejected

- Adding `TestHostGitStartRefusal` to the PATTERN Held-by list (from the affected-set lens): this conflicts with F3, which removes the test.
- Merge-danger blast radius `tenting` missing `gitexec`: the gitexec change only affects starts through tenting's wrapper, so `tenting` covers what the diff can break.

## Focus departures

None. Each focus item was driven:
- go.mod and go.sum hold v0.11.0 with matching hashes, and nothing else changed.
- The flipped subtest exists at `internal/fabricengine/broadhostgit_linux_test.go:193` and asserts that a start from both an unlinked and a replaced binary returns nil.
- The removed code has no callers left (F1, F2).
- The new test does not exercise `Confinement.Argv` (F3).
- Commit ee1e3813 states its reason for leaving the go.mod-only scope but carries no ruling (F1).
- Commit 453c7fd carries a `Root-Cause:` trailer naming tenter v0.10.0's `/proc/self/exe` mount.
