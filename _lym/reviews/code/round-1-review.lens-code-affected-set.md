```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each changed signature, key, message and behaviour, I list what reads it and whether the diff keeps that reader correct.

**Per change: the affected set, covered or not**

1. **The registry methods on `shuttleengine.AccountKeeper` (Register, Unregister, RegisteredAccounts, OperatorLaunch).**
   - Callers are `claudecli/machine.go`, `machinecli/cli.go`, and the battencli, boardcli, shuttleengines and tokencount tests. All are covered.
   - The only implementer is claudeengine, and the build checks it. Covered.
   - Stale: the `PickAccount` doc in `shuttleengine/accountkeeper.go:14` still says "an account the hub does not register". Finding 1.
2. **Wording that moves from "the hub registers" to "the machine registers".**
   - The refusal text tests in battencli, boardcli, hubgeom, claudeengine and claudecli are updated. Covered.
   - Stale comments the diff leaves:
     - `claudeengine/doc.go:91`
     - `battencli/accountpick.go:38`
     - `boardcli/doc.go:45`
   - Finding 1 covers these.
3. **`claude.registered_accounts` retires.**
   - Updated: config.go's Categories, OpenMaps and RetiredKeys; `template.yaml`; the configreg test; the `dobbyengine/template.yaml` comment; `docs/reference/claude-accounts.md`; the claudeengine doc.
   - A grep for the key outside the diff finds no other reader. Covered.
4. **`HasMachineLayer` in configengine.**
   - Callers are `LayerFile` and the two cases in `configcli/hubwide.go`.
   - The only other module with a retired machine key is gateslot, which already had machine keys, so its behaviour does not change. Covered.
5. **Account launchers in `desktoplauncher`.**
   - `machinecli/start.go:436` uses `Shortnames`, which still matches only `lym-hub-`.
   - `overview.md` and the desktoplauncher doc are updated. Covered.
6. **Machine start's account-launcher result fields.**
   - The start_test, the machinecli doc and the cli.go Long text are updated, and `overview.md:963` gets a line. Covered.
7. **A default usage record is no longer written by the status line.**
   - No production reader of a `default` usage record turned up. The search for usage readers keyed on `default` came back empty. Covered.
8. **New lymdirs constants.** The lymdirs doc is updated. Covered.
9. **The status line's `Long` text and `account show` text.** Updated. Covered.
10. **Commit trailers.**
    - Each trailer names the test it loosens, except one: the `TestConfigModules` trailer (finding 2).
    - No `Pattern-Departure:` trailer exists, and none is needed.
    - The round declares no PATTERN changes, so none must land.

**Findings**

1. **LOW · consistency** — `internal/shuttleengine/accountkeeper.go:14`, and the same wording at `internal/shuttleengine/claudeengine/doc.go:91`, `internal/battencli/accountpick.go:38` and `internal/boardcli/doc.go:45`.
   - These doc comments still say the hub registers accounts ("an account the hub does not register", "the hub registers it", "a number the hub does not register").
   - The diff moves registration to a machine-wide registry and rewrites the same wording everywhere else.
   - Evidence: grep output at those lines.

2. **LOW · consistency** — the commit trailer on 5f113a72f; the test is in `internal/configreg/configreg_test.go:246-301`.
   - The trailer `Loosened-Check: TestConfigModules — …` names a test that the diff does not change.
   - The test whose expectations it removes is `TestModules_EveryTemplateKeyClassified`: the `wantLocalDenied` entry and `wantMachineKeys` for claude.
   - So the loosened check has no trailer that names it. The cause given (the key left the template) is sound.
   - Evidence: diff piece `008-internal-configreg.diff` lines 5-23, and the `git log` of the range.

**Tool calls**
- Grep for stale per-hub registration wording outside the diff: the manifest held only the diff's own lines, not the untouched code that describes them.
- Grep for `AccountKeeper` implementers and users, readers of a `default` usage record, and readers of launcher names: to find callers outside the diff.
- Grep of contracts, docs and plugins for registration wording, plus reads of the three stale doc lines: to check docs and stencils outside the diff and read the lines exactly.
- Grep of `docs/overview.md` for any `lym claude` verb listing: to check whether the overview needed the new verbs.

I created no throwaway repository.
