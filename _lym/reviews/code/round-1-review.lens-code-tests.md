```yaml
lens: code-tests
outcome: reported
```

**Lens: code-tests.** Per critical behaviour, the test that pins it, or none. I read the `areaengine`, `cmd/lym` and `areacli` test names only; other packages' tests were not read.

**Per critical behaviour**
1. Restrict order (no_new_privs, Landlock TSYNC, seccomp TSYNC), ruleset enforcement, and clone3 and foreign-ABI `ENOSYS`: `areacli_test#TestArea` (tier2, skips below ABI 9 and names the ABI). No `areaengine` unit test calls `Restrict` or `areaFilter`. The BPF program (`restrict_filter_linux.go`) is pinned only by the tier2 boot flow. That is acceptable, since a unit test would be tautological.
2. Ruleset content (RESOLVE_UNIX only on the supervisor socket, the creel root and connect rows; no write on `/tmp`): `TestRuleset`, which compares against literal rows. Pinned.
3. Write-grant refusals (D2 overlaps): `TestCheckWrites`. Pinned.
4. Kernel floor and `legacy_tiocsti`: `TestCheckKernel`. Pinned.
5. Symlink rule (`OpenBeneath`, `DialBeneath`, `ChdirBeneath`): `TestOpenBeneath`. Pinned.
6. Supervisor peer check before any send: `TestClient` (`OtherPeerIsRefusedBeforeAnythingIsSent`). Pinned.
7. `CapAdmission` (filter, descent, scope kind, launcher, server, attach scope): `TestCapAdmission`. Pinned. `killScope`'s refusal of unlisted and attach cgroups is covered only by `TestArea` (tier2).
8. `attach-scope` refusals (filtered caller, only the parent may wait): `TestArea` only. There is no tier0 test, which is proportionate since it needs a real bus.
9. `Env` and `ClientEnv` allow lists: `TestEnv`. Pinned.
10. Host process scan (`HostProcesses`, `LockHolder`): `TestHostProcesses`. `IsLymBinary`: `TestIsLymBinary` (tier1). Pinned.
11. Creel times refresh: `TestRefreshTimes`. Pinned.
12. `worktreeUnderHub`: `TestWorktreeUnderHub`. Pinned.
13. Host refusal D7 (cwd first, flag, path argument, area root, exempt verb, machine start): `cmd/lym#TestAreaHubRefusal` (tier1). Pinned.
14. In-area relay verbs, the forwarding-file symlink, and the D11 token and credential helper: I could not confirm `TestAreaCLI` or `TestArea` cover them, because I did not read those test bodies.

**Findings**

1. **LOW, class `design`.** `TestFile` and `TestRuleset` have many single-purpose subtests.
   - Location: `internal/areaengine/file_test.go:635-652` and `ruleset_test.go:538-549`.
   - The directory-name table is four string-equality rows that are tautological. Its expected values are literals, so it is not tautological, but it checks path joins that the `lymdirs` constants already define.
   - A cost-benefit nit only. Not a required change, so raised as NIT.
2. **MEDIUM, class `design`.** No test, tier0 or tier2, was shown to cover `startRelay`'s `namesDirectoryIn` prime restriction.
   - Location: `internal/areaengine/slackrelay_linux.go:742-750`.
   - It guards that a caller inside cannot make the supervisor start the relay on an arbitrary path. It is critical, because the relay runs outside the area.
   - Evidence: the `areaengine` tests I saw (`capadmission`, `client`, `env`, `file`, `hostprocesses`, `inside`, `kernel`, `openbeneath`, `ruleset`, `supervisor`) never reference it. `TestArea` may reach it; I could not confirm that from the test names.
3. **MEDIUM, class `design`.** The `awaitAttachClient` and `enterAttachScope` state machine has no test below tier2. That covers the `entering` and `entered` races, `dropAttachment`, and the failure path that closes `ended`.
   - Location: `internal/areaengine/attach_linux.go:171-308`.
   - A break leaves the terminal held after attach, or leaves scopes unreaped. Only `TestArea` can catch it, and it skips on any machine without ABI 9 and a user bus, so most gates do not run it.

**Tool calls:** 1. `grep` of the `+func Test`, `tiergate.Require` and `t.Skip` lines in the `areacli` diff parts 006–010. My context held only the `areaengine` diffs and not the `areacli` test names.

No throwaway repositories were created.
