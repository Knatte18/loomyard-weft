---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/tenting/tenting.go#forAgent
    summary: Inside a tent, forAgent still fills login_file with the account's real login file, which the session's private home hides, so tenter refuses every nested start (lym gate test, card-verify, Verify lines); commit 8210e3e changed the hub test's nested account to the stand-in instead of fixing the code, which masks the break.
    fix: "In internal/tenting/tenting.go forAgent, in the branch that fills the account placeholders, when Inside() is true fill values[PlaceholderLoginFile] with a regular file that exists inside the session instead of resolved.LoginFile: create an empty file beside the empty account directory, in the same lymtemp.SessionDir(root, sessionOwner) directory emptyAccountDir uses (return its path from emptyAccountDir or a sibling helper), so the sweep bounds its life too; update forAgent's doc comment to say so. Then in internal/tenting/agentpolicy_hub_linux_test.go TestAgentPolicy_CodeATaskSessionStartsWritesTheWorktreeAndNotTheAccount, drop the `nested` account and its comment and pass `account` (the production shape, whose LoginFile is the real login outside every grant) to ForAgentUnder again. Unverified: that a nested start never reads login_file (tenter's docs/nested-starts.md says a nested start serves no proxy, and the route is the only reader in the policy); and that the reverted test fails without the code fix, which commit 8210e3e's message suggests but no recorded run shows."
  - id: F2
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: docs/research/tent-grants-by-tool-query.md:3
    summary: "The change acts on the study tent-grants-by-tool-query (its What-breaks item 1, require the private-places tenter and take its policy copy, and a read-only grant on a tool's host package cache, here ~/.nuget/packages), yet the preamble and the index entry still say nothing has acted on it, against PATTERN-research-preamble."
    fix: "In docs/research/tent-grants-by-tool-query.md, change only the preamble's outcome (status stays open, since the fixed system read and the other languages' caches are not built) to name what this change took: tenter v0.13.0's private /tmp and home in the shipped agent policy, the nested start's own temp dir under the session's /tmp, and the read-only ~/.nuget/packages grant. In docs/research/README.md, change the entry's `Outcome:` line under tent-grants-by-tool-query to the same text, opening with `open;`. Leave the rest of the report as it is."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/tenting/tenting.go#forAgent
    summary: A hub whose approved _tenter/grants.yaml predates this change still declares the tmpdir placeholder; lym no longer fills it, so every session start fails with tenter's bare unfilled-placeholder refusal, which tells the operator to pass --set, instead of the outdated-policy way forward lym gives for the account placeholders.
    fix: "In internal/tenting/tenting.go forAgent, right after readGrantsSections, refuse a policy that declares the removed placeholder: add an unexported constant for its name (`tmpdir`) and, when declared holds it, return an error naming confinement.GrantsFile(), the placeholder and `way forward: ` + confinement.OutdatedAgentPolicyWayForward(), as the account_dir-without-login_file refusal does. Add one row to TestForAgent in internal/tenting/tenting_test.go whose grants declare `tmpdir: {kind: dir}` and that expects that error."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:38
    summary: The change description calls the door two-way, but the diff changes the shipped policy format that hubs copy into _tenter/ and tenter reads, and a revert of the landing commit does not undo a hub's recopied policy, whose private section the reverted tenter v0.11.0 refuses.
    fix: "In _lym/landing/summary.md, change the line `**Door:** two-way` to `**Door:** one-way`."
---

### [BLOCKING] Nested starts from a tented session are refused over a hidden login file

**Location:** `internal/tenting/tenting.go#forAgent`

**Issue:** Inside a tent, `forAgent` sets `values[PlaceholderLoginFile] = resolved.LoginFile`.
In production that value comes from `claudeengine.tentAccountOf` (`internal/shuttleengine/claudeengine/tentconfig.go:82`): `filepath.Join(confined.LoginDir, credentialsFileName)`, the account's real login under the host home.
The policy says no grant reaches it (`grants.yaml:73`), and under v0.13.0 the session's home is a private tmpfs that holds only what the grants name, so the path is absent inside the session.
tenter's `checkPlaceholderValue` (`tenter@v0.13.0/internal/grants/placeholders.go:238`) refuses a `kind: file` value that does not resolve.
So every code run a tented session asks for (`lym gate test`, `lym gate card-verify`, a Verify line, Drift) is refused, and that is the path the decision record's second amendment bumps to v0.13.0 to keep working.
The hub test hit the same refusal through the private `/tmp`, and commit `8210e3e` fixed the test by swapping in the stand-in login (`agentpolicy_hub_linux_test.go:134-135`), so the test no longer uses the account shape production passes.

### [BLOCKING] Research study preamble left stale

**Location:** `docs/research/tent-grants-by-tool-query.md:3`

**Issue:** `PATTERN-research-preamble` says a change that acts on a study updates the report's preamble and its index entry in the same change.
This diff does what the study's "What breaks" item 1 names ("require v0.12.0 and take its policy copy", here at v0.13.0) and adds a read-only package-cache grant of the kind its third access kind describes.
The preamble's `outcome` and the `docs/research/README.md` entry still read "open; nothing has yet acted on the study."

### [MEDIUM] An outdated hub policy gets no way forward

**Location:** `internal/tenting/tenting.go#forAgent`

**Issue:** Before this change lym filled `tmpdir` in every policy that declared it.
A hub's approved `_tenter/grants.yaml` is copied by the operator, so a hub keeps the old copy until someone recopies it.
On such a hub `forAgent` now leaves `tmpdir` unfilled, and tenter refuses with its unfilled-placeholder message, which points at a `--set` the operator cannot give.
lym already refuses another outdated-policy shape (`account_dir` without `login_file`) with `OutdatedAgentPolicyWayForward`.

### [MEDIUM] Merge-danger door called two-way

**Location:** `_lym/landing/summary.md:38`

**Issue:** The description itself says a hub must copy the new policy into `_tenter/` and approve it again.
Once a hub has done so, reverting the landing commit brings back tenter v0.11.0, which refuses the `private` section, and the revert does not restore the hub's policy file.
The final-summary spec calls the door one-way for a format another binary reads that a revert does not undo.

## Rejected

- Unrequested scope: every hunk traces to a goal point or is forced by one (code-scope lens); no finding.
- The board entry's MSBuild `/tmp` grant example: the base `grants.yaml` holds no such grant, so nothing is left to remove.
- `docs/research/tent-grants-by-tool-query.md:381-393` still says "require v0.12.0" and describes `${tmpdir}`: the report body is a dated record that the preamble rule says to leave as it was; only the preamble is raised (F2).
- The commit `8210e3e` message names no production defect: it is covered by F1, and the task is no bug fix, so no `Root-Cause:` trailer is required.
- The policy file against tenter's v0.13.0 fixture: identical once comments are stripped; no finding.
- go.mod and go.sum: tenter is at v0.13.0 as the second amendment asks, and the `go.mod` hash is unchanged from v0.11.0's, which is consistent with an unchanged module file.
