---
verdict: BLOCKING
findings:
  - id: F12
    severity: BLOCKING
    class: scope
    location: "_lym/plan/07-viewcli-verbs.md#Command"
    summary: "No card calls proc.ReapInheritedChildren, although the view server re-execs itself. PATTERN-child-processes and D1 both require the new image to call it before it starts a child. The server does start one in this part, since PrimeOfHub reaches fabricengine.PrimeName, whose listing runs git on a reftable repository (internal/fabricengine/worktreelist.go:25-29)."
    fix: "In card 7's `serve` paragraph, state that `serve` calls `proc.ReapInheritedChildren` before `hubview.Run`, and so before anything starts a child, per PATTERN-child-processes; a failure is logged through `internal/logger` and `serve` goes on. Add `internal/proc#ReapInheritedChildren` to card 7's `**Uses:**`. Card 7's cli-cobra deviation line already names `proc`."
  - id: F13
    severity: BLOCKING
    class: design
    location: "_lym/plan/07-viewcli-verbs.md#TestViewServe_HoldsOneServerAndEndsIdle"
    summary: "The tier1 test runs its first server with a real 3 s idle bound and expects `open` and a second `serve` to happen inside it. The second serve first waits `LockWait` for the lock. No card gives that value, and the board server it is modelled on uses 5 s (internal/boardserve/run.go:28). With 5 s the first server exits during the wait, the second takes the lock and serves for 30 minutes, and the test hangs. A shorter wait still leaves the test depending on a loaded machine finishing inside 3 s, against PATTERN-test-speed."
    fix: "In card 7's `TestViewServe_HoldsOneServerAndEndsIdle` paragraph, start the server with `--idle-bound 10s`. From the moment the state file appears, the test sends the server an authorized request every second (`GET /` with the cookie `hubview.CookieName(port)` set to the state file's token, at `127.0.0.1:<port>`). It keeps sending while it runs `lym view open` and the second `lym view serve`. Once the second serve is refused, it stops sending and waits for the first server to end, within a generous deadline of a minute. This holds whatever `LockWait` is. Also state `serve`'s production `LockWait` in card 7, beside the idle bound."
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
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
---

# Plan review, round 2

All eleven round 1 findings are resolved in the changed cards.

F12 and F13 sit in a changed file but not on a changed hunk, which the incremental rule does not allow for a new finding.
Each breaks a listed constraint, and the constraint wins over that rule.

### [BLOCKING] The re-exec'd view server never reaps inherited children

**Location:** `_lym/plan/07-viewcli-verbs.md`, the `serve` paragraph; card 5 holds the re-exec.

**Issue:** PATTERN-child-processes says a process that re-execs itself calls `proc.ReapInheritedChildren` before it starts a child.
D1 repeats it for this server, and the part takes D1 bar only the action holds, the closing 409 and the hung child's pid.
Neither card 5 nor card 7 names the call.
`internal/orchcli/watch.go` and `internal/beamcli/cli.go` make it after their own re-exec.
A request whose git child is running at the exec leaves that child with no waiter in the new image.

### [BLOCKING] The serve test depends on real time and can hang

**Location:** `_lym/plan/07-viewcli-verbs.md`, `TestViewServe_HoldsOneServerAndEndsIdle`.

**Issue:** `lym view open` posts its hub, and the second `serve` starts right after.
The watch loop ends the first server at its first wake 3 s after that post.
A second serve that waits 5 s for the lock therefore acquires it.
It runs without `--idle-bound`, so nothing ends it before the test's timeout.

## Focus answers

- Filter: it holds through the click, the body swap, the pushed URL, the reload and the tile refresh.
  Cards 3 and 4 assert the link attributes and the tile's `hx-get`.
  No row asserts that the panel route hands `hubs=unreadable` on as `Query`, which the rubric does not count as a finding.
- `PanelRequest`: it carries what the filter URLs need, and `l`, `w` and `h` are kept out of `Query`.
- Routes: the shortname lookup runs before every `/h/<shortname>...` route, so no route reads a zero `ConfigDirs`.
- Lifecycle: a first start, an idle exit and a re-exec keep the handed list and meet `open`'s readiness check.
- htmx: read in the unminified `htmx.js` 2.0.4 from unpkg.
  The first-match order of `responseHandling`, the full-page swap into `body` and `detail.successful` behave as card 4 says.
  No fact is left unconfirmed.

## Rejected

Seen outside the changed hunks and below BLOCKING, so not raised in this incremental round.

- MEDIUM, cards 5 and 7: card 7 says the server log's first line holds the pid.
  Card 5 never truncates `server.log` and logs the pid only after the bind, and card 7 appends to it.
  The refusal can therefore send the operator to end a process by a long-dead pid.
- MEDIUM, cards 3 and 4: a later layout with a duplicate segment is never validated through a route, which finds the first.
  An empty name gives a tab URL `/h/<shortname>/l/` that matches no route.
  `layouts: []` leaves `/h/<shortname>` no first layout to redirect to.
- LOW, card 7: `lymcwd.Resolve` accepts any git worktree, so `open` in a plain clone starts the server before `/hubs` refuses.
- LOW, card 5: `hardenFile`, its Windows DACL included, is copied from `internal/boardserve` instead of shared.
- NIT, card 2: `view` sorts before `weaver` and `webster`, not last; `configreg.Modules` sorts, so nothing breaks.
