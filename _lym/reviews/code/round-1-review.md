---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: internal/fabricengine/broadsync_test.go#TestSpawnDetachedPush_StartsNoPusherInsideATent
    summary: The new tier0 test sits in a file whose other test functions name tier1, which breaks PATTERN-test-speed's one-tier-per-file rule. `lym loom lint-tiers` fails on it.
    fix: "Move `TestSpawnDetachedPush_StartsNoPusherInsideATent` out of internal/fabricengine/broadsync_test.go into a new tier0 file, internal/fabricengine/spawn_test.go (package fabricengine_test), beside spawn.go, which holds `SpawnDetachedPush`. No spawn_test.go exists today. Give the new file a file-level comment naming what it pins. Move the imports the test uses with it: errors, path/filepath, testing, fabricengine, fabriclayout, tenting and tiergate. Keep the comment above the test that says why it is not parallel. In broadsync_test.go, drop the header line \"It covers the detached pusher's start, which forks no pusher inside a tent.\" and the `tenting` import. Then run `lym loom lint-tiers --base 6ee09880622104bda7cfb2b2cbec266ae4425a7f`, which must answer ok."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/tenting/tenting.go#PolicyFingerprint
    summary: When the config directory is a link to a directory, or holds one, every read fails with EISDIR, so the watch stops for good. The doc comment's claim that a link is read as the file it names hides this.
    fix: "In `PolicyFingerprint`, resolve configDir with `filepath.EvalSymlinks` before the walk. Keep an `fs.ErrNotExist` from that call as the empty digest the missing-directory case answers today, and walk the resolved path. Compute `rel` against the resolved root so the digest stays the same. Inside the walk, for an entry whose `entry.Type()&fs.ModeSymlink != 0`, call `os.Stat`; when it names a directory, fail with an error that names the link. Then change the doc comment's last sentence to say a link to the config directory is followed, a link to a file is read as that file, and a link to a directory inside the policy fails the read. Add a row to `TestPolicyFingerprint` where the config directory is a link to a directory of `base`; its digest equals `want`."
  - id: F3
    severity: LOW
    class: decision
    origin: lens:code-correctness
    location: internal/dobbyengine/tenterpolicy.go#watchTenterPolicy
    summary: The first read records a baseline with no post, so a change from before the baseline is never told. That covers a pull before this build first ran, the tenting switch turned on over an unapproved policy, and a state record that stopped decoding and was rewritten fresh. The next launch still refuses.
    fix: "Two choices for the run's parent. (a) Accept the gap: the first read on a machine sets the baseline, and a change made before it shows only at the next launch's refusal. Then add one sentence saying so to the doc comment of `watchTenterPolicy` and to the tenter policy watch section of internal/dobbyengine/doc.go. (b) Post the change line on the first read too, once per machine: drop the `if seen != \"\"` guard, and flip the `TheFirstReadRecordsWithoutAPost` row of `TestWatchTenterPolicy` to `wantPosted: true`. A fresh machine whose operator already approved then gets one notice it does not need."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/beamcli/dobbyprime.go#hubTenterPolicy
    summary: The change line and the doc lines say the policy changed by a pull and that tenter refuses the next launch until approval. The watch posts on any content change, so it also posts after the operator's own approved edit and after a revert to approved content, and in those cases the claim is false.
    fix: "In `hubTenterPolicy`'s `ChangeLine`, replace `and %s refuses the next launch or restart until it is approved` with `and unless this content is already approved on this machine, %s refuses the next launch or restart`, keeping the format arguments as they are. In internal/beamcli/doc.go, replace `Once a pull changed the policy, it tells the orch the operator's approval.` with `Once the policy's content changed, it tells the orch the operator's approval.` In internal/dobbyengine/tenterpolicy.go's file comment, replace `for each change of the policy that a pull brought in` with `for each change of the policy's content`."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:991
    summary: The overview's lists of prime-only dobby duties (line 306 and the beam section at lines 990-991) leave out the new tenter policy watch. Its shuttle.tenting paragraph (lines 756-760) still gives a refused launch as the only way a changed policy shows.
    fix: "In docs/overview.md, after line 991 (`The prime's dobby also trims the build cache ...`), add a line: `While shuttle.tenting is on, the prime's dobby also reads the content of the Bolt checkout's _tenter/ policy at most once a minute and tells the orch the tenter approve line once for each change it sees.` In the internal/dobbyengine/ tree entry at line 306, extend `the prime's also starts and concludes the intake agent and trims the hub scoper's build cache` with `, and tells the orch when the hub's tenter policy changes`. At line 760, after the refused-launch clause, add that the prime's dobby also tells the orch when the policy's content changes."
---

### [BLOCKING] A tier0 test in a tier1 file

**Location:** `internal/fabricengine/broadsync_test.go`, `TestSpawnDetachedPush_StartsNoPusherInsideATent`

**Issue:** The new test opens with `tiergate.Require(t, 0)`, but the file's other three test functions open with `tiergate.Require(t, 1)`.
PATTERN-test-speed says the functions of one test file name one tier, and the constraints make that a BLOCKING violation.
`lym loom lint-tiers --base 6ee0988…` fails over the range and names this file ("its test functions name tier0 and tier1").
The tier lint is mechanical, but the gate that ran on this tree did not stop it: the card gate runs that lint, and this run has no cards.
Without a fix, `cmd/lym/tiertags_test.go` would catch it only at Parent-Align or Finalize.
The constraint wins over the rubric's rule against flagging what a gate already checks, so the finding is raised.

### [MEDIUM] A linked config directory breaks the policy digest for good

**Location:** `internal/tenting/tenting.go`, `PolicyFingerprint`

**Issue:** `filepath.WalkDir` reads the root with `Lstat` and follows no links.
A `_tenter` that is a link to a directory reaches the callback as a non-directory, and `os.ReadFile` on it fails with EISDIR; a link to a directory inside the policy fails the same way.
Each read then fails, and the watch logs only a step-failure episode, so it never tells the orch about any change.
The doc comment says "a link is read as the file it names", which is true only for a link to a file.

### [LOW] No notice for a change made before the first digest

**Location:** `internal/dobbyengine/tenterpolicy.go`, `watchTenterPolicy`

**Issue:** With no digest recorded, the watch records the current one and posts nothing.
That misses a change pulled before this build's first tick on a machine, and the tenting switch turned on over a policy never approved.
It also misses a change after a state record that stopped decoding: the tick's own `UpdateState` (`state.go:255-260`) rewrites such a record fresh, and the next read starts from nothing.
In each case the next launch is refused, and the orch was never told an approval is due.
Whether to post on the first read is a trade-off the decision record does not settle: posting avoids the miss, but sends one unneeded notice on a machine whose operator already approved.
That choice is the parent's to make.

### [LOW] The change line can say a launch will be refused when it will not

**Location:** `internal/beamcli/dobbyprime.go`, `hubTenterPolicy`

**Issue:** The decision asks for a content comparison, so any change of `_tenter/` posts, an operator's own edit included.
After the operator edits and approves the policy on this machine, or reverts it to the approved content, the line still says tenter refuses the next launch until approval, and the `beamcli` doc and the `tenterpolicy.go` header still say a pull made the change.
The posting is what the decision asks for; the wording claims more than the watch knows.

### [LOW] The overview leaves out the new prime dobby duty

**Location:** `docs/overview.md:991`

**Issue:** The overview lists what only the prime's dobby does, at line 306 and at lines 990-991, and the watch is in neither list.
Its tenting paragraph (lines 756-760) names only the refused launch.
The package docs this diff changed describe the watch; the overview does not, so the two disagree.

## Rejected

- Posted but not recorded (code-correctness F2): a persistent `UpdateState` failure stops the whole tick at its first `UpdateState` (`loop.go:852-873`), before the watch runs. Only a one-off failure between the post and the record can repeat the line, and only once.
- The watch skipped by a tick's early returns (code-correctness F5): it sits beside `trimBuildCache`, after the same returns. A step that fails on every tick stops most of the dobby, and that is logged. Running the watch earlier does not fix that larger fault.
- A read in the middle of a pull recording an in-between digest (part of code-correctness F6): a pull's checkout writes the tree in one git process, and a one-minute read can catch at most one in-between state, posting one extra line. That is no defect against "once per change".
- The code-scope lens raised no finding; every change traces to the decision or is forced by one.

## Focus departures

None. Each focus entry was driven:
- Decision coverage: complete (code-scope).
- `tick`, Notice and its failure reporting: correct. A nil Notice cannot happen on the prime, whose wiring always sets it.
- Once per change: F3 and the rejected items above.
- Baseline: F3 and F4.
- `PolicyFingerprint`: F2.
- `hubTenterPolicy` agreement: the switch read, the directory and `ApproveLine` match `checkTenterStart`. The claims are F4.
- Documentation reach: F5.
