---
verdict: BLOCKING
findings:
  - id: F6
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md:328
    summary: "D15's bound still lets an old dev-mode tab act after the switch back: D2's policy (line 84) states no frame-ancestors, so the tab's script can frame the new server, which is same-site and gets the Strict cookie, and have the operator click a real button, whose POST carries the server's own Origin."
    fix: "In D2, state that the Content-Security-Policy of every response carries `frame-ancestors 'none'`, and spell out the rest of the policy so nothing is left to default: `default-src 'none'; script-src 'self'; style-src 'self'; connect-src 'self'; base-uri 'none'; form-action 'self'; frame-ancestors 'none'`. `frame-ancestors` does not fall back to `default-src`, so it must be named; the board server's policy in `internal/boardserve/server.go` already carries it, and D12 removes that server. In D15's Bound, add beside the foreign-Origin sentence that the old tab cannot frame the new server's pages either, because of that directive. Extend the D2 tier0 acceptance bullet so every response is checked for `frame-ancestors 'none'`."
  - id: F7
    carries: F5
    severity: LOW
    class: design
    location: _lym/discussion/decision-record.md:241
    summary: "D9's anchor wait watches only the hub owner's view-action records, but the same EndDobbies call ends the owner of every local beam in a prime move, and the beam's owner in a beam move; D1 (line 66) also says a hung child can be ended by D9's end action or a teardown, which is false for the autonomy setter's child."
    fix: "In D9, make the anchor move wait until no owner it is about to end holds a live view-action record: the hub owner and each local beam's slug for the prime, and the beam's slug for a beam move (`dobbyWorktrees` in `internal/fabriccli/anchor.go` lists those worktrees). Change Scope's In line from the move of the prime to the anchor move, and extend the D9 tier1 anchor bullet with a record under a beam's slug. In D1, limit the hung-child sentence to D9 children, and state the way forward for a hung autonomy-setter child, which registers in no runproc directory and has no end action, for example that the closing 409 names its process."
prior:
  - id: F1
    status: resolved
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: open
---

### [BLOCKING] An old dev-mode tab can clickjack the server that replaces it

**Location:** `_lym/discussion/decision-record.md:328`, with the policy at `_lym/discussion/decision-record.md:84`

**Issue:** D15 keeps the two modes on separate ports so that a script left in an old dev-mode tab posts with a foreign Origin.
That stops the script's own POSTs, but not a POST the operator makes for it.
The script can put the new server's page in a frame: both are `127.0.0.1`, so they are same-site and the `SameSite=Strict` cookie is sent.
D2 names only script and style sources, no CORS header and the cookie, and none of these stops framing.
The script can try loopback ports to find the new one.
A click the operator makes on the framed page, placed under the old tab's own content, is a POST with the server's Origin and a valid cookie.
The tenting switch, the autonomy switch and `pr-continue` are one-click actions.
The dev directory's writer may be a tented run agent, which cannot reach loopback by any other route.
This rests on the CSP and cookie specifications; no browser was driven.

### [LOW] Carried F5: actions in flight can still be cut or left without a way forward

**Location:** `_lym/discussion/decision-record.md:241`, with D1 at `_lym/discussion/decision-record.md:66`

**Issue:** `moveAnchor` calls `EndDobbies` over the prime and every local beam for a prime move,
and `EndDobbies` runs `runproc.EndSparing` on each of those owners, sparing only the push, sync and orch roles.
D9 registers a run verb's child under the run's owner, so a child under a beam's slug is ended without any wait.
Separately, D9 says the autonomy setter's child registers nowhere,
so neither the end action nor a teardown that D1 names can end it while a closing server answers 409.

## Rejected

- Focus, hub path to prime: `primeOfHub` takes the hub container and returns `lymcwd.NamedWorktree(hub, primeName)` with no further check after `fabricengine.PrimeName`. Not a defect.
- Focus, account windows: `hubgeom.ReadAccountOverview` exists, `AccountUsage` carries `Windows`, and the read needs no import of `claudeengine`. Not a defect.
- Focus, state kept across a fresh serve: a serve without `--dev` takes only unmarked hub paths from a dev-mode server, so no handed path reaches a D9 child. Not a defect.
- Focus, hold and idle exit: D1 covers the autonomy setter and board writes and puts the check and an action's start under one lock. D9's bound is a named constant with a stated expiry action.
- Not raised, below BLOCKING in an incremental round: D1's replacement bullet wants a child's refusal still shown after the re-exec, but the state file D1 lists holds no outcome, and the re-exec follows the child's end. The plan must persist outcomes or the bullet cannot be met.
- Not raised, on an unchanged hunk: D4 refreshes each panel every five seconds and no decision keeps an open answer or board edit form, or its typed text, across that swap.
