```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each critical behaviour in the diff, I looked for the test that would fail if it broke.

**Behaviour list**

1. The window verb takes only a direct-child worktree name and refuses `x/wt`, `..`, `.`, empty and NUL. Pinned by `TestHostExitInputs` (`internal/areaengine/hostexits_test.go:266-291`) and `TestArea/HostExitsTakeNoCommandFromTheArea` (`internal/areacli/area_test.go:1075`).
2. The title keeps only `[A-Za-z0-9._-]`, so `;` and `=` are dropped. Pinned by `TestHostExitInputs`, row `Punctuation`.
3. `OpenWorktree` refuses a symlinked worktree, and the host attach refuses it before reading anything. Pinned by `TestAttachHostForm_RefusesBeforeReadingAnythingUnderTheHub/WorktreeThatIsASymbolicLink` (`internal/reedcli/attachhost_test.go:223`).
4. The host attach refuses a wrong hub key, an unclean hub path and a partial flag set, and never runs the linked tmux script. Pinned by the same test (rows at lines 222-225, marker check at 237).
5. Konsole runs `argv` directly, with no shell. Pinned by the assertion added to `TestLauncher_ArgumentsOpenTitledWindowRunningAttach` (`internal/termwindow/termwindow_test.go:37-40`).
6. **None.** The supervisor's window path puts only the name and the built title into Konsole's and the placement child's arguments (`openHostWindow`, `internal/areacli/hostexits.go:694-713`). No test drives it.
7. **None.** The placement child reads nothing under the hub, uses the built-in desktop defaults and runs no hub window command (`placeHostWindow` and `hostPlacementRequest`, `internal/areacli/placewindow.go:840-892`).
8. Hibernate reaches `systemctl` on the host, outside the area's seccomp filter. Pinned by `TestArea/HostExitsTakeNoCommandFromTheArea` (`area_test.go:131-134`), through the probe client. `hibernatecli`'s `hibernateMachine` routing has no test, but that is a single branch and not critical: inside the area, `systemctl` cannot run anyway.
9. `lym area deploy` refuses a commit off the branch naming both ways forward, `--drop` clears the pending deploy, and a first deploy refuses without `--since`. Pinned by `TestArea/DeployRunsTheOperatorsCommandFromItsOwnClone` (`area_test.go:166-180`).
10. The deploy command runs only after confirmation, from the clone, with hub-rooted variables dropped, and the record moves pending to deployed. Pinned by the same subtest (`area_test.go:181-197`).
11. **None.** A landing that records a newer pending commit while a deploy runs is kept (`deployPending`, `internal/areacli/deploy.go:395-401`).
12. Inside an area, the Land row records the pending deploy, asks for the push, runs no deploy and sends the notice; a failed record is Stuck. Pinned by `TestLand_DeployWaitsForThePush` rows `InsideAnAreaRecordsThePendingDeployWithTheOperatorRoute` and `InsideAnAreaFailedRecordIsStuckNamingTheStep` (`internal/battenshed/land_test.go:394-411`).
13. The supervisor's deploy verb refuses anything that is not a full commit id, such as an option-shaped string. `TestHostExitInputs` pins `IsCommitID`, rows `Commit_*`.
14. Not critical, so no finding: the `lym ide` refusal inside an area (no test), the `lym reed window` routing inside an area (no test; a break still runs only inside the area), and the missing-key refusal of `lym area deploy` (no test).

The added tests are a table test, a refusal table and an assertion folded into an existing test. None is a narrow test that an existing broad test could hold.

**Findings**

- **MEDIUM** · class `design` · `internal/areacli/placewindow.go:840-892` and `internal/areacli/hostexits.go:694-713`
  - Summary: no test drives the host side of the window verb. That is what keeps area-written input out of host processes: `openHostWindow`'s argv (only the name and the built title), and the placement child placing with built-in defaults, running no hub window command and writing nothing under the hub root. A break would run area-chosen arguments or an area-written script on the host.
  - Evidence: the diff adds no test of `openHostWindow`, `placeHostWindow` or `hostPlacementRequest`. A grep of `internal/areacli/*_test.go` finds no `place-window` or `placeWindow`. `summary.md:50` says these checks are not automated, though the criteria at `decision-record.md` ask for them at tier3.
- **MEDIUM** · class `design` · `internal/areacli/deploy.go:395-401`
  - Summary: no test pins that a pending commit a landing records while the deploy command runs survives the final record update. A break would silently drop that pending deploy record.
  - Evidence: `area_test.go:195-197` asserts only the case with no concurrent landing, where pending ends up empty.

Tool calls:
1. Grepped the `idecli`, `areacli`, `reedcli` and `hibernatecli` tests for the ide refusal, place-window, the window probe and hibernate. My context did not show whether any test outside the diff covered these behaviours.

I created no throwaway repositories.
