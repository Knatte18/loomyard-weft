---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: "lens:code-correctness"
    location: internal/gatecli/onetest.go#OneTestCall
    summary: "The recommended one-test call can run no test and still exit 0, because a call with no target takes the diff scope: an empty diff runs no command, and the nextest form covers only the crates the diff reaches"
    fix: "Have the rendered call run whole when it names no target. In internal/gatecli/onetest.go, make OneTestCall put `--all` before the ` -- ` part wherever the `words` of a kind render no target: vstest, go-json, pytest and vitest when the command takes no targets, and nextest always, since its `package(=<crate>)` picks the crate and `gate.tiers.<tier>.all_targets` is the workspace. The vstest form then reads `lym gate test --tier 3 --all -- --filter 'FullyQualifiedName=<Namespace.Class.Method>'`. The issue's own call carries no `--all`, so also set `request.all = true` in runTest (internal/gatecli/run.go), after runAgentRefusal, for a run agent's non-orch call that lists an unbilled tier3 and has no targets, no --base and no --card; flagShapeRefusal has passed by then, so no scope form clashes. Without --gate, computeScope sends request.all to allScope, and I read no narrowing there for a call without a gate key, but I did not read gatecore.AllScopeChecksDiff or gatecore.NarrowableTiers, so confirm both. Update the expected calls in internal/gatecli/cli_test.go and internal/loomcli/wiring_darn_test.go and the call in docs/dotnet-hub.md. For coverage, extend an existing table or flow that plans a tier run over an empty diff; which one fits is unverified."
  - id: F2
    severity: MEDIUM
    class: design
    origin: "lens:code-correctness"
    location: internal/gatecli/onetest.go#nextestOneTest
    summary: "A call accepted as naming one test can run many: the check ignores nextest's attached `-E<expr>` word, a filterset in the tier's own nextest command, and a path in a pytest command without {targets}"
    fix: "Three changes. (1) In nextestOneTest.named, return false when a word left in `rest` starts with `-E`. (2) In planTierRuns (internal/gatecli/tiers.go), beside the existing vstest refusal for a command that holds its own `--filter`, add a configRefusal for a nextest tier whose command holds `-E`, `--filterset` or `--filter-expr` when the call's args carry one too, with the way forward of taking the tier's own filterset out of its command. Key it on the counter kind's entry in counterKinds, never on the kind's name. (3) Add a bool to the Counter declaration in internal/langtable/counters.go, set for CounterPytest, saying that one test is named only through a target. Have decodeTier (internal/gateslot/tiers.go) refuse `billed: false` for such a kind when the command holds no {targets}, and then drop the pytest form without targets from pytestOneTest. Unverified, from knowledge of the runners and not from a run: that several nextest filtersets are a union, and that pytest runs a path beside a node id. Add the attached `-E` word as a row of TestCallRefusals and the pytest refusal as a row of the config table in internal/gateslot/config_test.go."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: "lens:code-affected-set"
    location: contracts/stencils/gatefix/gatefix-body-card.md:36
    summary: "The card gate's cold fixer is told to re-run a failed C# test with `FullyQualifiedName~<name>`, and other failures with no filter; on a hub whose card key lists an unbilled tier3 the gate now refuses each of these calls"
    fix: "In contracts/stencils/gatefix/gatefix-body-card.md, add one item after the list of re-runs by label: when the gate refuses a `tier3` re-run because it names no single test in full, re-run each failed test alone through the call form the refusal gives, with the test's full name; a `tier3` failure outside any test, or a build failure whose only tier is `tier3`, has no such call, so leave its check to the gate run that follows the fixer. Keep the existing `~` form for the other tiers."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: "lens:code-affected-set"
    location: pattern/PATTERN-gate-slot.md:34
    summary: "The Gate carry rule still says `gateslot.BilledTier` is never skipped on a green record, but a tier3 with `billed: false` is now carried"
    fix: "In pattern/PATTERN-gate-slot.md, under `### Gate carry`, change \"`gateslot.BilledTier`, a manual tier and every tier\" to \"The billed tier, which is `gateslot.BilledTier` unless `gate.tiers.tier3.billed` is false, a manual tier and every tier\". Leave the rest of the sentence as it is."
  - id: F5
    severity: LOW
    class: design
    origin: "lens:code-affected-set"
    location: internal/boardengine/outsidesteps.go#gateCallWords
    summary: "RefusesRunAgentCall now reads the words after `--`, but gateCallWords splits quoted values at spaces and, outside code, stops at the value of `--filter`, so the board warns that the gate refuses a one-test call it takes"
    fix: "In gateCallWords (internal/boardengine/outsidesteps.go), split rest into words with single- and double-quoted spans kept whole, instead of strings.Fields, for calls in code and in prose alike. Outside code, once a `--` word is among the words, also accept the word that follows a word starting with `-`, so `--filter FullyQualifiedName=A.B.C` stays whole. The quote stripping in RefusesRunAgentCall (internal/gatecli/cli.go) then works on whole values. Cover it with rows in the existing table of internal/boardengine/outsidesteps_test.go: a nextest `-E 'package(=x) & test(=y)'` call in a code span and a `--filter` call in prose, neither of which warns. That table judges over goHub, so the rows need a hub with an unbilled tier3."
  - id: F6
    severity: LOW
    class: design
    origin: "lens:code-affected-set"
    location: internal/gatecli/cardtiers.go#tierTestsCall
    summary: "Two ways forward the gate prints to run agents name calls it now refuses on an unbilled tier3: tierTestsCall gives a grouped `-run '^(A|B)$'` or the bare tier, and unrunProjectLines gives the tier with no filter"
    fix: "In tierTestsCall (internal/gatecli/cardtiers.go) and unrunProjectLines (internal/gatecli/dotnetscope.go), when the tier number is gateslot.BilledTier and OneTestCall(cfg) is not empty, return OneTestCall(cfg) as the call, and have the line say it runs one test at a time. The names of the unrun tests must stay in the tierTestsCall line. internal/gateslot/unruntests.go defines the text around these names; whether code there parses the filter back out of the line is unverified, so read it before you change the line's shape."
  - id: F7
    severity: LOW
    class: design
    origin: "lens:code-correctness"
    location: internal/gatecli/onetest.go#oneTestRefusal
    summary: "A call that names one test is refused as naming none when another option's value is a word of its own, such as nextest `--run-ignored all` or pytest `-p no:cacheprovider`, and the refusal does not say that the joined form works"
    fix: "In oneTestRefusal (internal/gatecli/onetest.go), extend the way forward with a clause for the kinds that count positional words (pytest, vitest and nextest): write any other option's value in the option's own word, such as `--run-ignored=all`. Hold the clause on the kind's oneTest value, so the vstest and go-json refusals stay as they are, and update the pytest, vitest and nextest expectations in TestCallRefusals."
  - id: F8
    severity: LOW
    class: design
    origin: "lens:code-correctness"
    location: internal/gatecli/onetest.go#goOneTest
    summary: "Some accepted names are not unique: the Go target `all` names every package, and a vitest target such as `.ts` matches every test file"
    fix: "In goOneTest.named, also return false for the target `all`, which go reads as every package. In vitestOneTest.named, require a file name with a stem before its extension, so `.ts` alone is refused. State the remaining bound in the `RefusesRunAgentCall` paragraph of internal/gatecli/doc.go: the check reads only the call's words, so a name that several files, packages or test binaries share counts as one test. Add no test of its own for either."
  - id: F9
    severity: LOW
    class: consistency
    origin: "lens:code-affected-set"
    location: internal/gatecli/run.go:476
    summary: "The --copies refusal still says the key must name one tier below tier3, although an unbilled tier3 is now accepted there"
    fix: "In gateKeyRefusal (internal/gatecli/run.go), change \"--copies runs one tier below tier%d\" to \"--copies runs one tier that is not billed\", dropping its argument, and \"set the key to one tier below tier3\" to \"set the key to one tier that is not billed\". Update the two wantRefusal strings in TestRunTierCopies (internal/gatecli/copies_test.go)."
  - id: F10
    severity: LOW
    class: consistency
    origin: "lens:code-affected-set"
    location: contracts/specs/loom-run-calls-spec.md:41
    summary: "The run-call rule and the `lym loom decision add` help bar only a call for a whole tmux-tier run, so a parent can still record one for several tests of an unbilled tier3, which the gate refuses a run's agents"
    fix: "In contracts/specs/loom-run-calls-spec.md, extend the item that opens \"No call is recorded, and no finding ruled in scope\" to also cover a run of more than one test of `tier3` on a hub that sets `gate.tiers.tier3.billed` to false, and say that the parent makes that run itself or names the one test that counts as the proof. Make the same addition to the help paragraph in internal/loomcli/decisioncmd.go that opens \"Record no call, and rule no finding in scope\". The help text has a length cap (constant marked //lym:help-cap), which I did not check against the new length."
  - id: F11
    severity: LOW
    class: consistency
    origin: "lens:code-affected-set"
    location: contracts/specs/loom-plan-spec.md:361
    summary: "The plan spec says tier 3 tests drive a real LLM or desktop session and no gate runs them, which is false on a hub with `billed: false`"
    fix: "In contracts/specs/loom-plan-spec.md, change the item to: \"Tier 3 tests drive a real LLM or a real desktop session, and no gate runs them, unless the hub sets `gate.tiers.tier3.billed` to false, which makes tier 3 an ordinary tier.\""
---

# Code review, round 1

The diff builds what the board entry asks for.
Commit `1a1c7baaf` names the source of the refusal, the darn writer's Step 4 text, and the code supports that: nothing at the base refuses the filter-only call.
A hub can say its `tier3` is not billed, and a run's agent may then run one fully named test there without leave.
A hub that leaves the key out keeps its old rules in the gate and in the darn prompt.

I ran `tier0` of `internal/gatecli`, `internal/gateslot`, `internal/hardenshed`, `internal/loomcli` and `internal/darnengine` through the gate: 3543 passed, 0 failed, 67 skipped.
I ran none of the real test runners, so each statement below about how nextest, pytest or vitest reads its words is from knowledge.

## The focus questions

- **Source of the refusal, and the call end to end:** found, and the filter-only call passes every refusal.
  It can still run nothing on an empty diff (F1).
- **Accepted calls that run more than one test:** possible for nextest and pytest (F2), and through names that are not unique (F8).
  For vstest I found no accepted filter that selects several names.
- **One-test calls refused:** only when another option's value is a word of its own (F7).
- **`RefusesRunAgentCall`:** its one caller chain is the board's warning about calls in a task body.
  Its word split breaks quoted values with spaces (F5).
- **Behaviour keyed on tier 3 being billed:** carry, test cache, copies and harden-live follow the setting.
  Some texts do not (F4, F9, F11).
- **Run-facing texts:** the darn fragment, the run limits and the .NET doc agree with the gate.
  The card fixer's body (F3) and the run-call spec (F10) do not.

### [MEDIUM] The recommended one-test call can run no test

**Location:** internal/gatecli/onetest.go#OneTestCall

**Issue:** `computeScope` gives a call with no target, `--all`, `--base` or `--card` the computed diff scope.
On an empty diff the .NET derivation returns an empty scope, `scopeInvocations` returns no invocation, and the gate prints "the scope is empty, so tier3 runs no command" and exits 0.
Item 1 of the darn list orders this very run on the base, before any edit.
The issue's hub has no `{targets}`, so its agent cannot name a project to avoid it.
When the diff selects no test class and the tier has `shared_build`, only the build runs.
The nextest form names no target even where the command takes them, so a test in a crate the diff does not reach is not run.
After a source change that selects a test class the call works, which is the case the issue describes, so this is not blocking.

### [MEDIUM] A call accepted as one test can run many

**Location:** internal/gatecli/onetest.go#nextestOneTest

**Issue:** `takeOption` reads `-E x` and `-E=x`, but not `-Ex`, which then passes as an unknown flag.
The check also never reads the tier's command.
`docs/rust-hub.md` recommends that a tier choose its tests with `-E` in its command, and such a filterset joins the call's own, so the whole tier runs.
A command such as `pytest tests/slow {args}`, with no `{targets}`, runs that directory beside the node id.
`planTierRuns` already refuses the same clash for vstest.

### [MEDIUM] The card fixer is told to make calls the gate refuses

**Location:** contracts/stencils/gatefix/gatefix-body-card.md:36

**Issue:** The fixer runs under its own strand, so it counts as a run's agent.
Its body gives `FullyQualifiedName~<name>` for any tier, which the new check refuses for `tier3`.
Lines 44 and 47 give calls with no filter, which are refused too.
This happens only on a hub that lists an unbilled `tier3` on its card key, which the setting now makes a normal choice.

### [MEDIUM] The gate-slot rule contradicts the new carry behaviour

**Location:** pattern/PATTERN-gate-slot.md:34

**Issue:** The background says `gateslot.BilledTier` is never skipped on a green record.
`tierDeclaration` now reads the setting, so an unbilled `tier3` is carried.
The diff corrected the same statement in `internal/gatecli/doc.go` but not here.

### [LOW] The board warns about one-test calls the gate takes

**Location:** internal/boardengine/outsidesteps.go#gateCallWords

**Issue:** `RefusesRunAgentCall` used to ignore the words after `--`, and now judges them.
`gateCallWords` splits on every space, so `-E 'package(=x) & test(=y)'`, the form the refusal itself recommends, reaches the judge in pieces and counts as refused.
In prose the call is cut before the value of `--filter`.
The effect is a false warning that tells the author to move the call to the orch; no call is blocked.

### [LOW] The gate prints ways forward it refuses

**Location:** internal/gatecli/cardtiers.go#tierTestsCall

**Issue:** For tests a card call left unrun, `tierTestsCall` prints `-run '^(A|B)$'`, or the bare tier when the command takes no targets.
`anchoredLiteral` admits no parentheses, so even a single name in that form is refused on an unbilled `tier3`.
`unrunProjectLines` prints the tier with no filter.
The refusal that follows does name the right form, so the agent loses one call.

### [LOW] A separate option value makes a one-test call look like several

**Location:** internal/gatecli/onetest.go#oneTestRefusal

**Issue:** `positionalWords` counts an option's separate value as a name.
A slow Rust test marked `#[ignore]` needs `--run-ignored all`, and that call is refused as one that "names no single test in full".
`--run-ignored=all` is accepted, but nothing tells the agent so.

### [LOW] Two accepted targets are not unique

**Location:** internal/gatecli/onetest.go#goOneTest

**Issue:** The Go check looks only for `...`, so the target `all` passes and runs a same-named test in every package.
The vitest check asks only for an extension, and vitest matches its file words as parts of a path, so `.ts` matches every test file.

### [LOW] The copies refusal names the old limit

**Location:** internal/gatecli/run.go:476

**Issue:** The condition now accepts an unbilled `tier3`, while the message still says the key must name one tier below `tier3`.

### [LOW] The run-call rule leaves out the new refusal

**Location:** contracts/specs/loom-run-calls-spec.md:41

**Issue:** The spec and the `lym loom decision add` help stop a parent from recording a call that the gate refuses a run's agents, but name only the tmux tier.
`loom-fragment-run-limits.md` now lists several tests of an unbilled `tier3` as refused in the same way.

### [LOW] The plan spec describes tier 3 as always billed

**Location:** contracts/specs/loom-plan-spec.md:361

**Issue:** The spec ships to every hub and says that no gate runs tier 3 tests.
An unbilled `tier3` holds slow tests, and a gate key may list it.

## Rejected

- `RetireHardenLiveCopies` in `internal/gateslot/reinterpret.go` compares with the constant and ignores `billed` (code-affected-set, part of its F5): it is the one-time rewrite of a retired key, and on a `harden-live` of `[3]` it only leaves the entry and flags it.
- An equality on a class's full name may run the whole class under the NUnit adapter (code-correctness, part of its 5): unverified, and the call's words cannot tell a class from a method.
- The same nextest path in two test binaries of one crate, and a Go command without `{targets}` (code-correctness, part of its 5): the check reads only words by design, and F8 has that bound documented.
