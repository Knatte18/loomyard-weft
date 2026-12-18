## Interview

### Turn 1 — exploration (autonomous; no operator)

- Read the task entry, the board, the project `closed-area`, the task `tenter-bump-v0-12-0` with its parent decision, and the note `trial-step3-rerun-cs-sbone`.
- The parent decided on `tenter-bump-v0-12-0` that the bump waits until tenter gives a nested start a writable temporary directory; tenter's board holds `nested-start-private-tmp-dir` and `release-v0-13-0` for it. Findings 1 and 2 build on that (D1, D2).
- Two lookups: tenter v0.12.0's grants features (private places, nested starts, `required`, `except`, placeholders, approval, budgets), and lym's tent start wiring (policy test, nested gate call, language settings, farm kinds, memory caps, the shared Go caches).
- No `Decision for tent-grants-by-c0d30c-decisions:` note is on the board.

### Turn 2 — design picks (all auto-picks, see the ledger)

Each of the ten findings settled as D1 to D11, and D12 for the study's preamble.

### Turn 3 — lens review

Six forks returned a report each: interactions, existing-paths, bound-breaker, walkthrough, board-scope, leanness.
Findings merged across lenses:

- existing-paths 1 and 2, walkthrough 1 (BLOCKING): session settings miss host-started code runs and reach untented sessions. Fixed: D5 puts the cache variables in a new tent block per row, applied by `internal/tenting` to every tented start and to no untented one.
- walkthrough 2, bound-breaker 1: `GOPROXY`'s `file://~/` is not expanded by session settings. Fixed: `GOPROXY` stays in `env.set`.
- bound-breaker 2, walkthrough 7, interactions F5: `env.keep` drops the new variables. Fixed: D5 lists them in `env.keep`, held to the rows by a tier-0 test; Constraints state the language-table fit. Superseded in review round 2: D5 sets the tent settings through `Confinement.Env`, and the `env.keep` entries and their test are dropped.
- walkthrough 3, bound-breaker 3: fnm's `PATH` entry is no link itself. Fixed: D6 resolves every link along the entry.
- existing-paths 6: the git shim's place in `PATH`. Fixed: D6 keeps it first after the rewrite.
- bound-breaker 8: the npmrc probe refuses every hub. Fixed: stated in D6's bound.
- interactions F1: NuGet fails on a missing fallback folder. Fixed: D5 sets a host-path setting only when the path exists; the SDK fact is in Constraints.
- interactions F2, bound-breaker 4, board-scope 1: D1's bump plan contradicted tenter's v0.13.0 and listed too little. Fixed: D1 names a later tenter release and a bump in this change, with the full list of fixture changes.
- board-scope 2: removing `${tmpdir}` is the bump task's. Fixed: D2 and Scope leave it there.
- board-scope 3 (decision): D5 departs from the NuGet decisions on note `trial-step3-rerun-cs-sbone`. Put to the parent under Open risks.
- board-scope 4: nested start counts `namespaces` as provided. Fixed: D10's bound and Constraints.
- walkthrough 4 (BLOCKING), bound-breaker 5 and 6: policy approval in each hub is the operator's, and D9's measurement crossed run limits. Fixed: D13 names the operator's re-approval and a check-start refusal for an old copy; D9 drops the measurement, which becomes a follow-up note for the parent.
- walkthrough 5, leanness (outside lens), interactions F4: the measurement had no proof of reaching a restore. Fixed by the same removal.
- walkthrough 6, bound-breaker 7: D10's bound said untented, and `required` covers every layer. Fixed: the bound is a refusal; the round-3 study's missing `namespaces` on Neve is in Constraints.
- bound-breaker 10: D11 bounds a start, not the machine. Fixed: D11's bound.
- existing-paths 5, bound-breaker 9: the Codex template keeps the machine-wide caches. Fixed: D4 and Scope.
- existing-paths 3 and 4: `docs/overview.md` goes false; `createGoCaches` reads `env.set`. Fixed: D12's Review bullet and D4's creation source.
- existing-paths 7: the not-enforced paths go unreached. Rejected: they still serve a hub whose own policy lacks `required`.
- interactions F3: `CARGO_HOME` and cargo subcommands. Fixed: an Open risks line. Superseded in review round 2: a Bound in D5 replaces the line.
- walkthrough 8: NuGet needs an absolute path. Fixed: D5's settings expand `~/`.
- leanness 1, 3, 4, 5, 6, 7: rationales re-arguing rejected options, repeated lists and restatements. Fixed: rationales cut to the positive reason, the change list kept in D1 alone, the restating lines cut.
- leanness 2: Scope Out restates D1 and D2's owners. Fixed: the Out line points at D1 and D2.
- leanness (outside lens): D2's criterion hedged its tier. Fixed: tier 2 in `internal/tenting`, moved to tier 1 by the round-1 review's F2.

## Rejected alternatives

- Query each tool for its cache path: rejected for D3; every answer on Neve is the default, and a queried path is an unseen placeholder a worktree's config can steer.
- Strict kind 2, with no cache between starts: rejected for D4; cold builds and every module unpacked into an unsized tmpfs.
- One agent cache per worktree: rejected for D4; every new run builds cold.
- Keep the machine-wide agent caches: rejected for D4; a session plants for every hub's later starts.
- Cache variables in the rows' session settings: rejected for D5; they reach untented sessions and miss host-started code runs.
- A dependency directory lym builds from the lock, as for a farm run: rejected for D5; it pulls the farm's `lymnet` machinery into every start for what a warm per-hub cache gives.
- Serve Go's build cache through `GOCACHEPROG`: rejected; a new program to write and keep, and untried.
- Keep `${tmpdir}`, or start every gate call from the host: rejected for D2, as the parent's decision on `tenter-bump-v0-12-0` already did.
- A needs list for `/etc`: rejected for D7; it needs a walk of a session's opens.
- Keep `/etc` whole: rejected for D7; it reads where an administrator may keep a secret.
- Measure a cold restore in this change and set budgets from it: rejected for D9; it needs the operator's approval of a measuring policy in each sandbox hub, a step a run cannot take.
- A trusted route per credentialed feed: rejected for D9; a hand-written route per hub, and no hub is shown to need one.
- A new PATTERN entry for the tent's grant kinds: rejected; `PATTERN.md` sits at its headroom line (task `pattern-md-at-headroom`), and the policy file's header carries the rule.

## Review rounds

_No rounds yet._

## Question ledger

- Q1 (resolved, auto-pick): ask the tool for its cache path, or grant the default path? Default path (D3).
- Q2 (resolved, auto-pick): is kind 2 strict? No; one agent cache per hub (D4).
- Q3 (resolved, auto-pick): kind 3 for uv, npm and cargo? None; a per-hub writable cache through the row's tent block (D5).
- Q4 (resolved, auto-pick): where a nested start writes? tenter's nested temporary directory and the agent cache (D2).
- Q5 (resolved, auto-pick): toolchains in the home? `exec` at default directories and a resolved `PATH` (D6).
- Q6 (resolved, auto-pick): the rule for `/etc`? The `except` list (D7).
- Q7 (resolved, auto-pick): the git config grants? Removed (D8).
- Q8 (resolved, auto-pick): budgets and credentialed feeds? Budgets unchanged, no route (D9).
- Q9 (resolved, auto-pick): a start without `namespaces`? Refused through `required: true` (D10).
- Q10 (resolved, auto-pick): a place's memory? A size per place, 8 GiB and 1 GiB (D11).
- Q11 (resolved, auto-pick): the policy's rollout to tented hubs? The operator re-approves after the deploy; an old copy is refused (D13).
- Q12 (resolved, parent entry): does this design replace the NuGet decisions on note `trial-step3-rerun-cs-sbone`? D5 replaces only the http-cache placement; the note's trial is unchanged.
- Q13 (resolved, parent entry): one landing task or several? One landing change; filing the restore-measurement note stays in Open risks.
