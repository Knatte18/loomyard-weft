---
round: 1
focus:
  - "internal/kwinplace/watch.go (RegridAfterClose, Regrid) against the entry's Idea: trace which windows form `members`, and what happens on a desktop where only another hub's windows remain. Settle whether the regrid counts every hub's windows as lym's own wherever the answer key asks, including the change description's account of that case."
  - "Every other place in internal/kwinplace that asks whether a window or a desktop is the hub's own (planner.go, flow.go, retile.go: planRetile, putBack, gridOrder, otherWindows, gridStands, the report of seen windows): with `hub` now holding other hubs' windows, settle whether any path moves, rehomes, renumbers, reports or records another hub's window, or computes room or order wrongly when those windows are present."
  - "internal/kwinplace/places.go readOtherPlaces and its callers: follow ReadPlaces down through state.ReadJSON and settle what reading another hub's places file does to that hub's checkout (lock files, directories), whether it can block or stall a placement while the placement lock is held, and what an absent or unreadable file yields."
  - "The scope of the placement lock: settle whether it serializes placements across hubs or only within one, and whether the diff's comments and the change description say anything the lock's real scope does not bear out."
  - "internal/reedcli/retile.go otherHubBoltDirs and otherHubBoltDirsIn, with hubregistry.Live: settle whether the own hub is always left out (symlinked or differently spelled hub paths against location.HubPath and window.hubPath), what effect it has on Plan's own-worktree exclusion if it is not, and what stale or duplicate record entries or a reused pid and title in another hub's places do."
  - "internal/reedcli: every caller that builds a kwinplace.Request or RetileRequest (place-window, watch-window, retile, and any other). Settle whether each passes the other hubs, and which of the added behaviour, the wiring included, no test covers."
  - "_lym/landing/summary.md: check each claim against the diff, in particular what the Tests section says each of the three flow tests pins, and the Merge danger door and blast radius."
  - "Doc comments, the `retile` verb help, internal/kwinplace/doc.go and internal/reedcli/doc.go: settle whether each statement about which windows count and which are moved matches the code, and whether any comment or document the diff left unchanged still says only the hub's own windows count."
---

Seed focus for round 1.
The diff widens the set of windows treated as lym's own, so the main risk is a path that was written on the assumption that every counted window belongs to the placing hub.
