```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. It traces each change in the diff to a goal point of the board entry, and each goal point to the changes that build it.

**Decisions.** The entry under the record's `## Goal` has these goal points. The record holds no `Added after Discussion` entries.
- **G1:** one switch per hub, `area.enabled`, off by default now (decision-record.md:10).
- **G2:** `lym beam start` and every other verb that boots a hub's tmux server read `area.enabled`. On, the hub boots inside its area through the supervisor. Off, it runs as it does today (decision-record.md:14-15).
- **G3:** `lym config` shows and sets it like any hub key (decision-record.md:16).
- **G4:** a change takes effect at the hub's next start, which the verb says (decision-record.md:16).

**Changes and what they trace to.**
- **C1** The `area` config module: `areaengine/config.go` with `ConfigModule`, `EnabledKey`, `Config`, `ConfigSpec`, `LoadConfig` and `Enabled`, plus `template.yaml` with `enabled: false`. Traces to G1.
- **C2** The module's registration in `configreg.Modules`, and the hub-wide test list in `configreg_test`. Traces to G3 (and G1).
- **C3** `configreg.Module.WriteNotice`, `areaengine.SwitchNotice`, and `configcli.reportHubWrite` taking the module and emitting `notice`. Traces to G4.
- **C4** The wording of `configcli.buildConfigLong` (commit f36b9e16, "config Long fits its cap"). Forced by C2, since adding `area` to the hub-wide list lengthened the Long text.
- **C5** `areaengine.AreaOn` and the `Proc.IsAreaHub(lymConfigDir, hubPath)` signature change. Also its callers: `areacli` `findAreaHub`, `HubRefusal`, `hubgeom.areaStanding` and `hubregistry.areaOff`. Traces to G2: the area is on only with the switch on, and off runs as today.
- **C6** `hubgeom.areaBoot`: with the switch on and no area file it returns `refuseBootWithoutAreaFile`, naming `lym area init`. Traces to G2: on means the boot goes through the area, so it never boots outside one.
- **C7** `lym area init`: the refusal of a hub that already has an area file, the `next` output field, and the new Short and Long text. Forced by C5, since `hubWithoutArea` no longer catches a hub whose file exists with the switch off.
- **C8** `noAreaHubRefusal` naming the switch, and the `areacli` group Long. Forced by C5.
- **C9** `OpenRegularBeneath` moving from `slackengine` to `areaengine`, with `slackcli` and `slackengine` call sites updated. Forced by C1: `Enabled` needs the no-link opener, and `areaengine` cannot import `slackengine`.
- **C10** `areaengine.UserConfigDir` split out of `AreaFile`. Forced by C5's `hubregistry` caller.
- **C11** `docs/overview.md`, the `areacli`, `areaengine` and `hubgeom` doc.go files, and the `hubgeom.go` and `hubregistry.go` doc comments. Forced by C1, C5 and C6.
- **C12** Tests that turn the switch on beside an area file: `inside_test` rows, `hubregistry` `TestAreaOff`, `creelcli`, `hubgeom`, `cmd/lym` area-hub refusal, and `areacli` `enableArea` with the strand-env change. Forced by C5, and they check C3.
- **C13** The `ASupervisedRelayOfNoSupervisorIsRefused` before/after comparison and `recordNames`. Forced by C12's `enableArea`, whose config write commits through a background push.
- **C14** The `configreg` gofmt commit (9485fd6e9). Forced by C2.

**Decisions and the changes that build them.**
- **G1:** C1 and C2.
- **G2:** C5 and C6, for the boot inside the area and the off path. The `lym beam start` from a host shell does **not** boot inside the area through the supervisor; see finding 1.
- **G3:** C2, through the existing hub-wide config verb.
- **G4:** C3.

**Findings**

1. **MEDIUM, class `scope`.**
   - **Location:** `internal/hubgeom/areaboot.go:30-31`, and the guard at `internal/areacli/guard.go:60-63`.
   - **Summary:** G2 asks that `lym beam start` with `area.enabled` on boot the hub inside its area through the supervisor. The diff leaves `beam start` from a host shell refused by the existing guard, naming `lym area start`. The diff makes no change for `beam start`. The change description justifies this as its own design decision, not as a parent correction (summary.md:32-34). G2's "on, the hub boots inside its area through the supervisor" is therefore built only for verbs already running inside the area.
   - **Evidence:** decision-record.md:14-15; summary.md:32-34; areaboot.go:30-31 (`case outside: return refuseBootOutsideArea`).
   - **Fix:** the parent should rule whether that refusal satisfies G2. If it does not, `beam start` from a host shell over a hub whose switch is on starts the area (as `lym area start` does) and boots through the supervisor.

2. **LOW, class `scope`.**
   - **Location:** `internal/areacli/guard.go:60-63`.
   - **Summary:** The entry's Seen asks that choosing between area and no area be easy (decision-record.md:6), and G3 asks that `lym config` set the switch like any hub key. On a stopped area hub with the switch on, though, `lym config area` from a host shell is refused by the guard. Turning the area off then takes `lym area start`, a write from a pane of the hub's server, and `lym area stop`. The alternative is removing the area file by hand. The change description records this (summary.md:35-37), but it leaves the "off" direction of the choice costly.
   - **Evidence:** guard.go:60-63 (`config` is not exempt, so `refuseOverAreaHub` runs); summary.md:35-37.
   - **Fix:** the parent should rule whether `lym config area` should be exempt from the guard over an area hub from a host shell. The other option is to accept the current cost.

No unrequested scope found: every change other than C1–C3, C5 and C6 is an edit those changes force.

Tool calls: none. I created no throwaway repositories.
