---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/doc.go:51
    summary: New doc text names the new tier key by its leaf diff_only instead of in full, against PATTERN-config-key-names
    fix: "Write the key in full as `gate.tiers.<tier>.diff_only` at each new site: internal/gatecli/doc.go (the line opening \"Under the `go` scoper a tier with `diff_only: true`\" becomes \"a tier with `gate.tiers.<tier>.diff_only: true`\"); internal/gatecli/scope.go computeScope's doc line \"the tiers that set diff_only\" and narrowDiffOnlyTiers's doc opening \"each kept tier that sets diff_only\" (both become \"that set gate.tiers.<tier>.diff_only\"); pattern/PATTERN-test-speed.md's tier4 section line \"The hub declares `tier4` `manual` and `diff_only`\" (name `gate.tiers.tier4.manual` and `gate.tiers.tier4.diff_only`). The table row's \"as `diff_only`\" in the same file takes the full name too."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/scope.go#narrowDiffOnlyTiers
    summary: A plain --gate call of a key of scope all that narrows a diff_only tier plans no guard step, so that tier's //lym:guard tests outside the impacted set stop running
    fix: "In narrowDiffOnlyTiers, once it replaces at least one share, set sc.guardStep = true and, when sc.guardDir is empty, set sc.guardDir to tier0's Dir from cfg.Tier(0) (return the error wrapped as \"gate test: %w\", as tier0BaseScope does). The module scan in run.go then counts every guard test as left out, and planTierRuns's ranWhole drops the groups of tiers that ran whole, so only the narrowed tier's guard tests run in the guard step, the way tier0BaseScope's scope already works. Update narrowDiffOnlyTiers's doc to say the guard step takes the narrowed tier's guard tests. Unverified: the first call of the new TestGateTest_Scopes row (internal/gatecli/scopes_integration_test.go, plain --gate finalize) then also plans a guard invocation, so its wantArgs needs guardInvocation, and whether that row still fails once the guard step is dropped again."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-test-speed.md:75
    summary: The tier4 section calls the lower tiers' GitHub stand-ins recordings, but they are hand-written answers (scriptedHeads in internal/prreview/review_test.go)
    fix: "Replace \"Its stand-in recordings stay in the lower tiers for every other gate.\" with \"The lower tiers keep their hand-written GitHub answers for every other gate.\""
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/scope.go#narrowDiffOnlyTiers
    summary: A narrowed diff_only tier's run record and summary line keep scope form all, so they report a run over the whole tree
    fix: "In narrowDiffOnlyTiers, when it replaces at least one share, set sc.form = scopeBase, matching tier0BaseScope's rule that a call that narrows a tier records form base for every listed tier. Update internal/gatecli/doc.go's line \"A call that narrows tier0 records scope form `base` for every listed tier ... one that runs every tier whole records `all`\" to name a narrowed `gate.tiers.<tier>.diff_only` tier beside tier0. scopeInvocations and run.go test the form only against scopeMarked, scopeTargets and scopeCard, so form base changes no invocation."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gateslot/tiers.go#decodeTier
    summary: A tier with diff_only true and carry false runs whole under every scope form but explicit targets (tiers.go scopeInvocations), so its narrowing does nothing while stderr prints a diff scope for it
    fix: "In decodeTier, refuse a tier that sets diff_only: true with carry: false, through the existing refuse helper, naming both keys in full (gate.tiers.<tier>.diff_only and gate.tiers.<tier>.carry) and the way forward: drop one of them with lym config gate from the prime."
  - id: F6
    severity: LOW
    class: design
    origin: handler
    location: internal/gatecli/scope.go#narrowDiffOnlyTiers
    summary: The allInertSince branch of narrowDiffOnlyTiers never runs, since allScope already checked the same diff against the same merge base and returned the empty scope, which narrows nothing
    fix: "Drop the allInertSince branch and its empty-share print from narrowDiffOnlyTiers, and drop its doc line \"Its share is empty when that diff is inert-only.\" Keep the inert-only behaviour stated where allScope does it (its doc and internal/gatecli/doc.go's line \"It runs over nothing when that diff is inert-only\", reworded to say an inert-only change runs no tier at the key, as allScope does)."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/benchmarks/running-tests.md:3
    summary: The doc on the test tiers still says four tiers numbered tier0 through tier3, while the diff adds tier4
    fix: "In docs/benchmarks/running-tests.md, change \"the four tiers\" (line 3) and \"## The four tiers\" (line 7) to five, \"split into four tiers\" (line 9) to five, and \"numbered `tier0` through `tier3`\" (line 14) to `tier4`, and add tier4 beside the other tiers: the network and a real GitHub repository, run by Finalize over the packages a landing's change reaches."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/cli.go:314
    summary: The guard wrong-tier refusal names a tier2 or tier3 file, but the scan refuses any tier above tier1, so a guard marker in a tier4 file gets a message naming the wrong tiers
    fix: "Change \"in a tier2 or tier3 file\" in the GuardWrongTier refusal at internal/gatecli/cli.go:314 to \"in a file of a tier above tier1\"."
---

### [BLOCKING] New doc text names the diff_only key by its leaf

**Location:** `internal/gatecli/doc.go:51`, with sites in `internal/gatecli/scope.go` and `pattern/PATTERN-test-speed.md`

**Issue:** PATTERN-config-key-names says a config key named in a comment, doc or stencil is named in full, `<module>.<dotted path>`.
The new lines write `diff_only` alone in `internal/gatecli/doc.go`, in the doc comments of `computeScope` and `narrowDiffOnlyTiers`, and in PATTERN-test-speed's tier4 section and table row.
The same diff's `internal/gateslot/doc.go` line and its stderr messages already use `gate.tiers.<tier>.diff_only`.
Older leaf names nearby do not excuse a listed constraint.

### [MEDIUM] Narrowing a diff_only tier without --tier0-base loses its guard tests

**Location:** `internal/gatecli/scope.go#narrowDiffOnlyTiers`

**Issue:** `allScope` returns a scope with no guard step, and `narrowDiffOnlyTiers` replaces the tier's share without setting one.
`run.go` scans guard tests only when `sc.guardStep` is set, so a `//lym:guard` test of the narrowed tier outside its impacted set no longer runs.
Before the change that tier ran whole and ran them.
The computed form and `tier0BaseScope` both plan a guard step for the same reason.
Under `--tier0-base` the guard step exists and covers the narrowed tier, so only the plain call loses them.
The setting is meant for tier4, which holds no guard test today, but nothing restricts `diff_only` to tier4, and the new test row sets it on tier1.

### [MEDIUM] PATTERN-test-speed calls the hand-written GitHub answers recordings

**Location:** `pattern/PATTERN-test-speed.md:75`

**Issue:** The lower tiers answer GitHub through `scriptedHeads`, hand-written in `internal/prreview/review_test.go`, whose header says GitHub is faked.
The board entry says "The hand-written answers stay for the fast tiers".
Calling them recordings describes them as meeting PATTERN-test-stand-ins, which they do not.

### [LOW] A narrowed diff_only run is labelled scope all

**Location:** `internal/gatecli/scope.go#narrowDiffOnlyTiers`

**Issue:** `sc.form` stays `all`, and each tier run's record and the report's summary line carry it (`tiers.go` sets `scopeForm: sc.form`; `report.go` prints it).
A tier4 run over two packages then reads as a whole run.
The green record decides whole from each invocation's targets (`green.go` `recordPass`), so no narrowed pass is carried as whole; the harm is the label.

### [LOW] diff_only beside carry: false narrows nothing

**Location:** `internal/gateslot/tiers.go#decodeTier`

**Issue:** `scopeInvocations` runs a `carry: false` tier whole under every form but explicit targets, its empty share included.
`narrowDiffOnlyTiers` does not check `NoCarry`, so it prints "diff scope from … for tierN" for a tier that then runs whole, against the template's "never over the whole tree".

### [LOW] narrowDiffOnlyTiers's inert-only branch never runs

**Location:** `internal/gatecli/scope.go#narrowDiffOnlyTiers`

**Issue:** Both functions need `--gate` and read the same merge base.
When every changed file is inert, `allScope` has already returned the empty scope, whose tiers are not whole, so `narrowDiffOnlyTiers` selects no tier and returns before its own `allInertSince` call.
The branch and the doc line describing it handle a case that cannot reach them.

### [LOW] docs/benchmarks/running-tests.md still names four tiers

**Location:** `docs/benchmarks/running-tests.md:3`

**Issue:** The diff makes PATTERN-test-speed "Five tiers … `tier0` through `tier4`", while this doc on the same tier set still says four, numbered through `tier3`, and has no tier4.

### [LOW] Guard wrong-tier refusal names tier2 and tier3 only

**Location:** `internal/gatecli/cli.go:314`

**Issue:** The scan refuses a guard marker in any tier above tier1, so with tier4 added the refusal's "a tier2 or tier3 file" names the wrong tiers for a tier4 file.

## Rejected

- code-affected-set's BLOCKING finding that `github.NewClient(nil)` in `review_realgithub_test.go` breaks PATTERN-github-auth: the rule governs resolving a token and running `gh`, and this client does neither; the added entry asks for exactly this unauthenticated read, and the read is bounded by `githubHeads.Head`'s 30s context timeout.
- code-tests's LOW finding that the real-GitHub test re-asserts the pair's removal: the removal runs over a pair tracking a real https origin, which the tier1 test does not cover, and the call doubles as the test's cleanup; the one `os.Stat` check is no separate test of a covered behaviour.

## Focus departures

- "pattern/PATTERN-test-speed.md and _lym/landing/summary.md: check each claim against the diff and the record ... what `Finalize` runs given that the change ships no hub config": the summary's claim that the hub already declares tier4 as `manual` and `farm: false` is hub config outside the worktree, which this review did not read; every other summary claim was checked against the diff and holds, and the `two-way` door holds, since an older binary reading a `gate.yaml` with `diff_only` finds no strict decoder to refuse it.
