---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: pattern/PATTERN-tent-exits.md:12
    summary: "The diff deletes the rule on the anthropic route's deny_body, but the shipped agent policy still has that guard and a kept test still holds it."
    fix: "In the Network section of pattern/PATTERN-tent-exits.md, after the `githubclient` bullet on line 12, add the bullet: - The shipped policy's `anthropic` route refuses, through its `deny_body`, `mcp_servers` and the `web_fetch` and `web_search` tools. Then extend that section's `Held by` line (line 14) with: and, for the shipped policy, `TestAgentPolicy_MatchesTenterLymAgentTestData` in `internal/tenting/agentpolicy_test.go`. Do not restore the part on URL-sourced image and document blocks, since internal/tenting/agentpolicy/grants.yaml:507 does not refuse them."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/githubclient/transport.go:29
    summary: "ErrNoTentRoute's way forward names the policy's GitHub API route, which the shipped policy does not have and no current document describes any more."
    fix: "In internal/githubclient/transport.go, replace the tail of the ErrNoTentRoute text after `is unset; way forward: ` with a step that needs no document: run the command from a host shell, or have the operator add a trusted route to api.github.com to the hub's tenter policy, set LYM_GITHUB_API_URL to that route in the policy's env.set, and approve the policy with `lym tenter approve`. Build the variable's name from APIURLEnv as the text does now. TestNew_InsideATentUsesThePolicyRoute matches the sentinel with errors.Is and not its text, so no test changes."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: _lym/landing/summary.md:36
    summary: "Commit 459652443 changes how two tests write their executables, which the board entry does not ask for, and neither its message nor the change description accounts for it."
    fix: "Keep the code. In _lym/landing/summary.md, add a short section before `## Not run` saying that `internal/gaterun/prebuild_integration_test.go` and `internal/viewcli/header_linux_integration_test.go` now write the executables they start while holding `syscall.ForkLock`, the second through `lymbin.CopyExecutable`, because a child another test forks during the write keeps the file open and the start then fails with `text file busy`. Say that this is separate from the removal and changes test code alone."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:40
    summary: "The change description makes two false claims: that none of the changed packages' tests was run, and that only the deleted document and its tests held the deny_body rule."
    fix: "In _lym/landing/summary.md, replace the first sentence under `## Not run` (line 40), which says none of the tests was run, so the section names only what was not run: `TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker` in `internal/creelcli`, whose sandbox step now writes without turning tenting on first. Name no gate or tier there. Replace the sentence on lines 17-18 that says `PATTERN-tent-exits.md` loses the `deny_body` rule with one that matches the file after F1: the rule now states what the shipped policy refuses, and its part on URL-sourced blocks goes with the document."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/tenting/tenting.go:14
    summary: "The tenting package comment still describes the deleted ShippedAgentPolicy and the removed measurement as a caller."
    fix: "In the package comment of internal/tenting/tenting.go, delete line 14 (`It resolves those variables for any row and any cache directory too, for a caller that places a cache of its own.`) and line 27 (`It also answers that shipped policy checked.`)."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-tent-exits.md:57
    summary: "The GitHub writes rule states what the github and github-api routes allow as fact, though no policy in the tree declares them and the only test of it is deleted."
    fix: "In pattern/PATTERN-tent-exits.md line 57, word the clause as a condition on a hub's own policy: a `github` route a hub's policy adds allows no `git-receive-pack`, and a `github-api` route it adds allows only `GET`. After that section's `Held by` list add: No test holds the two routes' `allow` lists, since the shipped policy declares neither route."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/lymcwd/docslink_test.go:409
    summary: "The new docsLinkAllowlist entry is permanent and names no task, while the list's comment says it holds breaks left for other tasks to fix and that every entry names its owning task."
    fix: "In internal/lymcwd/docslink_test.go, replace the comment on docsLinkAllowlist (lines 409-412) with one that fits the entry: docsLinkAllowlist holds the broken links the scan admits, each with its reason, such as a kept record's link to a deleted page. An entry is keyed by file and target, never by line number, and one that matches no break is reported as deletable. Leave the entry as it is."
  - id: F8
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:46
    summary: "The blast radius names sandboxhub alone, while the diff can also break lym machine setup and the parse of the shipped language table."
    fix: "In _lym/landing/summary.md, set the line to `**Blast radius:** lym`, the one word that covers `internal/sandboxhub`, `internal/machinesetup`, `internal/machinecli` and `internal/langtable`."
---

The diff makes the removal the board entry asks for.
The kernel items, the restore measurement, the network document and the sandbox's tenting gate are gone,
and the sandbox permit, flag, slug and config write rules are unchanged.
What remains is text the cut left wrong and a change description that does not match the branch.

### [MEDIUM] The deny_body rule is deleted while the guard still ships

**Location:** `pattern/PATTERN-tent-exits.md:12`

**Issue:** `internal/tenting/agentpolicy/grants.yaml:507` still sets `deny_body` to `mcp_servers`, `web_fetch*` and `web_search*`.
`TestAgentPolicy_MatchesTenterLymAgentTestData` compares the whole policy with tenter's copy, so it still holds that list.
The board entry deletes PATTERN text about the removed part only.
The part of the old bullet on URL-sourced blocks did describe only the deleted document.
The scope lens raised the same defect.

### [MEDIUM] ErrNoTentRoute's way forward leads nowhere

**Location:** `internal/githubclient/transport.go:29`

**Issue:** The message tells the reader to set `LYM_GITHUB_API_URL` to the policy's GitHub API route.
The shipped policy's only trusted route is `anthropic`, and its `env.set` does not set the variable.
The deleted document was the one current text that gave the route and the variable's value.

### [MEDIUM] The test executable fix is unaccounted for

**Location:** `_lym/landing/summary.md:36`

**Issue:** Commit 459652443 has no body, and the change description does not mention it.
The board entry expects the gates to pass, and the run's first gate call had three failed tests while its later calls had none,
so keeping the change is reasonable.
I did not read which tests failed.
The fix matches the repository's existing remedy, `lymbin.CopyExecutable` and writes under `syscall.ForkLock`, and it addresses the cause.
Other tests still write executables without the lock; they predate this diff.

### [MEDIUM] Two claims in the change description are false

**Location:** `_lym/landing/summary.md:40`

**Issue:** The description says none of the changed packages' tests was run.
`lym gate report --slug tent-out-2-machine` lists later calls on this branch with 43844 passed and none failed.
The smoke test in `internal/creelcli` requires tier 2, which none of the listed runs covered, so that part of the section stands.
Lines 17-18 say only the deleted document and its tests held the `deny_body` rule, which F1 disproves.

### [LOW] The tenting package comment describes removed code

**Location:** `internal/tenting/tenting.go:14`

**Issue:** Commit 6f505cdba added lines 14 and 27 together with the measurement.
`ShippedAgentPolicy` is deleted, and no caller places an agent cache of its own any more.
The scope lens raised the same defect at MEDIUM; it is comment text alone, so it is LOW here.

### [LOW] The GitHub route clause has no policy and no test behind it

**Location:** `pattern/PATTERN-tent-exits.md:57`

**Issue:** `TestDocPolicyLoads` was the only test of the two routes' `allow` lists, and it read the deleted document.
The Network section now says a hub's policy may add these routes, while this rule still states their content as fact.

### [LOW] The link allowlist entry contradicts the list's comment

**Location:** `internal/lymcwd/docslink_test.go:409`

**Issue:** The entry follows from two rules of the board entry: delete the document, and leave the benchmark record as it is.
So the entry is sound, and the commit's `Loosened-Check:` line names it.
The comment above it describes a list of breaks waiting for a fix, each with an owning task.

### [LOW] The blast radius is too narrow

**Location:** `_lym/landing/summary.md:46`

**Issue:** A mistake in this diff can also break the setup report, the `lym machine` command group or the language table's parse.

## Rejected

- `RowTentSettings` should be folded back into `tentSettings` (scope lens, LOW): a tented start still uses its body, and the board entry leaves the rest of `internal/tenting` for later.
- The `Loosened-Check:` lines name no measured cause: the board entry orders the removed parts' tests deleted, and each removed row checked code that is gone, so no check of remaining behaviour is looser.
- The deleted test files carry no `Loosened-Check:` line: same reason.
- The `two-way` door is wrong: a revert restores the old behaviour, and the diff changes no record format, deletes no data and pushes nothing outward.
- `docs/overview.md` and `docs/hub-view.md` lost needed content with their links: both rewritten sentences are true of the shipped policy and stand without the document.
