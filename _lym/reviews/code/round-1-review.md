---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/landingshed/finalize_gate_test.go:690
    summary: The new narrowing table fills the treePasses seam with hand-written verified-tree commands and a made-up error, a stand-in for verifytree that PATTERN-test-stand-ins forbids, and the real HeadTree plus PassesOnTree wiring in newVerifyGate is never driven.
    fix: "Replace the hand-written `fx.fz.gate.treePasses` stand-in in the subtest \"a merge that brought no parent commits onto a tree another verify passed gates the diff, and any other the whole tree\" with the real verifytree. Build the gate's `treePasses` through `newVerifyGate` over a real git worktree, using the repository's hermetic git test support named in PATTERN-test-isolation. Write each row's other-call pass with `verifytree.Verify` running a trivial passing command such as `true` on that worktree's HEAD tree. Write the own-key rows by running Verify with the key's own command and its `--diff` form. Provoke the unreadable row through real state, such as a WorktreeRoot that is no git repository, so `verifytree.HeadTree` fails. If the Finalize gate fixture cannot host a real worktree, because its TaskHead and verify seams are fakes, move the narrowing decision's test into an integration test of `verifyGate.passedByAnotherCall` over a real worktree. Keep only the up-to-date and not-up-to-date Finalize rows that need no record content. Unverified: whether newFinalizeGateFixture can take a real worktree root; its TaskHead returns fixed ids such as t2."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/landingshed/finalize.go:1308
    summary: Finalize adds --diff whatever the landing key's scope, so an up-to-date landing whose key is of scope diff, card or marked has its call refused by gateKeyRefusal, fails the gate, writes a landing failure record and spawns the finalize fixer over a refusal no code change mends.
    fix: "Set `gate.overDiff` in `gateAndFix` only when the row's gate key has scope `all` in gate.yaml. Add a told lookup of a key's scope to landingshed's Deps beside `GateTiers`, such as `GateScope func(gateKey string) (string, error)`. Wire it where `GateTiers` is wired in loomcli, reading `gateslot.LoadConfig(dirs)` and the key's `Scope`, and copy it into `verifyGate` in `newVerifyGate`. Make `passedByAnotherCall`, or the `gateAndFix` condition, return false with an Info log when the scope is not `all` or the lookup fails. Add a row to the narrowing table where the key's scope is `diff` and assert the command stays whole. Unverified: the exact wiring site of `GateTiers` in loomcli was not read."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/detachfront.go:374
    summary: testRequest.words() never emits --diff, so a capped agent call of lym gate test --gate <key> --diff reaches the detached runner without the flag and runs the key whole. It also hashes to the whole call's key directory and can join a whole run, and beside a key of scope diff it skips the refusal.
    fix: "In `testRequest.words()` in internal/gatecli/detachfront.go, after the `noCarry` branch, add `if r.diff { words = append(words, \"--\"+gateslot.DiffFlag) }`, so the runner parses the same call and the key directory differs from the whole call's. Add a row to the detached-front tests asserting that a capped `--gate <all-key> --diff` call's words carry `--diff`, and that its key directory differs from the same call without it."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: handler
    location: internal/landingshed/finalize.go:1259
    summary: The narrowing is justified as the parent's tip having passed the landing gate when it landed, but the code checks only an up-to-date merge-in and another pass of the tree. A parent tip can come from another narrowed landing or a commit made outside Finalize, so the stated guarantee does not hold, and gatecli's doc describes the landing's condition as that guarantee.
    fix: "In the gateAndFix comment, replace \"The parent's tip passed the gate when it landed, so only the change under test needs running;\" with the condition as checked and its bound. Narrowing trusts the parent's tip as it stands, a tip that another narrowed landing or a commit outside Finalize made included. In internal/gatecli/doc.go:40, replace \"A landing gate takes it when the parent's tip passed the key and the tree adds only the change under test to that tip.\" with a sentence naming the condition Finalize checks: its merge-in brought no parent commits, and another verify passed the same tree. In _lym/landing/summary.md:13, reword \"The parent's tip passed the landing gate when it landed\" the same way."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: handler
    location: docs/research/speed/gate-slot-count-2026-11-30/report.md:13
    summary: The Result bullet says a third slot did not cut waiting, but the report's own tier1 table shows the mean wait falling from 49 s with 2 slots to 12 s with 3, and its every-run table shows the share of waits over 30 s falling from 22 % to 14 %. Only the every-run mean rose, from 53 s to 59 s.
    fix: "Rewrite the bullet at report.md:13-14 to state what the tables show. With 3 slots the tier1 runs of darn-write and finalize waited 12 s on average against 49 s with 2, and fewer tier runs waited over 30 s, 14 % against 22 %. The mean wait over every tier run still rose from 53 s to 59 s. The case for 2 slots rests on the shorter median of wait and run together, 172 s against 242 s. Make the matching change to the summary's slot section if it repeats the claim."
  - id: F6
    severity: LOW
    class: consistency
    origin: handler
    location: docs/research/speed/gate-slot-count-2026-11-30/report.md:99
    summary: The every-run table, and its Waited over 30 s column above all, comes from no shipped script. The method calls it the same sums as latency.awk, yet latency.awk filters to tier1 darn-write and finalize runs and computes no share over a threshold, so the table cannot be reproduced from the study directory.
    fix: "Add the computation that produced the every-run table to the study directory, either as an awk script reading overlap.tsv or as a one-line awk command in the Method block. It takes every row with a wait of 0 or more, groups by slot period, and prints the run count, the mean wait and the share over 30 s. Change the Method bullet at report.md:99 to name it."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-scope
    location: _lym/landing/summary.md:49
    summary: The change description says the change leaves the hub's gate.slots as it stands, but the hub's gate.yaml went from slots 3 to 2 in 43e2f22c1b at 17:35:05, 40 s after the report commit, and now reads 2, the value the report names.
    fix: "Replace the bullet at _lym/landing/summary.md:49 with one stating that the hub's `gate.slots` was set to 2, the value the report names, through a hub config write outside this diff."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/cli.go:85
    summary: The test command's help still says scope all runs every tier whole, and the Scoper section of the package doc at doc.go:186 still names finalize among the gates that run whole, though a --diff call now narrows a key of scope all and the landing gate.
    fix: "In internal/gatecli/cli.go:85, change \"scope all runs every tier whole\" to \"scope all runs every tier whole, or the diff scope under --diff\". In internal/gatecli/doc.go:186, add the same qualifier that line 172 carries, so the sentence reads \"the gates that run whole, such as `parent-align` and `finalize`, catch those, bar a landing gate a `--diff` call narrows\"."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-gate-slot.md:124
    summary: The Verified-tree background lists the call shapes Finalize runs but not the narrowed --diff call or its condition. PATTERN-test-speed.md:157 says the finalize-only whole-repository guards run at landing over the whole tree, yet cmd/lym/crosscompile_test.go carries //lym:only parent-align finalize without //lym:guard, so a narrowed landing runs it only when the change reaches cmd/lym.
    fix: "In pattern/PATTERN-gate-slot.md, after line 124, add a sentence. Finalize runs that call with `--diff`, through `gateslot.DiffCall`, when its merge-in under the lock brought no parent commits and the verified-tree record holds another call's pass of the merged tree. In pattern/PATTERN-test-speed.md:157, qualify \"runs once at landing over the whole tree\" with \"or, at a landing `--diff` narrows, through the guard step\". Then add `//lym:guard` above the `//lym:only parent-align finalize` line in cmd/lym/crosscompile_test.go, so the narrowed landing's guard step still runs it."
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/landingshed/verifygate.go:202
    summary: passedByAnotherCall counts any recorded command other than the key's own call, a gateslot.FailedTestsCall pass of a few named tests or a red-first call included. The predicate therefore states that a verify gate passed the tree on less evidence than the entry's condition names.
    fix: "In passedByAnotherCall, skip a pass whose command carries ` -- ` arguments, as `gateslot.FailedTestsCall` renders them, and a `lym gate red-first` call, so only a gate key's whole or tree-scoped call counts. Update the doc comment to say which passes count, and add a row to the narrowing table where the only other pass is a failed-tests call and the gate stays whole."
  - id: F11
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/landingshed/finalize_gate_test.go:690
    summary: No row fails the narrowed gate, so nothing pins that the fixer's re-run after a failed --diff gate, which takes fz.gate with overDiff unset, gates the whole tree.
    fix: "Add a row to the narrowing table where the up-to-date merge and another call's pass narrow the first gate and that gate fails. Let the fixer commit, then assert the recorded verify commands are the `--diff` call first and the whole call after the fixer's change. Reuse the failing-gate fixture steps the subtest \"a failing gate spawns the finalize fixer, and a fixed change within the caps proceeds to the landing\" uses."
---

### [BLOCKING] The narrowing test stands in for verifytree's record

**Location:** `internal/landingshed/finalize_gate_test.go:690`

**Issue:** The new table sets `fx.fz.gate.treePasses` to a function that returns hand-written command lists and `errors.New("no HEAD")`.
In production `newVerifyGate` fills that seam from `verifytree.HeadTree` and `verifytree.PassesOnTree` (`internal/landingshed/verifygate.go:175-181`), so the fake writes another module's record content and error by hand.
`pattern/PATTERN-test-stand-ins.md` forbids this: "An interface the module under test declares does not make its fake the module's own", and "No change adds a stand-in this rule forbids."
A listed constraint's violation is BLOCKING.
Because of the stand-in, the real wiring is never driven: a wrong worktree or record path would never narrow, and every test would still pass.

### [MEDIUM] Finalize narrows whatever the landing key's scope

**Location:** `internal/landingshed/finalize.go:1308`

**Issue:** `gateAndFix` sets `overDiff` from the merge and the record alone, and `gateCall` then appends `--diff`.
`gateKeyRefusal` (`internal/gatecli/run.go`) refuses `--diff` beside a key not of scope `all`, with or without targets, so the verify exits non-zero.
`recordFailure` writes the landing failure record, and `rerunTestFailure` finds no test runs in the log.
`runFixer` then spawns the finalize fixer over a config refusal.
Nothing in gateslot pins the `finalize` key to scope `all`, and gatecli's doc says a Finalize row's `gate_key` may name another key.

### [MEDIUM] The detached runner drops --diff

**Location:** `internal/gatecli/detachfront.go:374`

**Issue:** `cappedCall` sets `call.words` from `request.words()`, and the runner receives those words as `detachRequest.Args`.
`words()` emits every flag but `diff`, so a capped agent call runs the key whole and hashes to the same key directory as the whole call.
`cappedCall` checks only `flagShapeRefusal`, so `--diff` beside a key of scope `diff` also escapes its refusal.
Finalize's own call carries `--wait`, so the landing is unaffected, but the flag's documented contract fails for every agent call.

### [MEDIUM] The stated guarantee behind the narrowing does not hold

**Location:** `internal/landingshed/finalize.go:1259`

**Issue:** The comment says the parent's tip passed the gate when it landed.
`internal/gatecli/doc.go:40` says a landing gate takes `--diff` "when the parent's tip passed the key", and the change description makes the same claim.
The code checks neither: an up-to-date merge shows only that the task holds the tip.
That tip may come from another landing this change narrowed, or from a commit made outside Finalize.
So breakage the import graph cannot see can build up across narrowed landings with no whole run left at the landing.
The entry licenses the narrowing, so the code stands; the text must state the condition the code checks and its bound.

### [MEDIUM] The report's waiting claim contradicts its own tables

**Location:** `docs/research/speed/gate-slot-count-2026-11-30/report.md:13`

**Issue:** "A third slot did not cut waiting under this load" rests on the every-run mean alone, 53 s against 59 s.
The report's tier1 table shows the mean wait falling from 49 s to 12 s with the third slot.
Its every-run table shows the share of waits over 30 s falling from 22 % to 14 %.
The case for 2 slots holds on the median of wait and run together, not on waiting.

### [LOW] The every-run table comes from no shipped script

**Location:** `docs/research/speed/gate-slot-count-2026-11-30/report.md:99`

**Issue:** The method says the every-run table is "the same sums" as `latency.awk`.
That script filters to tier1 runs of two keys and computes no share over 30 s, so the table cannot be reproduced from the study directory.

### [LOW] The change description misstates the slot setting

**Location:** `_lym/landing/summary.md:49`

**Issue:** The bullet says the change leaves `gate.slots` as it stands.
The hub's `gate.yaml` was set from 3 to 2 at 17:35:05 on 11-30 in `43e2f22c1b`, after the report commit, and now reads 2.
The entry's ask to set the hub's value is therefore met outside the diff, and the description should say so.

### [LOW] Help and package doc still call scope all and finalize whole

**Location:** `internal/gatecli/cli.go:85`

**Issue:** The Long help says "scope all runs every tier whole" with no mention of `--diff`.
`internal/gatecli/doc.go:186` still names `finalize` among the gates that run whole, though line 172 gained the `--diff` qualifier.

### [LOW] Rule backgrounds do not name the narrowed landing

**Location:** `pattern/PATTERN-gate-slot.md:124`

**Issue:** The Verified-tree bullet lists Finalize's call shapes without the `--diff` form or its condition.
`pattern/PATTERN-test-speed.md:157` says the finalize-only whole-repository guards run at landing over the whole tree.
`cmd/lym/crosscompile_test.go` carries `//lym:only parent-align finalize` without `//lym:guard`, so the narrowed landing's guard step does not run it.

### [LOW] Any recorded command counts as another verify's pass

**Location:** `internal/landingshed/verifygate.go:202`

**Issue:** `passedByAnotherCall` accepts every command but the key's own.
A `gateslot.FailedTestsCall` pass of a few named tests, recorded by Darn-Write's failed-tests arrival or a flaky rerun, and a red-first call both count.
Today the `--diff` call recomputes its own impact set, so nothing runs less than the documented bound.
The predicate still claims more than it checks.

### [LOW] No row covers a failed narrowed gate

**Location:** `internal/landingshed/finalize_gate_test.go:690`

**Issue:** Every new row lands on the first gate.
Nothing pins that a fixer's change after a failed `--diff` gate is gated whole, which the change description names as a design decision.

## Rejected

- code-tests NIT, no row for a gate-command read error in `passedByAnotherCall`: that error ends the gate call in `gateCall` right after with the same error, so the branch has no effect beyond a log line.
- code-tests LOW, the real `treePasses` wiring is untested: folded into F1, whose fix drives the real verifytree.
- code-affected-set severity for the stand-in finding: kept at BLOCKING as a PATTERN violation, with class `design`, since it breaks a repository invariant.
- Scope, the entry's step "set the hub's value": not a defect, since the hub's `gate.slots` reads 2, the value the report names; F7 covers only the description's wording.

## Notes on the focus directive

- The narrowing condition, together with an up-to-date merge-in and the record, does establish that the parent did not move since the verify, because the verified tree is the merged tree.
  It does not show that the parent's tip passed a whole landing gate; F4 covers the text that claims it.
- Every route into `gateAndFix` was traced: a second merge-in, a fixer's commits, a flaky rerun, a resumed process, a batch, and a lone landing after a failed shared one.
  None narrows a tree that should be gated whole.
  The batch gate never sets `overDiff`, a resumed process starts with `mergedUpToDate` unset, and a fixer's tree holds only the key's own pass.
- Readers of the gate's command: a `--diff` pass writes its own verified-tree entry, and `passedByAnotherCall` excludes it.
  The landing failure record's kind is the key, not the command, so no reader is broken.
- The carry claim holds: the tier fingerprint has no gate key, so the writer's passes of the exact tree carry into the finalize `--diff` call (`internal/gatecli/green.go:232-246`).
- The slot scripts match the stated method, and the throughput figures recompute from the median walls in both tables.
  The comparison of 2 and 3 runs side by side under the current settings is within a tenth, as stated, on rows of under 20 runs, which the Limits section names.
