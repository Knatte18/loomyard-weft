---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: internal/tenting/agentpolicy_test.go:23
    summary: agentPolicyPath repeats the literal grants.yaml, which the package already declares as the named constant grantsFileName (tenting.go:71), against PATTERN-code-conventions' one-named-constant rule
    fix: "In internal/tenting/export_test.go (package tenting) add `const GrantsFileName = grantsFileName` with a one-line doc comment. In internal/tenting/agentpolicy_test.go drop agentPolicyPath from the const block and declare `var agentPolicyPath = filepath.Join(\"agentpolicy\", tenting.GrantsFileName)` (importing the tenting package, already the test's package-under-test), keeping its doc comment. tenterAgentPolicyPath stays: it names tenter's own layout, not lym's file name."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/tenting/agentpolicy_test.go:38
    summary: the test compares a hand-listed set of the six current tenter.Policy fields, so a field a later tenter version adds goes uncompared and the test no longer fails on any difference
    fix: "In TestAgentPolicy_MatchesTenterLymAgentTestData, decide pass or fail on `reflect.DeepEqual(ours, theirs)` over the whole tenter.Policy. Keep the per-section loop only to name the differing sections in the message, and when the whole-struct comparison fails but no listed section differs, fail with a message saying the policies differ in a field the section list does not name. Unverified: that the reworked test still fails once a section differs, which no run in this review checked."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/tenter-network.md:5
    summary: the page still tells the operator to copy its env and network block beside filesystem grants they write themselves, though the repository now ships a whole agent policy with its own env and network sections for _tenter/
    fix: "In docs/tenter-network.md, replace the sentence on line 5 with one saying the block's env and network entries are merged into the env and network sections of the shipped agent policy, internal/tenting/agentpolicy/grants.yaml, once it is copied into _tenter/, rather than added beside it as new top-level keys."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/tenting/agentpolicy_test.go:49
    summary: the failure message formats sections with %+v, which prints the pointer fields of the network section (Proxy, Daily, the *int64 budgets) as addresses and hides the difference
    fix: "In the t.Errorf of TestAgentPolicy_MatchesTenterLymAgentTestData, format each side through encoding/json (json.MarshalIndent of section.ours and section.theirs, failing the test with t.Fatalf on a marshal error) and print the two JSON texts instead of %+v."
---

### [BLOCKING] The grants file name is repeated as a literal

**Location:** `internal/tenting/agentpolicy_test.go:23`
**Issue:** `agentPolicyPath = "agentpolicy/grants.yaml"` spells `grants.yaml` again.
The package declares that name once as `grantsFileName` (`internal/tenting/tenting.go:71`), the file in a config directory that holds tenter's policy, which is the name the template must carry once an operator copies it into `_tenter/`.
PATTERN-code-conventions: "one named constant, declared once and referenced everywhere, never a repeated literal."
A rename of `grantsFileName` would leave the test reading the old template name without failing.

### [MEDIUM] The comparison covers a hand-listed subset of the policy

**Location:** `internal/tenting/agentpolicy_test.go:38`
**Issue:** The `sections` slice names `Required`, `Placeholders`, `Grants`, `ReadOnly`, `Env` and `Network`, which today are all fields of tenter's `Policy` (`internal/grants/grantlist.go:32-45` in the module cache).
The board entry asks for a test that fails on any difference.
A tenter bump that adds a field, the case the test exists to catch, passes uncompared.

### [LOW] The network doc predates the shipped template

**Location:** `docs/tenter-network.md:5`
**Issue:** The page says to copy its block "beside the filesystem grants you write yourself".
The shipped policy (`internal/tenting/agentpolicy/grants.yaml:293-327`) already holds top-level `env` and `network` sections, so following the page with the template yields duplicate top-level keys, which tenter refuses at parse time.

### [LOW] The failure message hides pointer content

**Location:** `internal/tenting/agentpolicy_test.go:49`
**Issue:** `NetworkPolicy.Proxy`, `UntrustedPolicy.Daily` and the budget fields are pointers (tenter's `internal/grants/sections.go:82,112,119-125`), so `%+v` prints addresses that differ on every run, and a network-section failure does not show what differs.

## Rejected

None of the fork findings were rejected.
The code-affected-set lens rated the doc finding MEDIUM and the constant finding LOW; I lowered the doc finding to LOW, since tenter refuses the resulting file loudly, and raised the constant finding to BLOCKING, since it violates a listed constraint.

## Notes

- The focus entries were all driven.
  The test parses both files with `tenter.ParsePolicy`, so comments do not count (F2 covers the subset question).
  It finds tenter's directory through `go list -m`, so it reads the version the build requires; with the module missing it fails with `t.Fatalf`, never skips.
  No production code writes `_tenter/`: `tenting.go` changes only its package doc, and nothing embeds the template.
  The two `docs/overview.md` lines describe the template and the test accurately.
- Comment-stripped, the shipped template and tenter's `cli/testdata/lym-agent/grants.yaml` at the `go.mod` version are identical.
- `lym gate test --tier 1 ./internal/tenting` passed 74 of 74 on the branch.
- The change description's claims (tier1 because of the spawn, `-trimpath` in the tiers, the version caveat for a replace directive) match the diff and `_bolt/_lym/config/gate.yaml`.
  Merge danger `two-way` / `tenting` fits: the diff adds a test, a data file and docs, and changes no record format or setting.
