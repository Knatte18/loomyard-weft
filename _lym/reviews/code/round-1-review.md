---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-github-auth.md:22
    summary: The added clause that the import rule holds for tests too states a check the pattern's (test) guard does not make, since TestPullRequestGuard_OnlyLandingAndTeardown walks non-test files only.
    fix: "In pattern/PATTERN-github-auth.md, keep line 21 and replace line 22 (`the rule holds for tests too.`) with two lines: `the rule holds for tests too.` and `The guard in cmd/lym/ghguard_test.go reads production files alone, so review holds a test to the rule.` Do not change the guard. Alternative if the fixer prefers enforcement: set `Filter: scankit.All` in the guard's Walk at cmd/lym/ghguard_test.go:142 and add allowlist entries for `internal/pullrequest/` (its own tests import it), `internal/testkit/ghrec/` (its tests drive pullrequest.Client over recordings) and `cmd/lym/ghguard_test.go` itself (its pullRequestImportLine constant holds the import line on a non-comment line). That alternative is unverified: no one checked whether any test file holds a pullRequestMutationCalls or issueEditCall string, which would then fail the guard."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/viewcli/hubs_test.go:156
    summary: The check after the record is rewritten with the review ended only asserts that pull request #7 is absent, so an inbox render that lists none of hub two's runs passes it too.
    fix: "In TestListHubs, at the `if inbox := get(inboxPanel, http.StatusOK); strings.Contains(inbox, \"pull request #7\")` check, also require the halted run to still show in the same body: change the condition to `!strings.Contains(inbox, \"<b>\"+haltedName+\"</b>\") || strings.Contains(inbox, \"pull request #7\")` and make the message say it wants the halted run's item and no item for the ended review. Unverified: that the check still fails once the AwaitsWord filter in readPullRequest is removed; the fixer confirms by reverting `|| !facts.AwaitsWord` locally and seeing the test fail."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/research/no-fake-other-modules/loom-landing.md:187
    summary: The stand-in inventory still marks all of prkit as goes and deleted, while the changed PATTERN-github-auth now names prkit's record seed as the standing route, so a sweep that follows the inventory deletes that route.
    fix: "In docs/research/no-fake-other-modules/loom-landing.md, in the `## testkit/prkit` table row for `API`, `Answer`, end the What-replaces-it cell with: `. SeedRecord and RecordSeed stay: they write the record through its own writer and are no stand-in`. Unverified: whether PATTERN-research-preamble counts this as acting on the study; if the fixer judges it does, update the preamble of docs/research/no-fake-other-modules.md and its index entry in the same change."
---

The diff does what the Goal asks.
It settles the pattern on a test-support writer, `prkit.SeedRecord`, which writes through `pullrequest.WriteRecord`.
That route fits PATTERN-test-stand-ins (a kit may build fixtures through a module's real code) and PATTERN-test-only-code (the function lives in a test-support package).
`TestListHubs` seeds a run at PR-Review and asserts its A5 line on the inbox panel.
The halted run's record (#6) is kept out only by `readPullRequest`'s row gate, since `inbox.go` renders a halted run's pull-request item.
That check therefore catches a broken gate, and the positive #7 check catches a wrong record path.
The seeded PR-Review state matches a real wait: the child is running with `CurrentProducer` at PR-Review.
The split leaves `seedHaltedRun`'s order and data as they were.
The change description's claims hold against the diff, and its two-way door and `tests` blast radius fit a change limited to tests, a test kit and one pattern file.

### [MEDIUM] Import rule claims to cover tests, but its guard reads production files only

**Location:** pattern/PATTERN-github-auth.md:22

**Issue:** The rule now ends with "the rule holds for tests too".
The pattern is marked `(test)`, but `TestPullRequestGuard_OnlyLandingAndTeardown` calls `scankit.Walk(t, scankit.Options{}, ...)`, whose zero `Filter` is `Prod`.
Its own doc comment also says "It walks every non-test *.go file".
A `viewcli` test importing `internal/pullrequest` would pass the guard, so the rule text and its enforcement disagree.

### [LOW] The ended-review check passes on an empty inbox

**Location:** internal/viewcli/hubs_test.go:156

**Issue:** After the record is rewritten with `ReviewEnded: true`, the second inbox render is checked only for the absence of "pull request #7".
Nothing in that body proves hub two's runs were still read, so the check holds whenever the render shows no items, for any reason.

### [LOW] The stand-in inventory still deletes the package that now holds the record seed

**Location:** docs/research/no-fake-other-modules/loom-landing.md:187

**Issue:** The inventory gives `prkit` the verdict `goes`, "Deleted", and `docs/research/no-fake-other-modules.md:68` agrees.
The changed pattern bullet makes `prkit`'s record seed the way for a package that reads the record through `landingshed` to seed it in its tests.
The inventory does not say the seed stays.

## Rejected

- The scope lens found no unrequested or missing change. I agree: every hunk traces to the Goal's pattern decision or its `TestListHubs` assertion, or is forced by one of them.
