---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: "lens:code-scope"
    location: internal/fabriccore/teardownjob.go:125
    summary: "The archive tag way forward opens with a raw git push that only the orch may run, although the lym re-run named right after it pushes that same tag."
    fix: "In `internal/fabriccore/teardownjob.go`, name the re-run first and the raw push only as the fallback. Replace `(*ArchiveTagPush).before` with a method that puts the hand push after the re-run, giving for example: run `lym fabric remove pair --remote` again, which also pushes the archive tag when origin lacks it; when origin still lacks the tag after that, push it with `git -C ... push ...` followed by `fabriclayout.RawPushOwner`. Use it at both call sites in `FailedTeardownSteps` and in the loop of `PendingWayForward`, where each non-nil push then adds its fallback in order and a nil push still adds nothing. Rewrite the doc comments of the method, `FailedTeardownSteps` and `PendingWayForward`, which say the hand push comes before the re-run. Update the `RecordsArchive` and `TaskArchiveOfADiscard` rows of `TestFailedTeardownSteps`, and the line of `tools/sandbox/SANDBOX-FABRIC-SUITE.md` that says the way forward must name the `git push` of the archive tag and then `lym fabric remove <slug> --remote`. Keep the fallback for every job kind. Unverified: that the re-run reaches the tag in every case, such as a cleanup job whose branch is gone from origin, or a done entry whose branch still stands there."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: "lens:code-scope"
    location: internal/fabricengine/remoteleftover.go:54
    summary: "The leftover task branch text names only a raw delete once the work is landed, although `lym fabric cleanup --apply --remote` deletes landed task branches on origin."
    fix: "In the default case of `(*ErrRemoteLeftover).Error` in `internal/fabricengine/remoteleftover.go`, name the verb first: once its work is landed, run `lym fabric cleanup --apply --remote` from the prime, which deletes every landed leftover task branch on origin. Then give the raw `git push origin --delete` with `fabriclayout.RawPushOwner` as the step for a landed branch that sweep keeps, and keep the different slug as the last choice. The fallback is needed because `remoteWarpKeptReason` in `internal/fabriccore/remotewarp.go` keeps a branch with no records branch or archive tag on origin, one with an open pull request, and one not landed on the default branch. Leave the records branch case above it as it is."
  - id: F3
    severity: MEDIUM
    class: design
    origin: "lens:code-affected-set"
    location: contracts/orchrole/orch-role.md:355
    summary: "The new clause sends the push of the prime's code branch to the orch, whose own role text forbids it to push code in the prime worktree."
    fix: "In `contracts/orchrole/orch-role.md`, under `## Working rules`, add one sentence to the bullet that opens `Never edit, commit or push code or docs in the prime worktree`: a `git push` that a lym refusal or notice names as the orch's step is the exception, run exactly as the text gives it. Leave the rest of the bullet unchanged. Unverified: whether a test in `internal/orchengine` pins this bullet's wording or the size of the role text; `prompt_test.go` there was not read."
  - id: F4
    severity: LOW
    class: consistency
    origin: "lens:code-affected-set"
    location: pattern/PATTERN-refusal-way-forward.md:44
    summary: "The new bullet allows the raw push in a fabric or batten way forward only, but the diff also puts it in runpusher's refusals, and loom's landing halt prints it."
    fix: "In `pattern/PATTERN-refusal-way-forward.md`, change the first sentence of the new bullet to cover a fabric, batten or runpusher way forward, and add one sentence saying that a module which passes such a text on, as loom's landing halt does, keeps the clause with it. Keep the two sentences on `fabriclayout.RawPushOwner` and on review discipline."
  - id: F5
    severity: LOW
    class: consistency
    origin: "lens:code-affected-set"
    location: contracts/specs/refusal-spec.md:15
    summary: "The refusal spec still says a way forward never names a command the agents' settings deny, which the new pattern bullet now allows for a raw git push."
    fix: "In `contracts/specs/refusal-spec.md`, after the sentence that opens `A way forward never names a command the agents' settings deny` and its `lym weaver reset` example, add one sentence: the one exception is a raw push that no lym verb does, which carries the owner clause `PATTERN-refusal-way-forward` describes. Do not spell the command as `git push` there, since the scan in `cmd/lym/norecoverydeny_test.go` reads `contracts/specs` and fails on that form."
  - id: F6
    severity: NIT
    class: consistency
    origin: "lens:code-correctness"
    location: internal/fabricengine/destroy.go:683
    summary: "The owner clause follows an undelimited command, so it is unclear where the git push command ends."
    fix: "In `checkUnlandedRemoteTip` in `internal/fabricengine/destroy.go`, put the command in backticks: change `delete it by hand with: git push %s --delete %s%s` to the same text with a backtick before `git` and one after the second `%s`, so that `fabriclayout.RawPushOwner` follows the closing backtick. The format string is a double-quoted Go literal, so backticks need no escape."
---

The diff does what the board entry asks for most of the listed texts, and the guard is untouched.
Two texts name a raw push where a lym verb already does the step, and three documents need to match the new clause.
Nothing found is BLOCKING.

The tier0 tests of `internal/fabriccore`, `internal/fabriclayout`, `internal/battencli`, `internal/runpusher` and `cmd/lym` pass on this tree.
`internal/fabricengine` was built and vetted, and its tests were not run.

### [MEDIUM] The archive tag text puts a raw push before the verb that does it

**Location:** `internal/fabriccore/teardownjob.go:125`

**Issue:** The board entry asks for a lym verb wherever one does the step.
After a failed teardown the text tells the reader to push the archive tag by hand, as the orch's step, and then to run `lym fabric remove <slug> --remote` again.
That re-run pushes the slug's local archive tags that origin lacks before it deletes anything (`OwedTagPushes` and `TeardownChild` in `internal/fabriccore/teardownchild.go`).
`SettleGonePair` does the same for a pair that is gone locally and on origin.
The help of `lym fabric remove` says so too.
A guarded session is therefore stopped at a step it does not need.

### [MEDIUM] The leftover task branch text leaves out the cleanup verb

**Location:** `internal/fabricengine/remoteleftover.go:54`

**Issue:** The text tells the reader to delete the origin branch with a raw push "once its work is landed".
`lym fabric cleanup --apply --remote` deletes landed, fabric-managed task branches on origin (`RemoteWarpDelete` in `internal/fabriccore/remotewarp.go`).
Commit `cba53f339`, which added the guard, made the same swap in the shed driver guide.
The sweep keeps some landed branches, so the raw command is still needed as a fallback.

### [MEDIUM] The orch is sent a push its role text forbids

**Location:** `contracts/orchrole/orch-role.md:355`

**Issue:** `PushStep` now says that `git push` in the prime is the orch's or the operator's step, and that other sessions ask the orch to run it.
The orch's working rules say "Never edit, commit or push code or docs in the prime worktree".
An orch that is asked has two instructions that conflict, so the way forward can stop there.
The board entry names the orch as an owner of such a step, so the role text is what has to give.

### [LOW] The pattern bullet does not cover every module that shows the text

**Location:** `pattern/PATTERN-refusal-way-forward.md:44`

**Issue:** The bullet speaks of "A fabric or batten way forward".
The same diff gives `internal/runpusher` the clause, and loom's landing halt prints the fabric text through `parentFailedPushWayForward` in `internal/loomcli/landingparentpush.go`.
Loom is one of the modules the entry binds, and the section above the bullet says a denied step gets a lym verb.
This is no BLOCKING violation by the diff: loom printed the raw command before it, and the board entry asks for the owner clause where no verb exists.
The rule text only has to say so.

### [LOW] The refusal spec contradicts the new exception

**Location:** `contracts/specs/refusal-spec.md:15`

**Issue:** The spec says "A way forward never names a command the agents' settings deny" and points to `PATTERN-refusal-way-forward` for the list.
That file now allows a denied `git push` with an owner clause.

### [NIT] The delete command in the unlanded branch refusal has no delimiters

**Location:** `internal/fabricengine/destroy.go:683`

**Issue:** The command used to end the sentence.
Now a parenthesis follows it directly, and every other changed text puts its command in backticks or quotes.

## Focus answers

- **Verb or owner clause.**
  The prime's code branch, a rewound branch, the seed refs, the plain archive tags, the records leftovers and an unlanded branch have no verb that does the same step in general, so the clause is right there.
  The archive tag push and the landed leftover task branch have one (F1, F2).
- **Texts outside the diff.**
  No other production text names a raw push command to a guarded session; see the two rejected items on `finalize_dirtyparent.go` and `cloneflow.go`.
- **The clause against the guard.**
  It is right for every session but one kind, which is rejected below as harmless.
- **The rendered strings.**
  All parse, and the clause sits after the command or its directory.
  Only `destroy.go` lacks delimiters (F6).
- **The pattern bullet.**
  It is too narrow (F4), and the spec beside it contradicts it (F5).
- **Tests.**
  The changed texts in `destroy.go`, `remoteleftover.go`, `cleanupremotewarp.go` and `parentseams.go` have no test that asserts them.
  A search of all test files, slower tiers included, found none that still asserts an old text.

## Rejected

- **The clause is untrue for a `lym shuttle run` session that may push** (`internal/fabriclayout/pushtypes.go:60`, lens code-correctness): such a session at worst asks the orch for a push it could run itself, and a longer clause would burden every text for that one case.
- **`finalize_dirtyparent.go:74` says "then push or reconcile the parent branch"**: it names no raw command and is not among the texts the board entry lists, so it is outside the task.
- **`cloneflow.go:323` tells the reader to commit and push by hand**: it names no raw command either, and the board entry does not list it.
- **No test asserts the clause in `internal/fabricengine` or `internal/runpusher`**: a break there loses a hint and no data, so the test-economy rule admits no new test for it.
- **`owner_readopt_test.go` asserts the clause on only one of the two pushes**: both steps use the same constant in one statement, so a second assertion would add little.
