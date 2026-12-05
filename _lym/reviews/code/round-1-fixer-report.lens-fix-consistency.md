```yaml
lens: fix-consistency
outcome: reported
```

Lens: fix-consistency. I found no BLOCKING issues and two LOW ones.

**LOW — F4's fail-closed rule is stated in one doc only.**
- Changed text: the `IsAreaHub` doc comment in `internal/areaengine/file.go:207-210` now says a switch that cannot be read counts as on.
- Four twin definitions of the area-hub rule were left unchanged:
  - `internal/hubregistry/hubregistry.go:109`
  - `internal/hubregistry/doc.go:17` (also edited in F9)
  - `internal/areacli/hub.go:64`
  - `internal/areacli/doc.go:6`
- Each states the rule as "area file exists and `area.enabled` is on, or a scope holds a process". Each also implies that an unreadable switch is an error or false.
- `FindAreaHub`'s own doc says it "answers false when no ancestor is an area hub". Under F4 an unreadable switch now makes the hub an area hub, so an ancestor with a broken switch is found.
- The F9 rewrite of `doc.go:17` was the one chance to carry the rule across, and it left it out.

**LOW — the summary never mentions F4 or F13.**
- Changed text: `_lym/landing/summary.md` was edited for F10 and F11 only.
- The F13 behaviour is missing from it: `RefuseSpawnOutsideArea` now refuses a dobby or creel daemon spawn when the switch is on and there is no area file. The summary's "Every verb that boots … reads the switch" bullet covers the boot only.
- Its design-decision bullet on a switch turned off from inside says nothing about F4: an unreadable switch now counts as on and keeps the hub an area hub. A reader of the summary alone would miss both changes.
- The `Tests` section also omits the two new tests, `TestSwitchOnWithoutAreaFileRefusesBootAndSpawn` and the `IsAreaHub_AreaFileAndUnreadableSwitchCountsAsOn` row.

Checked and consistent:
- F1's degrading-caller list in the pattern matches the pinned set in the test.
- F3's `continue` guard and the wrapped `t.Run` both sit above a comment giving the reason.
- F5 and F13 refusals share the `lym area init` wording with `refuseBootWithoutAreaFile`, and `internal/hubgeom/doc.go:28` still describes `RefuseSpawnOutsideArea` accurately.
- F6 drops `recordNames`, and I saw `slices` and `time` still in use elsewhere in that file.
- F12's wrapped error is the text `HubRefusal` now returns through `AreaOn`.

Calls made:
1. `sed` of `internal/hubregistry/hubregistry.go:100-135`, plus a grep for the area-hub rule wording across `internal`, `docs` and `pattern`. My context lacked `hubregistry.go` and the other docs that restate the rule.

No throwaway repositories were created.
