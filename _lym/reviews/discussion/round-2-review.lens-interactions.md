```yaml
lens: interactions
outcome: reported
```

Interactions lens: I checked the pairs of decisions that act on the same state, then each acceptance criterion and constraint against the decisions it touches.

**Pairs checked:**
- D1 re-exec with D9 child verbs: holds. The re-exec is held while a child runs, and D1's tier1 criterion covers it.
- D1 idle exit with D9's child bound: broken. D1 lets a child hold the exit only up to D9's bound, and D9 never says what happens when that bound passes. Either the child is killed mid-verb, or it outlives its waiter against D1's own rule (F-A).
- D1 re-exec hold with D10's in-process autonomy setter and D12's in-process board writes: broken. The hold covers only D9 child verbs (F-B).
- D1 fresh serve (same port, kept hub paths) with D15's mode switch and D2's cookie: broken. An old dev-mode tab's script keeps acting against the next server (F-C).
- D3 `/hubs` with D15 dev mode and D1's kept hub paths: broken. A path posted in dev mode outlives dev mode (F-D).
- D1 dev directory in the state file with D15: holds. A re-exec keeps the directory.
- D15's server end with D9 children: holds. It waits as D1's re-exec waits.
- D4's `view.layouts` with D15's dev layouts: holds, since D15 states the override. D4's validation still refuses a dev layout naming a panel a part has not shipped.
- D4's template with D16's parts: holds. Each part ships only its own layouts, and the D16 Review criterion checks part 1.
- D2's Origin rule with D3's POST from `lym view open` (a CLI client): holds. D3 states that open sends the cookie and the server's own Origin.
- D2's Host check with D1's kept port: holds.
- D8's `gate.farm.enabled` write with D9's environment drop and `hubWriteRefusal`: holds. Gate is hub-wide (`internal/configreg/configreg.go:173`), the write runs from the prime, and an empty strand passes (`internal/configcli/hubwide.go:80-108`).
- D8's `beam.gate_host` write with D10's autonomy setter on the same beam module of the prime: holds. Each is a separate `lym config beam --set` child, and the autonomy lock covers only its own read and write.
- D9's runproc registration with D1's server, which is in no hub's runproc: holds. A teardown ends the child, and the server's wait sees it end.
- D9's runproc record removal with D1 re-exec: holds, since the re-exec waits for children to end.
- D11's A1 actions with D3's owner-machine disable and D9's run-worktree child: holds.
- D15's POST refusal with D8, D10 and D12: holds while the dev server runs. Every switch and board write is a POST.
- D12's board server removal with D1's citation "as `lym board serve` does": holds. `refuseRunAgent` stays in `internal/boardcli/serveopen.go` for `lym board open`.
- PATTERN-hub-view's scan criterion with D16 part 3: holds. Only `internal/boardserve/run.go` starts an `http.Server` today, and part 3 removes it.
- D1, D2, D3, D8, D9, D10 and D15 acceptance criteria against their decisions: consistent, apart from the gaps above, which no criterion covers.

**Findings:**

F-A
- severity: MEDIUM, class: design
- location: `_lym/discussion/decision-record.md:210` (D9 "waited on with a bound"), together with `:56-57` (D1)
- summary: D1 lets a running child hold the idle exit "at most for D9's child bound", and says no child outlives the goroutine that waits on it. D9 names a bound but not what happens when it runs out.
  - If the bound kills the child's process group, then a `lym config` hub-wide write (commit and push in Bolt) or `lym loom decision add` (commit) can be cut mid-commit.
  - If the bound only stops waiting, the child outlives its waiter, and the idle exit leaves it unreaped and its runproc record never removed (D9 `:214`).
  - The fix states which one happens, and how the record and the item's display end.
- evidence: `decision-record.md:51-57, 210-214`; `internal/configcli/configcli.go:775` (a hub-wide write commits and pushes).

F-B
- severity: MEDIUM, class: design
- location: `_lym/discussion/decision-record.md:51` (D1's re-exec hold)
- summary: D1 holds the re-exec only "while any D9 child verb runs". Two actions are not D9 child verbs: D10's in-process autonomy setter, which holds `autonomy-set.lock` and waits on its own `lym config` child, and D12's in-process board writes, which work under the board write lock.
  - A binary replacement during either one execs over it.
  - The setter's child is orphaned, its refusal or read-back is lost, and the bar refresh is never asked for.
  - A board write is cut between its write and its commit, and no 409 or 422 is shown.
  - The idle exit's "no child verb runs" has the same gap.
- evidence: `decision-record.md:51-57, 199-200, 230-234, 254-255`; `internal/beamcli/autonomytoggle.go:104-129`; `internal/beamcli/dobbydeps.go:1053-1061` (the dobby holds on its carrier's whole state, not only on children).

F-C
- severity: BLOCKING, class: design
- location: `_lym/discussion/decision-record.md:284-290` (D15 mode switch and bound)
- summary: D15's guard "a server in dev mode refuses every POST" does not survive D15's own mode switch, together with D1 and D2.
  1. `lym view open` without `--dev` ends the dev server and starts a fresh one.
  2. D1 binds the fresh server on the port its state file names when that port is free, which it is, since the old server just ended. The tab's origin `127.0.0.1:<port>` is therefore unchanged.
  3. D15 says old pages only show D1's mark; nothing closes a dev-mode tab or stops its script.
  4. The operator's `/auth` sets the new token cookie for `127.0.0.1`, and the browser shares that cookie with the still-open dev-mode tab.
  5. That tab's script, written by any dev directory writer, tented or not, now sends POSTs with the server's own Origin and a valid cookie to a non-dev server, which runs every D9 action and D12 board write.
- What breaks: the dev bound promises that no action runs from a dev directory writer, and the record's decisions break that promise.
- fix: D15 bounds the switch out of dev mode, for example: never reuse a dev server's port for a non-dev server, or rotate the cookie name per server so an old tab carries no cookie the new server accepts. Add an acceptance criterion for it.
- evidence: `decision-record.md:45` (port reuse), `:69-73` (cookie, Origin), `:284-291` (switch, mark, POST refusal).

F-D
- severity: BLOCKING, class: design
- location: `_lym/discussion/decision-record.md:290-291` (D15: "a script that posts to `/hubs` hands a path, which lets through no more than D3 says")
- summary: D15 leaves `/hubs` open in dev mode, and D1 `:47` keeps every handed path that passes D3's check in the state file across a fresh serve. A path a dev-directory script hands therefore outlives dev mode.
  - A tented writer can build a directory that resolves through `lymcwd.ResolveWorktree` and holds a Bolt record with a shortname, for example inside its own worktree.
  - After the switch back, that directory is a listed hub of the non-dev server, and D3 `:106` and D9 run the operator's clicked child verbs in its "prime".
  - One example: `lym config gate --set`, a hub-wide write that commits and pushes from that directory (`configcli.go:775`).
- What breaks: D15's "no action runs" bound for dev mode no longer holds once dev mode ends, because its `/hubs` exception outlives it through D1's kept paths.
- fix: refuse `/hubs` in dev mode too, since `open` hands its path before the dev server matters, or have a fresh non-dev serve drop the paths a dev server took in.
- evidence: `decision-record.md:47, 97-106, 288-291`.

**Tool calls:**
1. Searched `internal/` and `cmd/` for production `http.Server`, `http.Serve` and `ListenAndServe` uses, to check the PATTERN-hub-view scan criterion against D16's part order. My context did not list the existing HTTP servers.
2. Searched `internal/githubclient` and every `net.Listen` and `.Serve(` user, to confirm that the githubclient hits were comments and that no other production package starts an `http.Server`.

I created no throwaway repositories.
