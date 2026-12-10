```yaml
lens: code-affected-set
outcome: reported
```

**Lens code-affected-set:** what each change forces outside the lines it touches.

**Per change, the set found and whether the diff covers it**

1. **`Launch.Warning` → `reedengine.Strand.Warning` → `@lym_warn` → bar.**
   - Covered:
     - `AddSpec.Warning`, `addStrandLocked`, `strandAddSpec` in `reed.go`, and `Open`'s `AddSpec`.
     - `setStrandPaneOptionsLocked`, its re-apply at `paneoptions.go:79`, and `windowWaitFormat`.
     - The reedengine doc, `attach_test`'s count and the `spawn_test` row.
   - Not covered: the in-run relaunch path. `relaunchUnderAccount` hands reed a `RelaunchSpec` with only `Cmd`, `ResumeCmd` and `SessionID` (`internal/reedengine/hold.go:16-20`). `RelaunchStrand` keeps the stored `Warning` and launches with it (`hold.go:110-113`).
2. **`launchWithTenter` signature `(role, launch) (Launch, error)` and the new `prepareLaunch`.**
   - Callers covered: `launch()`, `relaunchUnderAccount`, `relaunchForReprompt` and `Open`.
   - The error wrap moved from `launch()` into `prepareLaunch`, so the relaunch error now reads "prepare the relaunched session: shuttle: prepare run: …". This is cosmetic and not a finding.
3. **New `SetNotifier` duty: the "not enforced" notice to the parent or orch.**
   - Wired only where `SetNotifier` is already called: `loomcli/wiring.go:718`, `battencli/drive.go:571`, `burlercli/wiring.go:149` and `webstercli/wiring.go:208`.
   - No notifier on these `NewRunner` sites:
     - `orchcli/cli.go:285`, the orch's own session.
     - `shuttlecli/cli.go:144`, `lym shuttle run`.
     - `tendercli/deps.go:426`, `gatecli/cardfixer.go:143`, `creelcli/delivery.go:139` and `weavercli/wiring.go:45`.
     - `battencli/wire.go:1385`, `battencli/cancelcmd.go:595`, `pairteardown/cancel.go:272` and `loomcli/looparm.go:212`.
   - Not covered (finding 2).
4. **`orchengine.Session` gains `TentingChanged`.** Implementors are `orchcli/session.go` and `fakeSession`. Covered.
5. **`RunState.Tented`.** Written by `launch`, `relaunchUnderAccount` and `relaunchForReprompt`; read by `restartOnTentingChange` and `TentingChanged`. The record is tolerant JSON with `omitempty`. Covered.
6. **`relaunchUnderAccount` now also serves `relaunchTenting`.** Its doc comment and log lines still describe only an account switch. Not covered (finding 3).
7. **The `tenting` package: `Confinement.Values`, `runArgs` in `Argv`, `ForAgent`, `Check`, `DeclaredPlaceholders`, and `lymdirs.TenterConfigDirName`.**
   - The `gatecli` gate confinement builds `Confinement{Tenter, ConfigDir}`, so `Values` is nil and the gate is unchanged. Covered.
   - Callers covered: `claudecli/machine.go` and `shuttleengine/tenter.go`.
   - Docs covered: `docs/overview.md` package line, `claudecli/doc.go`, `shuttleengine/doc.go` and `template.yaml`. A search finds no other doc or stencil still saying a session reads the worktree's `_tenter/`.
8. **`PATTERN-sole-parsers` list entry.** The diff adds the entry its own rule asks for. The rule's premise, one parser per format, conflicts with an existing tenter parser that lym already links (finding 4).
9. **File moves (`checkResume`, `heldTurnEnd`, `strandAddSpec`, `creelFailed`) and the lowered ratchet entries.** Named in commits ce227413 and c629f97. Only lowering, so nothing loosened. Covered.
10. **Commit messages.** The claims in 283992ce, c629f97 and ce227413 match the diff. There is no `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed.

**Findings**

1. **MEDIUM · design · `internal/shuttleengine/accountrelaunch.go:290`, `relaunchUnderAccount`'s `reedengine.RelaunchSpec`.** A tenting restart never updates the strand's `Warning`.
   - Turning the switch off leaves a stale "⚠tenter lacks …" on the bar of a session that now runs outside tenter.
   - Turning it on, on a machine missing a layer, shows no warning on the bar.
   - This breaks the record's "warns once per start, on its status bar".
   - Evidence: `RelaunchSpec` at `internal/reedengine/hold.go:16-20` has no `Warning`. `RelaunchStrand` at `hold.go:110-113` relaunches with the stored strand, and the new launch's `Warning` is dropped.
2. **MEDIUM · design · `internal/shuttleengine/tenter.go:651-661` `noticeNotEnforced`, against the `NewRunner` call sites.** The record's "by mail to the orch" reaches the orch only from the four runners that call `SetNotifier`.
   - The orch's own session (`orchcli/cli.go:285`), `lym shuttle run` (`shuttlecli/cli.go:144`) and the other runners listed in item 3 only log the notice.
   - `docs/overview.md` ("tells the run's parent") and `template.yaml` ("warns and tells the run's parent") claim the notice for every session.
   - Evidence: the grep of `SetNotifier(` matches only `loomcli/wiring.go:718`, `battencli/drive.go:571`, `burlercli/wiring.go:149` and `webstercli/wiring.go:208`, beside the `NewRunner` list.
3. **LOW · consistency · `internal/shuttleengine/accountrelaunch.go:236-247`, the doc comment of `relaunchUnderAccount`, and its log lines at `:292` and `endFailedRelaunch` `:371`.** They still describe only "the switched account", but the function now also runs the tenting restart.
   - A tenter refusal during a restart logs "the relaunch under the switched account failed".
   - Evidence: the `accountrelaunch.go` read above, and `tentingrestart.go:248` calling it with `relaunchTenting`.
4. **MEDIUM · design · `internal/tenting/tenting.go` `DeclaredPlaceholders` and `pattern/PATTERN-sole-parsers.md:30`.** The grants file already has a parser that lym links: the tenter module at `go.mod:8`, v0.2.0, exports `tenter.LoadPolicy` and `ParsePolicy`, whose `Policy` carries `Placeholders` (`facade.go:247-261`).
   - The diff adds a second, partial yaml parse of tenter's format and lists it as the sole parser.
   - So PATTERN-sole-parsers ("Each on-disk format has one parser") is met only in name.

Tool calls (2):
- Searched docs, stencils and Go for stale `_tenter`/start-root wording, `PATTERN-reed-panes`' display-only list, and `RelaunchStrand`'s pane-option handling. My context held no repository-wide search for these.
- Read `RelaunchStrand` in full, `setStrandPaneOptionsLocked`'s callers, the `Session` implementors and CLI help mentions of tenter. My context held only `RelaunchStrand`'s first lines.

I created no throwaway repositories.
