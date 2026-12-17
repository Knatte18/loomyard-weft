---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/sandboxhub/sandboxhub.go:57
    summary: The second alternative of RunMayWrite's way forward tells the operator to run lym creel inbox in the hub container path, where no lym verb resolves, since the container is no git worktree.
    fix: "In RunMayWrite's refusal (internal/sandboxhub/sandboxhub.go:55-59), replace `and runs lym creel inbox in %s once` with `and runs lym creel inbox once in a worktree of %s`, keeping hubPath as its argument. Update the SecondCloneOfAListedSandbox row of TestRunMayWrite (internal/sandboxhub/sandboxhub_test.go) to the new literal: `... and runs lym creel inbox once in a worktree of ` + secondClone + `, since no lym verb removes a hub ...`."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/sandboxhub/judge.go:93
    summary: Judge's new pass-through matches every hubregistry.ErrUnresolved, so a target sandbox shortname that no hub records loses the judge's own way forward and gets only the record's "run lym creel inbox in that hub once", a step in the target hub that the refused run session cannot take; the goal asks to change only the shared-shortname refusal.
    fix: "Make Judge's HubPathErr pass-through (internal/sandboxhub/judge.go:92-95) cover the shared-shortname refusal alone. Add an exported sentinel in internal/hubregistry/hubregistry.go, such as `ErrSharedShortname`, that only Records.Lookup's default case matches, while still matching ErrUnresolved. unresolvedError is a string type today, so give it a field that says which case it is, or add a second error type whose Is matches both sentinels. In Judge, test errors.Is(facts.HubPathErr, hubregistry.ErrSharedShortname) in place of ErrUnresolved, so the zero-hub case falls through to the existing branch that appends `way forward: name a hub this machine records under that shortname`. Leave judgeCaller's ErrUnresolved branch as it is: there the zero-hub text refers to the caller's own hub and fits. Fix the comment above the branch so that it names only the several-hubs case."
  - id: F3
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/slackengine/keeper.go:216
    summary: The keeper's hub-held refusal names only the other hub's path, not this hub's own path, so it does not name both paths of the clash, as the goal and the commit message's claim that every such refusal names the clashing paths require.
    fix: "In channelKeeper.adopt's heldByHubPrefix case (internal/slackengine/keeper.go:216-220), name this hub's path as well, e.g. `the channel %s (%s) is held by the hub %s, which records the same shortname %q as this hub %s; ...`, with k.geom.HubPath as the added argument. The keeper_test.go row ChannelOfTheSecondHubsMap checks a substring of the way forward, which this change leaves alone."
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:41
    summary: "The change description's blast radius `hubregistry` names less than the diff can break: it changes refusal texts in sandboxhub, peercli, slackengine and hubview, and changes sandboxhub.Judge's error handling."
    fix: "In _lym/landing/summary.md's `## Merge danger` section, change the `**Blast radius:**` line to `**Blast radius:** refusals`."
---

The diff does what the goal asks.
The shared-shortname refusal is now one text in `hubregistry`.
It names the paths, says the operator deletes or moves each other hub's directory from a shell outside any lym session, and says no lym verb clears the clash.
`lym fabric shortname` refuses to change a recorded shortname (`internal/fabriccli/shortname.go:45`), and no verb removes a hub, so that claim holds.
"A hub whose directory is gone no longer counts" holds at each refusing site: `Live` drops an entry whose Bolt record no longer reads its shortname, and hubview, peercli and the keeper all list hubs through `Live`.
`RunMayWrite`'s premise of two hubs is true at its branch: `hubPath` reads `target`, and a live entry for it would have made `Lookup` refuse first.
No agent gains a delete path, and no verb is added.

Tests: the `hubregistry` shared row, the `TestRunMayWrite` rows and the keeper row would each fail if their wording were reverted.
No test reaches the hub view page, the peer link's shared-name refusal or the judge's pass-through branches.
Under the test-economy rule, a missing test for a single refusal is no finding.
`docs/hub-view.md` states only the 409 status, which is unchanged.

### [MEDIUM] RunMayWrite's way forward runs lym creel inbox in the hub container

**Location:** internal/sandboxhub/sandboxhub.go:57

**Issue:** The refusal says the operator "runs lym creel inbox in <hubPath> once".
`hubPath` is the hub container, for example `/home/knatte/Code/loomyard-LYMHUB`, which holds no `.git`.
`lymcwd`'s `resolveCore` starts from `gitWorktreeRoot(cwd)`, so a lym verb run there does not resolve.
The step, followed as written, fails.
The fork raised this as a NIT it had not confirmed; the container's lack of a `.git` confirms it.

### [LOW] Judge's pass-through also drops the way forward for a target no hub records

**Location:** internal/sandboxhub/judge.go:93

**Issue:** `hubregistry.ErrUnresolved` covers both the no-hub and the several-hubs refusal of `Records.Lookup` (`hubregistry.go:151-153`).
For a listed sandbox whose shortname no hub records, the run session now reads only "run lym creel inbox in that hub once".
That step belongs to the target hub, not to the session.
The judge's own step for that case, "name a hub this machine records under that shortname", is gone.
The goal scopes the change to refusals of a shortname that two hubs read.

### [LOW] The keeper's hub-held refusal names only one of the clashing paths

**Location:** internal/slackengine/keeper.go:216

**Issue:** The text names the other hub's path through `strings.TrimPrefix(holder, heldByHubPrefix)` but never `k.geom.HubPath`.
It then tells the operator to keep "the hub in use" without saying which two hubs clash.
The goal asks for "which paths clash", and commit e5e442d claims "Every such refusal now names the clashing paths".

### [LOW] The blast radius names one package of the five the diff changes

**Location:** _lym/landing/summary.md:41

**Issue:** `**Blast radius:** hubregistry` leaves out the sandbox judge's changed error path and the refusal texts of peer link, the Slack keeper and the hub view, all of which a wrong change breaks.
The door, `two-way`, is right: the diff changes message text and one error branch, and no record format, config meaning, deletion or outward push.

## Rejected

- code-scope F1 (judge.go zero-hub pass-through, LOW scope) is the same defect as code-correctness F1; it is merged into F2.
- The hub view page omits "the operator" and "outside any lym session". The page is read by the operator in a browser, so it is not raised.
- The `viewcli` `refuseWithoutPrime` text still says "remove the extra clone if it is not used". It refuses a hub whose prime worktree does not resolve, not a shared shortname, so it is outside the goal.
