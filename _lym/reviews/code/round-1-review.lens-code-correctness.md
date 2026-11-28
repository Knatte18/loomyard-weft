```yaml
lens: code-correctness
outcome: reported
```

**Cases run (code-correctness lens)**

- `Retile`, `ReadTilingOutput` fails → returns wrapped error before the lock. Correct.
- `Retile`, lock held by another process past `lockWait` → "not free within" error, no query, no apply. Correct.
- `Retile`, ctx ends while waiting for the lock → `acquireWithin` returns ctx error, wrapped as "placement lock". Correct.
- `Retile`, `Query` fails → error returned, lock released by defer. Correct.
- `Retile`, `PerDesktopTiling` false → unsupported error before any plan. Correct.
- `Retile`, tiling output absent from snapshot → query.js emits `no-output`, `decodeReport` makes it `ErrNoTilingOutput`, so `Query` fails first; the `screen < 0` branch is practically unreachable but harmless. Correct.
- `Retile` apply loop, one apply fails (ctx live) → that grid's members to `not_placed`, loop continues, landed recorded. Correct as written, but see F1.
- `Retile` apply loop, ctx cancelled after one grid applied → returns `(report, ctxErr)`, skips `recordRetiled`; the verb drops the report. Wrong (F2).
- `Retile` apply succeeds but a moved window closed between query and apply → apply.js skips the unknown id, `Apply` returns nil, window reported `retiled` and recorded as last seen on its home. Wrong (F3).
- `planRetile`, empty places → no grids, empty NotPlaced. Correct.
- `planRetile`, entry whose window is not open → skipped. Correct.
- `planRetile`, window w1 on d2 homed d3, d3 apply fails → d2's grid built without w1; w1 untiled on d2. Wrong (F1).
- `planRetile`, home full → trimmed member stays in `moving`, excluded from `others` of the desktop it sits on. Wrong (F4).
- `planRetile`, room exactly 0 → all members `reasonFull`, no grid. Correct.
- `planRetile`, two hub windows already standing in order → `gridStands` true, InPlace. Correct.
- `planRetile`, two entries matching one window → window id claimed twice. Wrong under a condition I did not confirm (F5).
- `leftReason`, entry with `SettledBy` 0 → `reasonPlacing`. Correct.
- `leftReason`, mode lookup errors → error text as reason. Correct.
- `leftReason`, mode off → `reasonOff`; minimized, empty home, missing home desktop → their reasons. Correct.
- `gridStands`, 1×1 grid → never stands (documented). Correct.
- `gridStands`, tile count differs from zone count → false. Correct.
- `gridStands`, member on another output → false, so `sendClientToScreen` moves it. Correct.
- `gridStands`, empty zone with a window in its tile → false. Correct.
- `recordRetiled`, no landed → no write. Correct.
- `recordRetiled`, entry took a new PID since the snapshot → left unchanged. Correct.
- `recordRetiled`, write fails → only logged, report still returned. Acceptable.
- `placeLocked` `Moved: []string{plan.Placed}` → `plan.Placed` non-empty whenever `Target` is. Correct.
- apply.js `moved` loop → unknown ids skipped, each known window moved to target desktop and output. Correct (silent; feeds F3).
- `windowPlacementMode`, chain resolution fails / lookup fails → wrapped errors with way forward; inherit falls back to machine mode. Correct.
- `placementRequest`, mode lookup moved after the desktop config load → same results; a desktop config failure is now reported first. Correct.
- `retileHubWindows`, `dirs.Board == ""` (Bolt checkout missing) → refusal with way forward. Correct.
- `retileHubWindows`, PreLaunch fails → wrapped refusal. Correct.
- `retileHubWindows`, PrimeName / NamedWorktree fails → wrapped. Correct.
- `retileHubWindows` mode closure, worktree == prime name → slug "" — matches place-window, whose `--worktree` is `l.WorktreeName` (`reedcli/window.go:63`). Correct.
- `retileCmd` RunE, CwdFrom/Resolve/retileHubWindows error → error envelope, exit set; success prints three lists. Correct apart from F2's dropped report.

**Findings**

**F1 — MEDIUM — design — `internal/kwinplace/retile.go` `planRetile` (diff lines 266-279, 292-296) with the `Retile` apply loop (238-254)**
Summary: A hub window homed on another desktop is removed from the grid of the desktop it sits on before its own home's apply is known to succeed, so a failed later apply leaves it untiled and overlapping.
Case: hub window w1 sits on d2, homed on d3; d2 also has a grid. `planRetile` puts w1 in `moving`, so d2's `others` exclude it. d2's apply runs `buildGrid`, which unmanages every window in d2's tiles (`apply.js:59-71`), w1 included, and tiles d2 without w1. d3's apply then fails: w1 is never moved and stays on d2 as an untiled window floating over d2's freshly built zones. The report lists w1 under `not_placed` with the apply error, but the retile itself pulled w1 out of its zone — the doc's "An apply that fails leaves that desktop's windows unplaced" does not hold: a window on another desktop is made worse than before.
Evidence: `retile.go` diff lines 279, 294, 243-250; `apply.js` lines 59-71, 140-141.

**F2 — MEDIUM — design — `internal/kwinplace/retile.go` `Retile` (diff lines 243-246) and `internal/reedcli/retile.go` (230-233)**
Summary: A ctx that ends mid-loop drops both the report and the record of windows already moved.
Case: two grids; d2 apply succeeds, ctx cancelled during d3's apply. `Retile` returns `(report, ctxErr)` before `recordRetiled`, so d2's windows have moved but are not recorded as last seen on their home (the next placement's `updatePlaces` then treats them as moved by hand). The verb prints only `retile: context canceled`, discarding the partial report, so the operator is not told which windows moved. Contradicts the doc comment's "The returned error is one that kept every window from being placed: the screen, the lock or the query."
Evidence: `retile.go` diff lines 199, 243-246, 255; `reedcli/retile.go` diff lines 230-233; `places.go` `updatePlaces` lines 253-259.

**F3 — MEDIUM — design — `internal/kwinplace/retile.go` `Retile` (diff lines 243-253)**
Summary: `Retile` discards the `ApplyReport` and counts every member of a grid whose apply returned nil as `retiled`, and `recordRetiled` writes `LastDesktop = Home` for them; `placeLocked` instead records from `report.Windows`' desktops via `reportUpdateFrom` (`flow.go:277-288`, `334-339`).
Case: a member window closes between the query and the apply → `apply.js` silently skips the id it can't find (`apply.js:132-138`), `Apply` returns nil, the window is reported `retiled` and recorded on its home without having landed. The same holds for any window KWin keeps off the target desktop. The "reports what it moved" contract is met by assumption rather than by what the apply saw.
Evidence: `retile.go` diff lines 243, 252-253, 399; `flow.go` lines 277-288, 334-339; `apply.js` lines 132-138, 167-187.

**F4 — MEDIUM — design — `internal/kwinplace/retile.go` `planRetile` (diff lines 279, 298-302)**
Summary: `moving[window.InternalID] = true` is set before the capacity trim, so a member trimmed as `reasonFull` stays in `moving`.
Case: capacity 1×3; d2 holds w100, w101 of no hub; t1, t2 homed on d2 but sitting on d1 beside t3 (homed d1, out of order). d2 takes only t1; t2 is reported "its home desktop has no zone left for it". d1's grid is planned with t2 excluded from `others` (still in `moving`), so d1's apply unmanages t2 from its tile and leaves it loose on d1, overlapping, with the grid sized without it. The report says t2 was "left where it is", but it was pulled out of its zone.
Evidence: `retile.go` diff lines 279, 294, 298-302, 311.

**F5 — LOW — design — `internal/kwinplace/retile.go` `planRetile` (diff line 270)**
Summary: Each entry is mapped to a window via `windowIn`, which uses `Window.Matches` (same PID and caption contains title, `snapshot.go:56-58`). If two entries' titles nest (one a substring of the other) and their windows share a PID, both entries resolve to the same window, its id is appended to members and `moved` twice (duplicate zone ids, possibly two grids moving it). The placement flow maps the other way, window → first matching entry (`flow.go:380-386`), so one window gets one entry. Whether nested titles plus a shared PID occur depends on the title format and on Konsole's separate-process launch, which I did not confirm; conditional.
Evidence: `retile.go` diff lines 270, 278-279; `snapshot.go` 56-58; `flow.go` 380-386.

**Tool calls**
1. grep in termwindow/reedcli for how window titles are built and who calls `kwinplace.Spawn` — context lacked the title format (for F5) and which worktree name `place-window` gets for the prime.
