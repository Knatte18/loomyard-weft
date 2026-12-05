```yaml
lens: code-scope
outcome: reported
```

Code-scope lens: each diff change traced to the board entry's goal points and the record's added entry, plus a check for goal points no change builds.

**Decisions (from the board entry under `## Goal`, plus the added entry)**
- G1, D13 `window`: the supervisor verb, Konsole `--separate` running the host's `lym reed attach` with the hub root, hub key and worktree name, the attach that `fchdir`s from flags, the `lym area place-window` child, and `lym reed window` routed to the verb inside an area.
- G2, D13 `hibernate`: `lym hibernate request` pauses as today, then asks the verb, which runs `systemctl hibernate`.
- G3, D13 `deploy`: the Land row records a pending deploy through the verb with a notice, and `lym area deploy` runs with its clone, `--since`, `--drop`, confirmation and the area-file keys.
- G4, D13: `lym ide` refuses inside an area.
- A1, added after Discussion: replaceable account links stay inside the area, and no guard is built.

**Per change**
- C1 `internal/areaengine` (`protocol.go` verbs, `supervisor.go` config fields and dispatch, `hostexits.go` verbs, clients, deploy record, name and title rules, `openbeneath_*.go` `OpenWorktree`/`ChdirWorktree`, `doc.go`): traces to G1, G2 and G3.
- C2 `internal/areacli/hostexits.go`, the `inside.go` wiring, `placewindow.go`, `cli.go` registration and the `doc.go` paragraph: traces to G1 and G2.
- C3 `internal/areacli/deploy.go`, `deploygit.go` and the `doc.go` deploy paragraph: traces to G3.
- C4 `internal/battenshed/land.go` (`recordAreaDeploy`, the notice, the `PushLanded` request), `doc.go`, `land_test.go` and `internal/battencli/land.go` `RecordAreaDeploy`: traces to G3. The push request serves the record's "wait for the landing's push" way forward.
- C5 `internal/hibernatecli` (`spawn.go` `hibernateMachine`, `deps.go`, `doc.go`): traces to G2.
- C6 `internal/idecli/cli.go`, the refusal in PersistentPreRunE: traces to G4.
- C7 `internal/reedcli` (`attach.go` host form and flags, `areaattach.go` `attachFromHost` and `windowFromInside`, the `cli.go` pre-run skip, the `window.go` routing inside an area, `doc.go`): traces to G1. The extra hub-key refusal in `windowFromInside` is part of G1's routing.
- C8 `internal/termwindow` (`KonsoleSeparateArguments`, the package doc, the test row): traces to G1.
- C9 `internal/areaengine/client_linux_test.go`, which renames the unknown-verb case from `window` to `no-such-verb`: forced by C1, since `window` is now served.
- C10 tests: `areacli/area_test.go` subtests, the `probe_linux_test.go` probe ops, `areaengine/hostexits_test.go` and `reedcli/attachhost_test.go`. All are forced by C1, C2, C3 and C7.

**Per decision**
- G1: C1, C2, C7, C8.
- G2: C1, C2, C5.
- G3: C1, C3, C4.
- G4: C6.
- A1: no change, which is what A1 asks for.

**Findings**

None. Every change traces to a goal point or is forced by one that does, and every goal point has a change that builds it. Every touched package is on the entry's package list.

Two points I checked and ruled out:
- D13 places the routing in `internal/termwindow/termwindow.go`, but the diff routes `lym reed window` in `internal/reedcli/window.go:178-193`. The board entry's goal says only "`lym reed window` routes to the verb inside an area", which the diff builds. The summary's design decisions name the placement. No scope finding.
- D13 asks for "its window watch's run-process records". No window-watch role exists (`internal/runproc/record.go:40-67` has none), and `placewindow.go:847` registers the child's own record. That covers every process that exists. No finding.

Outside this lens: `internal/machinecli/cli.go:134` opens a terminal window directly through `kwinplace.ThisSession().OpenWindow`, not through `lym reed window`. Inside an area that route would not reach the supervisor's verb. The board entry names only `lym reed window`, so the handler or the affected-set lens should judge whether it matters.

No throwaway repositories were created.

Tool calls:
1. `internal/runproc/record.go` roles, and a grep for window-opening callers: to check whether a window-watch role exists and whether other routes open host windows, which my context lacked.
2. A grep of `reedengine/window.go`, `battencli/arm.go` and `machinecli/cli.go`: to see whether those callers open host terminals outside `lym reed window`.
