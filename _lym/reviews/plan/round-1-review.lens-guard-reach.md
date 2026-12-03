```yaml
lens: guard-reach
outcome: reported
```

Lens: guard-reach. For each guard, refusal or branch a card adds, does the state it guards occur on a real path, and does the guarded site recur on an unguarded path?

**Per guard: reachable or not**

- **Card 1** `OpenAreaRoot` refusal (a link, a wrong mode or a wrong owner): reachable through `lym area start`.
- **Card 2** `LoadFile` refusals (an unknown key, a relative entry, an empty shortname): reachable from an operator-written file.
- **Card 3** `CheckWrites` and `CheckMarketplaces` refusals: reachable through `start` and `init`.
- **Card 4** `CheckKernel` refusals: reachable on ABI 8 (Neve today). `Restrict` refusing off Linux: a wiring guard.
- **Card 5** link refusals in `OpenBeneath`, `DialBeneath` and `ChdirBeneath`: reachable from a link an agent plants.
- **Card 6** `EngineConfigDir` refusal when `LYM_AREA_DIR` is unset inside: reachable, since an agent can unset it in a pane.
- **Card 7**:
  - `Dial` refusals (no record, no socket, wrong peer): reachable.
  - Refusal of an unknown verb: reachable.
  - `DialInside` failure: reachable once the supervisor is dead.
- **Card 9** refused cap falling back to `RLIMIT_DATA`: reachable when the supervisor refuses the pid.
- **Card 10** pids that `admit` refuses in `EndListed`: reachable through records an agent forges.
- **Card 11**:
  - `ServeLauncher` peer refusal: reachable (`lym area exec` run alone).
  - `boot` after the launcher exits: reachable.
  - `boot` refusing a deeper worktree: reachable only by a direct `Dial` or `DialInside` caller. Card 16's `Attach` rejects that cwd first, so the attach path never reaches it. It still guards in-area callers.
- **Card 12**:
  - `init`, `show`, `start` and `stop` refusing inside an area: reachable from a pane, since `RootCheck` exempts `lym area …`.
  - `start` with the area file gone: reachable through `FindAreaHub`'s scope branch.
  - `start` with no supervisor while a scope is live, and `start` while a host process of the hub lives: both reachable.
  - `boot-session` outside an area: reachable.
- **Card 13** `stop` refusing inside, and the `ErrNoUserBus` refusal: reachable.
- **Card 14**:
  - Inside branch of `BootArea`: reachable (`lym reed up` from a pane after the server dies).
  - Outside branch: unreachable as claimed. Every host path to `ReedGeometry` is cwd-derived and `RootCheck` catches it, or attach diverts it.
- **Card 15** `CapAdmission` and `kill-scope` refusals: reachable from in-area callers.
- **Card 16**:
  - `Attach` refusals (cwd, file gone, `legacy_tiocsti`): reachable.
  - `enter` refusing a filtered caller: reachable from a host shell that carries a seccomp filter.
  - `wait` refusing a caller that is not the parent: reachable.
- **Card 17**:
  - Hub-walk refusal in `RootCheck`: reachable.
  - `GuardPath` via `lymcwd.resolveCore`: reachable.
  - `--hub-path` guards on watchdog, creel daemon and slack relay: reachable.
  - The machine walks skipping area hubs: reachable.
  - The area-root cwd refusal: fires on a legitimate inside state (finding 2).
  - The guarded walk recurs unguarded (finding 3).
- **Card 18**:
  - `hubgeom.DobbyStart` refusal: unreachable as claimed, since every host path to it is cwd-derived or skipped by card 17.
  - `creelcli.spawnDaemon` refusal: **reachable**, which contradicts the card's "wiring guard" claim (finding 1).
- **Card 21** `git-credential` refusing outside an area, and the missing token file: reachable.
- **Card 22**:
  - `lym slack setup` refusing inside, and the `slack-setup` refusals: reachable.
  - The forwarding-file link guard: reachable at the four readers it names, but recurs unguarded at other relay readers (finding 4).
- **Card 23**:
  - `SupervisedRelay` refusal: reachable.
  - The `RootCheck` exemption for `lym slack relay`: its state cannot occur (finding 5).
- **Card 24** `InsideArea` branch: reachable from a pane's batten run.

**Findings**

1. **MEDIUM · consistency · `_lym/plan/18-spawn-site-refusals.md`**
   Card 18 calls the `spawnDaemon` refusal a fail-loud wiring guard that D7 always refuses first. It is not. A host creel daemon of hub B with mail for area hub A, whose daemon is down (after `lym area stop` or a crash), reaches it:
   - `outboundWorker.attempt` builds `spawn` from `hubs.Spawn` (`internal/creelengine/outbound.go:345-353`).
   - `hubDirectory.Spawn` calls `seam.spawn`, which is `spawnDaemon` (`internal/creelcli/hubdirectory.go:131-134`, `internal/creelcli/cli.go:63`).
   - Hub B's daemon has its cwd in hub B, so `RootCheck` never runs on that path.

   The card's own sentence ("its outbound worker retries") names this path. The refusal guards something critical: a host-started daemon of A would serve A's socket outside the area. So it needs a reaching test, at least as a `TestArea` subtest.
   Evidence: `internal/creelengine/outbound.go:345-359`, `internal/creelcli/hubdirectory.go:131-134`.

2. **MEDIUM · consistency · `_lym/plan/17-host-refusal.md`**
   `RootCheck` refuses a cwd under any `lyma-&lt;uid&gt;-*` "for every verb", with no condition that the process is outside the area. Inside an area, lym legitimately runs with its cwd under the area root:
   - `TMPDIR` and `GOTMPDIR` are a run directory there (card 6).
   - Tier1 tests run from a pane spawn the built lym with `cmd.Dir` at `t.TempDir()` or a `hubforge` hub under it.
   - git may run the `lym area git-credential` helper from a clone in a temp directory.

   If "the system temp directory" is `/tmp`, those inside runs are refused, which breaks D9's criterion of a gate tier run from a pane. If it is `os.TempDir()`, which inside is the run directory, the check can never match inside.
   The card should limit the refusal to processes outside an area, as D7 frames it, and name the temp directory the check reads.
   Evidence: card 17 Intent (`RootCheck` paragraph), card 6 `Env`, card 1 `resolveRootPath`.

3. **MEDIUM · design · `_lym/plan/17-host-refusal.md`**
   The guard on hub walks recurs unguarded. `claudeengine.(*Claude).recordedHubAccountDirs` walks `records.Live()` and reads `fabriclayout.ClaudeAccountsDir` under every recorded hub, area hubs included, from host processes. No card skips area hubs there, though D7 says every verb that walks hubs skips each area hub.
   Evidence: `internal/shuttleengine/claudeengine/machineusage.go:116-135`.

4. **MEDIUM · design · `_lym/plan/22-area-slack-records.md`**
   The relay's symlink-safe forwarding read covers four `ForwardingOn` callers, which the card calls "every relay-side reader". The relay also reads, watches and writes the forwarding file through plain paths:
   - `ReadForwarding` at `internal/slackengine/relay.go:381, 631, 676, 695`, `outbound.go:188`, `bridgein.go:892`, `keeper.go:438`.
   - `watchOpen` on its directory at `relay.go:590`.
   - `dropForwarding`'s write at `keeper.go:487`.

   A link planted at the forwarding file still reaches those sites.
   Evidence: those lines, from the `ReadForwarding`/`ForwardingPath` grep.

5. **LOW · scope · `_lym/plan/23-area-slack-relay.md`**
   The `RootCheck` exemption for `lym slack relay` "on the same condition" guards a state that cannot occur. The supervisor starts the relay with its working directory at `/`, so `RootCheck`'s cwd walk never meets an area hub for it. Only the `--hub-path` check through `GuardPath` needs the `SupervisedRelay` condition. Drop the exemption, or name the input that reaches it.
   Evidence: card 23 Intent ("in working directory `/`"), card 17 `RootCheck`.

**Tool calls**

1. Grep for `spawnDaemon` and `NewClient` sites in `creelcli` and `creelengine`: the manifest lacked who passes the daemon spawn seam.
2. Grep for `seam.spawn` and `NewClient` callers: to find whether the cross-hub outbound delivery spawns the target hub's daemon.
3. Read `internal/creelengine/outbound.go:335-360` and `internal/creelcli/hubdirectory.go:120-135`: to confirm the outbound worker's spawn reaches `spawnDaemon`.

I created no throwaway repositories.
