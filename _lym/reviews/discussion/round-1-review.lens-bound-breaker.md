```yaml
lens: bound-breaker
outcome: reported
```

Lens: bound-breaker. I attacked every bound, guard and claim about existing code in the hub-view decision record.

**Claims attacked**

1. D2: "a web page of another site cannot act as the operator" (`SameSite=Strict` cookie, own Origin on POST, Host check) — held.
2. D2: "a same-user process that reads the owner-only state file can act as the operator" — held as a statement, but it is narrower than the reach it opens (see F1).
3. D9: "the view itself settles, writes and bypasses nothing; each verb keeps every refusal it has" — broken (F1).
4. D1: "both verbs refuse a run agent's session" — held literally, but nothing is protected by it: the token comes from the state file, not from either verb (F1).
5. D15: `--dev <dir>` serves templates and static files from a directory — no bound stated, broken (F2).
6. D1: a re-exec keeps the port and token, so open pages go on refreshing — broken (F3).
7. D1: the single-instance lock holds across a re-exec — broken (F3).
8. D2: the launcher → `/auth` → redirect flow delivers a working cookie — unpinned and likely broken (F4).
9. D4/D3: a hub's shortname in `/h/<shortname>` names one hub — broken (F5).
10. D3: a hub path handed by `open` is "checked against its hub's Bolt shortname record" — vacuous for a hub the machine record lacks (F6).
11. D6: every gate-runs source already exists, including slug or worktree for a waiting local run — broken (F7).
12. D6: a crashed local holder shows nothing (the held-lock read) — held (gateslot doc.go, `Holders` trusts a record only while its lock is held).
13. D6/D7: farm holders carry worktree and `expected_seconds` — held (`internal/farmwire/runmessages.go:205-215`).
14. D6: carried, build and blocked tier-run records can be told apart — held (`internal/gateslot/runlog.go`: `Carried`, `Build`, `BlockedBy`).
15. D8: the farm switch off (`beam.gate_host: local`) places every tier run on this machine — broken (F8).
16. D8: farm writes "go through D10's locked setting path" — broken: no such path exists for `beam.gate_host` (F8).
17. D10: the autonomy setter can be moved so the view calls it, and a click on the level already set writes nothing — the no-op holds; the move as stated breaks the engine's no-`lymcwd` rule (F9).
18. D10: the tenting write with `--layer default --set ... --why` from the prime — held (`internal/configengine/layers.go:87-89`, `internal/configcli/configcli.go:717`).
19. D11: A5 reads pull-request facts through `internal/landingshed`, never `internal/pullrequest`, and the GitHub import guard proves it — the guard passes trivially (F10).
20. D12: writes keep the revision check under the write lock and the 409 with the fresh entry; `runproc` keeps the old role — held (`internal/boardserve/write.go` `applyWrite` and `setStatus`).

**Findings**

**F1 — BLOCKING · design · decision-record.md D9 Bound, D2 Bound, D1**
D9's bound "bypasses nothing" is false: the view gives any untented same-user run agent the operator's identity-gated verbs, which its own strand is refused today.
- Counterexample: an untented run agent (tenting `off` is a supported state) reads the owner-only state file, which the same user can read. It sends `curl` with the cookie, `Host: 127.0.0.1:<port>` and a forged `Origin`. That drives a table action.
- The child runs with `LYM_STRAND_NAME` dropped, so it is "the operator's own unnamed shell":
  - `internal/loomcli/decisioncmd.go:30` says "the operator's own unnamed shell always passes", and `--by` "is a label that is not verified".
  - `internal/loomcli/parentreview.go:317` reads the strand name from the environment alone.
- The agent can therefore:
  - answer its own parent ask;
  - add `--by operator` decisions to its own run;
  - settle its own halts;
  - set `beam.autonomy` to `full`;
  - turn the hub's `shuttle.tenting` off.
- Today the shell guard refuses any command that sets or reads the strand variable, so the agent cannot drop it itself; the view does the drop for it.
- D1's run-agent refusal of `lym view serve` and `lym view open` guards nothing, since neither verb is needed to get the token.
- D2's bound names "a process of the same user" but not that run agents are such processes, and not what bounds them: only tenting does.

**F2 — BLOCKING · design · decision-record.md D15**
`--dev <dir>` adds a flag with no stated bound, and it lets any writer of `<dir>` run script with the operator's authority.
- The CSP admits scripts from the server's own origin, and in dev mode those scripts come from `<dir>`.
- A dev dir is naturally a lym worktree, which its run agent writes even when tented.
- That agent edits a served `.js` file or a template. The next request serves it on the view's origin with the `HttpOnly` cookie attached to every `hx-post`, so every D9 action and D12 board write is open to it.
- It is also unstated whether `lym view open --dev` restarts a non-dev server already running, and who may pass the flag (`open` is admitted from any non-run shell).

**F3 — MEDIUM · design · decision-record.md D1**
Re-exec "keeps port and token, so open pages go on refreshing" breaks at three points the record does not address.
- **Child verbs in flight:** `internal/selfexec/doc.go` says the new image keeps the children but no goroutine waiting on them. A D9 child in flight loses its waiter, its bound and its refusal display, and PATTERN-child-processes requires `proc.ReapInheritedChildren` before the next spawn. D1 says nothing.
- **The lock:** Go opens files with `O_CLOEXEC`, so the single-instance lock and the listener close at the exec. A `lym view open` from another hub in that window takes the lock, binds the freed port and draws a new token. The re-exec'd process then finds the lock held and exits, and every page holding the old cookie gets 401.
- **The port:** "otherwise a free one" means a port taken during the exec silently moves the server, and every open page's Host and Origin break.
- D1's tier1 criterion covers only the happy path.

**F4 — MEDIUM · design · decision-record.md D2, Constraints**
The `/auth` flow rests on two browser facts the record does not pin.
- The record does not show that a `SameSite=Strict` cookie set on a response is sent on the request that response redirects to, when the navigation started cross-site. Here it starts from a `file://` launcher page.
- Chromium's SameSite handling counts a redirect chain with a cross-site hop as cross-site, so the redirected GET to `/h/<shortname>/l/<layout>` may arrive without the cookie and be refused.
- Constraints pin goldmark, htmx and the CSP behaviour, but not this.
- The token also moves from the board server's URL fragment, which no browser sends (`internal/boardserve/state.go` `WriteLauncher`), into the `/auth` request. That puts it in browser history, and D2's bound does not say so.

**F5 — MEDIUM · design · decision-record.md D4, D3**
A shortname does not name one hub on a machine, yet `/h/<shortname>` assumes it does.
- `internal/hubregistry/hubregistry.go:136` refuses a shortname that "hubs on this machine read" more than once, and `Live()` (lines 143-150) returns both entries.
- D4 does not say what `/h/<shortname>`, the hub picker or the `/` redirect do with two live hubs of one shortname.
- A path handed by `open` may also collide with a registry entry's shortname.

**F6 — LOW · design · decision-record.md D3**
The "checked against its hub's Bolt shortname record" check on a handed path is vacuous: a hub outside the machine record has no recorded shortname to compare with.
- So any directory holding a Bolt record passes.
- It then becomes a hub whose prime the view runs child verbs in.
- The record states no bound on who may hand paths (any holder of the token) or how many.

**F7 — MEDIUM · design · decision-record.md D6, D7**
A local queue ticket carries no worktree or slug.
- `internal/gateslot/priority.go:72-85`: `Waiter` holds priority, tier, gate key, slots, pid and start only.
- So D6's row field "slug or worktree" and D6's tier1 criterion ("shows ... the waiting run") cannot be met from the cited source, contrary to "every source already exists per hub".
- No source or new field is named.

**F8 — MEDIUM · design · decision-record.md D8**
Writing `local` to `beam.gate_host` in the prime does not place every tier run on this machine, and the locked path D8 names does not exist for this key.
- `beam.gate_host` is a per-task setting (`internal/beamsetting/beamsetting.go:1-3,38`), read through dobbyengine's lookup up the project chain (PATTERN-config-layers).
- A beam's `beam.yaml` or a task's `run_settings` value overrides the prime's, so the switch shows `off` while those runs still go to the farm. The spec's line 121 claim, which D18 keeps, is broken the same way.
- "D10's locked setting path" is `setAutonomy`, which is hard-coded to `beamsetting.AutonomyKey`, with an autonomy-only read-back through `hubgeom.AutonomyWithRefusal` (`internal/beamcli/autonomytoggle.go`).

**F9 — LOW · design · decision-record.md D10**
The setter D10 moves resolves its worktree with `lymcwd.ResolveWorktree(dir)` (`internal/beamcli/autonomytoggle.go`, `setAutonomy`).
- D3 states the engine never imports `lymcwd`, and PATTERN-cwd-resolution's Told geometry rule forbids an engine doing so.
- D10 does not say the setter takes a told location instead of a `dir`.

**F10 — LOW · design · decision-record.md D11, Acceptance criteria D11**
`internal/landingshed` itself imports `internal/pullrequest` (`deps.go`, `finalize_pr.go`, `finalize_batch.go`).
- The guard in `cmd/lym/ghguard_test.go:111-122` matches direct import lines only.
- So the D11 criterion ("guard still passes with the view importing no `internal/pullrequest`") holds trivially, while the view links the PR client through landingshed.
- Nothing pins that A5's read path makes no GitHub call.

**Tool calls**
- Read `internal/loomcli/parentreview.go:305-340` and `decisioncmd.go:25-60` — the exact caller rule that admits the unnamed shell; my context had only grep lines.
- Grepped `internal/hubregistry/hubregistry.go` for shortname handling — whether a shortname can name two hubs; my context had only the package doc.
- Grepped `landingshed` for its `pullrequest` import and read the `cmd/lym/ghguard_test.go` allowlist — whether the D11 criterion can catch a transitive path.

No throwaway repository created.
