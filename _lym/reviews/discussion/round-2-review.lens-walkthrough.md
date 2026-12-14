```yaml
lens: walkthrough
outcome: reported
```

My lens was walkthrough: run each decision end to end on one concrete case and check the end state against the decision's stated purpose.

**Walkthrough list**
- D1, case `lym view open` from an operator shell with no server running: spawn, state file, POST `/hubs`, launcher, `/auth`, layout. The flow holds, but the `/hubs` hand-off feeds D3's broken resolve step (finding 2).
- D1, case binary replaced while idle: the server re-execs, the new image rebinds the port the state file names and keeps the token. Purpose met.
- D2, case launcher `file://` page → `/auth?token&hub` → cookie set on the top-level navigation → same-origin script → layout. Purpose met. NIT: "every request needs the cookie" literally refuses `/auth`, whose request has no cookie yet; the exception is unstated (not raised).
- D3, case a recorded hub path from `hubregistry` `Live` plus a hub path handed by `open`, resolved through `lymcwd.ResolveWorktree`: **broken** (finding 2).
- D4, case two hubs reading one shortname, with `open` run from the unrecorded clone: `/auth` lands on `/h/<shortname>`, which answers the refusal naming both paths. Matches the decision's stated rule.
- D5 and D6, case one held slot, one queue ticket with the new worktree field, and one farm holder in the listener's mirrored queue report: rows render and the duplicate collapses on the worktree root. Purpose met.
- D7, case a local run past its median: full amber bar with the overrun. Purpose met.
- D8, case farm switch off: the child `lym config gate --set farm.enabled=false` runs from the prime. The gate module is hub-wide (`configreg.go:173`) and `farm.enabled` is a guard key, so the write lands in the hub file and the listener drains (`farmdoc.go:128`). Purpose met.
- D8, case placement picker `farm-first`: the child `lym config beam --set gate_host=farm-first` runs in the prime, and `LookupGateHost` reads up the chain to the prime. Purpose met.
- D9, case answering a parent ask: the child gets an environment with no strand variable, and `parentAnswerCallerRefusal` passes `caller == ""` (`parentreview.go:136`). Purpose met.
- D10, case autonomy click: the moved `setAutonomy` takes the CLI layer's location and runs its `lym config beam` child under the per-worktree lock. Purpose met.
- D10, case tenting off: `--layer default` from the prime. Purpose met.
- D11, case a halt the operator settles: A1 with its actions. Purpose met.
- D12, case a park write: in process, under the board's write lock. The board server reads no strand name (no `StrandName` or `Getenv` in `internal/boardserve`), so the identity matches today's writes. Purpose met.
- D15, case `open --dev` then `open` without `--dev` while a dev-mode tab stays open: **broken** (finding 1).
- D16, case part 1 alone: the template ships only Now. Purpose met.

**Findings**

1. BLOCKING, design, `_lym/discussion/decision-record.md:285` (D15). D15's bound says a dev directory's script cannot act, and that bound fails once the server switches back from dev mode.
   - The operator runs `lym view open` without `--dev`. The dev server ends and a fresh serve binds the port its state file names (D1:45) with a new token.
   - The operator's `/auth` visit replaces the one `127.0.0.1` cookie. The browser sends that cookie to every port (D2:85).
   - A dev-served script still loaded in an open tab of origin `127.0.0.1:<port>` now sends POSTs that carry the valid cookie, the right Host and its own Origin, which is now the non-dev server's.
   - So it runs every D9 action and every D12 board write. D15's "refuses every POST" protects only while the dev server runs.
   - The writer that bound names includes a tented run agent.
   - Evidence: decision-record.md:45, 85, 285 and 290.

2. BLOCKING, design, `_lym/discussion/decision-record.md:100` (D3). D3 hands `lymcwd.ResolveWorktree` a hub path, and that function resolves only a git worktree root.
   - `ResolveWorktree` calls `resolveCore`, whose first step is `gitWorktreeRoot(cwd)` (`internal/lymcwd/lymcwd.go:93-94` and `:121`). Its doc says its input is a worktree root.
   - `hubregistry` `Live` yields hub paths, and `open` hands "the path of the hub" (D1:40). `Location` keeps `HubPath` apart from the worktree root, so a hub container is not a worktree.
   - The resolve step therefore fails or resolves the wrong tree for every hub. Each would then be dropped as failing D3's check, and the view would list no hub.
   - Unverified: whether a hub container lies inside some git worktree. If it does, it resolves the wrong tree rather than none.
   - Fix: name the prime worktree's location built from the hub path, for example through `lymcwd.NamedWorktree` (`lymcwd.go:97`), or have `open` hand its prime worktree root.

**Tool calls**
- One Bash call read three things my context lacked: the `ResolveWorktree` doc and the head of `resolveCore` in `internal/lymcwd`, to walk D3's resolve step; a grep of `internal/boardserve` for strand reads, to walk D12's write identity; and the `gate.farm.enabled` drain lines of `internal/gatecli/farmdoc.go`, to walk D8's off switch.

I created no throwaway repository.
