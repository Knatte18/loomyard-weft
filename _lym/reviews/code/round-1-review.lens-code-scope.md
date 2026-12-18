```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, which traces each of the diff's changes to a goal point in the board entry and checks each point for a change that builds it.

**Decisions.** The answer key is the decision record alone, and it holds no `Added after Discussion` entries.
- G1: the board admits `profile` in a run session's writes to a task on a hub its own hub lists in `creel.sandbox_hubs`, on create.
- G2: the same holds on a later upsert.
- G3: on its own hub, and on any hub not listed, a run session still sets no profile.
- G4: a profile whose block sets `beam.autonomy` stays refused to a run session everywhere.

**Changes and the decision each traces to**
- C1, `internal/boardcli/runsettings.go:70-116`: `prepareEntrySettings` splits off `runSettingsChanged`, keeps the looked-up profile as `chosen`, and passes `profileAlone` when the profile is the only changed value. Traces to G1 and G2.
- C2, `internal/boardcli/runsettings.go:184-253`: `refuseRunSettingsCaller` sends a non-orch run session's profile-alone change to `refuseSandboxProfile`, which allows it only when `Board.SandboxOwnerRun` reports true. Traces to G1, G2 and G3.
- C3, `internal/boardcli/runsettings.go:245-265`: `autonomyBlock`, and the refusal of a profile with any block setting `beam.autonomy`. Traces to G4. Off a sandbox hub, the general refusal from C2 already covers G4.
- C4, `internal/boardengine/board.go:96-104` and the comments in `board.go:45`, `config.go:76-79` and `doc.go:441`: the exported `Board.SandboxOwnerRun`. Forced by C2, which needs the board's sandbox permit.
- C5, `internal/boardcli/doc.go:79-80` and `internal/sandboxhub/doc.go:9`: doc updates. Forced by C1 to C3, which made the old text stale.
- C6, `internal/boardcli/verbs_test.go:1261` and `:1402-1477`: the new subtest. Forced test for C1 to C3.

**Decisions and the changes that build each**
- G1: C1 and C2.
- G2: C1 and C2.
- G3: C2. It relies on `sandboxhub.Permits`, which refuses the session's own shortname and any hub not on the list (`internal/sandboxhub/sandboxhub.go:36-43`).
- G4: C3 on sandbox hubs, and C2's general refusal elsewhere.

**Findings**
1. LOW, class `scope`, at `internal/boardcli/runsettings.go:110-113` and `:199-203`. The admission is not limited to task entries. `profileAlone` is set whatever the payload's or the stored entry's `kind`, so a sandbox-owner run may also set the profile of a note on the sandbox hub. The goal admits `profile` in the writes "to a task" only. Evidence: `prepareEntrySettings` reads no `kind` before it builds `profileWrite` (`runsettings.go:89-113`).

No other unrequested change, and no goal point without a change.

Tool calls: none. Every file this lens needed was already in the inherited context.
