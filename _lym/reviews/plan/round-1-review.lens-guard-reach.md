```yaml
lens: guard-reach
outcome: reported
```

Lens guard-reach: for each guard, refusal or branch a card adds, I traced whether a real entry point can reach it, and whether the guarded site recurs on a path the card does not guard.

**Guards checked, reachable or not:**

**Card 3**
- `Hub.board`'s error for a nil `OpenBoard` is reachable only through a `Hub` a test builds by hand, because production `listHubs`/`readHub` set it for every hub that reads. It mirrors the nil `ReadRuns` pattern. No finding.
- `serveBoardFile`'s `namesFile` gate and its 404 are reachable by GET `/h/{s}/b/board.json`. `{file}` is one segment and only names the view lists pass, so no path escape. No finding.

**Card 4**
- **Form over `maxBoardFormBytes` → 422:** reachable with a text area over 1 MiB, read through the size cap.
- **Unknown op → 404:** reachable by a POST to `/h/{s}/board/&lt;other&gt;`.
- **Missing revision, or a revision on a create:** reachable only by a crafted POST, which passes the Origin and cookie checks with the page's cookie. Reachable.
- **Revision check under the write lock:** reachable for every op.
  - `checkExpected` runs inside `boardCriticalSectionRollingBack` (`board.go:189`).
  - `UpsertTaskReporting` (`siblings.go:145`), `PromoteTo` (`board.go:802`), `SetStatusReleasingProject` (`projectrelease.go:23`) and `MoveInQueue` (`queue.go:129`) all go through it, so queue, park, unpark and priority are covered as well.
- **`staleView` in the status rule (removed entry or changed revision):** reachable from a stale page.
- **Refusals carried over:**
  - Release of a task a run holds: no button is drawn for it, but a page drawn before the run took the task can still post it, so it is reachable.
  - Status write on a note, draft of a task with a status, promote of a task: reachable the same way.
- **`release` on a released task answering "nothing to release":** reachable only by a POST carrying the fresh revision of a task with no status, because the panel draws no `Release` there. Reachable by a crafted POST.
- **`upsertFields` refusing an edit that changes nothing:** reachable when every posted digest matches.
- **`park` with both fields, neither, or a project that is not parked:** reachable through the form.
- **`queuePlaceOf` refusing a bad place or a missing anchor, and `MoveInQueue`'s front-task, not-queued and foreign-anchor refusals:** reachable by a crafted POST or a stale page. The operator, with no strand name, passes `MoveInQueue`'s session check.
- **`begin`'s refusal while the server closes → 409:** reachable. `lifecycle.check` sets `closing` on a replaced binary while a child action is still in flight, and a board write arriving then is refused (`lifecycle.go:85-97`).
- **`begin`'s same-key 422:** unreachable for board writes by design, because the key is a counter. No finding.
- **Board unreadable before the write → 422; unreadable after a landed write → 200:** both reachable (a corrupt `board.json`, and the test's `OpenBoard` that answers once and then fails).
- **Dev mode → 403:** reachable. The existing `ServeHTTP` check refuses every POST but `/hubs` (`server.go`), which covers the new route.

**Card 5**
- `serveAuth`'s branch to `layoutPageURL` is reachable through the launcher's `&amp;layout=`. Both names go through `url.PathEscape`, so the address stays on the same origin.
- `refuseLayout`'s new text is reachable from `/h/{s}/l/board` on a hub whose own `view.yaml` lacks Board. It is also reachable from `serveStylesheet`, and in dev mode, where its way forward is wrong (see finding 3).

**Card 6**
- **`refuseRunAgent`:** reachable.
- **`refuseBoardVerb`'s nil-location refusal:** reachable under `--board-path`. The state it guards no longer matters to `open` (see finding 4).
- **`lym board serve` refused as an unknown subcommand:** reachable, because the group's `RunE` is `clihelp.GroupRunE` (`cli.go`, Command).

**Card 9**
- The scan's "a use inside `internal/hubview` must exist" check is reachable: `hubview/run.go:157` holds an `http.Server` literal.
- Failure outside `internal/hubview`: reachable through the planted sources.
- `tools` exists, so the walk's roots are valid.

**Card 10**
- The session-id dedupe is reachable: a Landing or Cancelling run holds both its tag and its branch.
- The finding for a directory that does not decode is reachable.
- `Live`/`liveRuns`: what it does for an in-flight slug with no branch in `src.Branches` is unspecified, and that state is reachable (finding 1).
- Undated count: reachable.

**Card 11:** the live and landed lists repeat the double source without card 10's guard (finding 2).

**Cards 12 and 13**
- `readCosts`' error for a nil `ReadCosts`: test-only, as `Hub.board`'s is.
- `costWindow`'s fallback to 14, the costs-error panel (`Open`'s origin fetch fails), "tag outside the window", "no run picked", and the `per100Lines` gate: all reachable.

**Findings**

1. **LOW / design** — `_lym/plan/10-cost-by-day.md` (Intent, `liveRuns`).
   - `liveRuns` names no outcome for a live slug with no records branch in `src.Branches`, or for a branch with no usage directory or run record yet.
   - Both states are reachable. `readCosts` passes every in-flight run, and `inFlightStates` includes `Starting` (`internal/hubview/runs.go:15-16`), before the pair's branch or the bootstrap's `WriteRunUsage` (`internal/loomcli/sharedbootstrap.go:246`) exists.
   - `FilesInDirAtRevision` returns nil with no error for a missing directory (`internal/gitrepo/blobread.go:181`). A `readRunUsage`-style read therefore yields a "no run record" finding, which `CostFacts` does not carry, so the run silently drops from `cost-live`.
   - Fix: state that a slug absent from `Branches`, or with no run record yet, shows as a live run at $0 with no finding.
2. **LOW / consistency** — `_lym/plan/11-cost-per-run.md` (Intent, `Runs` and `Live`).
   - Card 10 guards a session that both a pair's branch and its tag hold against counting twice in `Days`.
   - Card 11 builds `Runs` from the tags and `Live` from `CostOptions.Live` with no such guard.
   - A run in `Landing` or `Cancelling` (`internal/hubview/runs.go:16`) whose archive tag already exists then appears in both `cost-landed` and `cost-live`.
   - Fix: leave out of `Live` a slug whose tag is in the window, or say that both list it.
3. **LOW / consistency** — `_lym/plan/05-open-at-a-layout.md` (`refuseLayout`).
   - The new text names `lym config view` from the prime as the way forward.
   - `refuseLayout` is also reached in dev mode, where the layouts come from the dev directory's `view.yaml` (`loadLayouts`, `internal/hubview/pages.go:199-230`, which gives dev mode its own way forward).
   - It is also reached from `serveStylesheet`. The dev-mode path gets a wrong way forward.
   - Fix: pass `dev` and name the dev file there, as `loadLayouts` does.
4. **NIT / design** — `_lym/plan/06-retire-board-server.md` (The verb, `refuseBoardVerb`).
   - The nil-location refusal stays reachable under `--board-path`, and its message says open needs the hub's board config.
   - After this card, `open` calls `viewcli.Open`, which resolves the hub from the working directory (`internal/viewcli/open.go`, `resolveWorkingHub`) and never reads boardcli's config.
   - The guarded state no longer blocks anything the verb needs.
   - Fix: reword its rationale, or drop it and let `Open`'s own resolution refuse.

Tool calls:
1. `board.go` lines 170-195, and the critical-section callers in `siblings.go`, `projectrelease.go` and `queue.go`: to confirm the revision check covers every write method. My context had only the line number of `checkExpected`.
2. boardcli `Command`'s group `RunE`, the `tools` directory, and the callers of `WriteRunUsage`: to confirm the unknown-subcommand refusal, the scan's roots, and when a live run first has a run record.
3. gitrepo `FilesInDirAtRevision`: to learn what a missing usage directory returns.
4. hubview `inFlightStates`: to learn which run states `readCosts` passes as live.

I created no throwaway repository.
