```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I walked each function and branch the diff adds or changes through a concrete input.

**Per function or branch: the case I ran, and whether it is correct**

- `OrchDesktop`, `clients` nil: returns "" with "no terminal client is attached". Correct.
- `OrchDesktop`, client 900 → 901 → 9, with window 9 on d2: returns d2. Correct.
- `OrchDesktop`, first client's process has windows on d2 and d3, second client has none: returns "" with the "several desktops" reason, which is not overwritten. Correct.
- `windowsUpFrom`:
  - an unknown parent or a parent ≤ 1 returns none. Correct.
  - pid 0 from a stray listing cannot reach here, because `ClientPIDs` drops pids ≤ 0. Correct.
  - the 32-step bound ends the walk. Correct.
- `orchAnchor`:
  - `ParentClients` returning an error gives "" and a reason naming the parent. Correct.
  - nil `ParentClients` is reached only when `needsAnchor` is true, which excludes `Prime` and mode `off`. `placementRequest` sets it for every non-prime window, and `hostPlacementRequest` is `Prime`. No panic path. Correct.
- `planBeforeLaunch`:
  - mode `off` returns "", "", nil. Correct.
  - `ReadTilingOutput`, `Query` or no per-desktop tiling failing returns "", "" and the error. Correct.
  - the orch window not found returns "", "", nil and logs why. Correct.
  - `Plan` with no target returns an error. Correct.
- `ArmDesktop`:
  - a plan error with a successful `Arm` returns the plugin and the plan error. `armHandedWindow` still returns `armed` when the error is non-nil (`armwindowchild.go:83-88`), so the placement disarms it later. Correct.
  - `Arm` failing returns "" and the joined errors. Correct.
- `arm.js`, empty desktop: `output` and `target` stay null, the window is moved nowhere, and "armed" reports "". Correct.
- `arm.js`, title already in the caption, KWin activates the window **after** `windowAdded`: the claim starts the guard, `activated(claimed)` hands the focus back, and the script unloads. Correct.
- `arm.js`, KWin activates the window **before** `windowAdded`: incorrect, see finding 1.
- `arm.js`, caption arrives after KWin has activated the window: the window is already in `fresh`, so `holder` is unchanged, and the claim sees `activeWindow === w` and hands the focus back. Correct, provided the script is still loaded; see finding 2.
- `arm.js`, `holder` window removed: `holder` becomes null and no hand-back happens. Acceptable.
- `arm.js`, told desktop id no longer exists at load: the script reports no-desktop and ends, `Arm` unloads it and errors, and the focus guard is lost. See finding 3.
- `placeWindow`, lock taken, `placeLocked` errors: the deferred release runs. Correct.
- `placeLocked`, homed non-prime window: `anchor` is "", and `Plan` starts at home because `needsAnchor` and `Plan` both use `snap.homeOf`. Correct.
- `placeLocked`, prime: the anchor is the current desktop. Correct.
- `placeLocked`, orch not found: records with a zero plan and `unanchored=true`, so `LastDesktop` is where the window opened and no home is taken. `applied` stays false, so `afterPlace` runs. Correct.
- `placeLocked`, orch desktop present: `Plan` gets a valid anchor, under `next` it starts at anchor+1 clamped, and under `same` at the anchor. Correct.
- `Plan`, anchor that is no desktop: returns a warning, and the caller returns "window left where it is". Correct by the new contract.
- `updatePlaces`, `Unanchored`: no rehome. Correct.
- `ClientPIDs`:
  - missing session returns nil, nil. Correct.
  - session with no clients: empty output gives nil, which leads to "no terminal client". Correct.
  - session gone between `has-session` and `list-clients`: returns an error, logged as a listing failure. Acceptable.
- `sessionClientPIDs`, parent worktree not checked out on this machine: `ReedGeometry` fails on the `.git` stat and returns an error, so the reason is logged and the window is left where it opened. Correct.

**Findings**

1. **MEDIUM**, design, `internal/kwinplace/arm.js` `activated()`.
   - **Summary:** when KWin emits `windowActivated` for the new window before `windowAdded`, the new window becomes `holder`, so the focus is never handed back.
   - **How it happens:** `activated(w)` takes any window not yet in `fresh` as `holder`. `fresh` is filled only in `added()`. KWin's `addWaylandWindow` activates a window that wants input before it emits `windowAdded`, as far as I recall the KWin source; I could not check it here.
   - **Result:** at the claim, `activeWindow === w` calls `giveFocusBack`, which sets `activeWindow = holder`. `holder` is the new window itself, so the focus stays on it. That is the exact case the board entry asks to prevent, and no test drives it.
   - **Fix:** take as `holder` only a window that existed when the script loaded (snapshot `workspace.windowList()` at load), or skip any Konsole window whose caption holds `input.title`.
   - **Evidence:** `arm.js` diff lines 289-328 (`holder`, `fresh`, `activated`) and 364-370 (`added` pushes to `fresh`).

2. **LOW**, design, `internal/kwinplace/flow.go` `placeWindow` → `disarm`.
   - **Summary:** the script can be unloaded before it has claimed the window, which cuts off the focus hand-back.
   - **How it happens:** `awaitWindow` finds the window through `windowIn(snap, req.PID, req.Title)`, which matches the separate Konsole process's pid before the caption carries the title. `disarm` runs right after. `Disarm` then sees the unclaimed script loaded twice, 250 ms apart, logs it as a miss and unloads it. A window KWin already activated keeps the focus once its title arrives.
   - **Before this diff:** the same race cost only the early desktop move, which the placement repeats. Now it also costs the focus guard, which nothing repeats.
   - **Evidence:** `flow.go:210-213` (`awaitWindow`, then `disarm`), `flow.go:385-390` (`windowIn`), `runner.go` `Disarm` and `stillLoadedAfterGrace`.

3. **LOW**, design, `internal/kwinplace/arm.js` lines 255-273.
   - **Summary:** a told desktop or output that no longer exists ends the script before it connects anything, so the window loses its focus guard as well as its early move.
   - **Fix:** fall back to focus-only (`target = null`) instead of returning.
   - **Evidence:** `arm.js` diff lines 261-272; `runner.go` `Arm` unloads the script on a `ParseArmReport` error.

Tool calls: none; my context already held everything this lens needed. I created no throwaway repository.
