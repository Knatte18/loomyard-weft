```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes with concrete inputs and checked the result.

**Functions and branches, the case run, and the result**

- `roleRequests`:
  - Case: `releasedRunSettingsAt` fails, for example the board read fails. `err != nil` turns every request on and logs at Debug. Correct, and this is the fallback the diff intends.
  - Case: the key reads off in the orch's own config and no released task sets it. The request is off and the unpointed line renders. Correct as written, but see finding 2 for where "off" in the orch's config is the wrong reading.
- `releasedRunSettingsAt`:
  - Case: the orch runs on the prime. `beam` becomes "" and matches `ParentBeam`'s "" for the prime. Correct.
  - Case: a beam orch whose worktree name is the beam slug. Correct.
  - Case: the `board.default_recipe` lookup fails, or yields a non-string. A failure gives all-on; a non-string becomes "". Correct.
  - Case: `runprofile.Load` fails. All-on. Correct.
- `releasedRunSettings`:
  - Case: a task with nil `RunSettings` (the test row `NamedProfileSetsTheKey`). It passes. Correct.
  - Case: one released task's profile fails to resolve. The whole result becomes an error, so all-on. This is the intended conservative behaviour.
  - Case: a draft or done task with a broken profile. It is skipped before the profile is resolved, so there is no error. Correct.
- `mayStillSendMail`:
  - Case: nil status, which is how a released task is stored. Included. Correct.
  - Case: status `running · Darn-Write`. Included. Correct.
  - Cases: `draft`, `done` and `abandoned`. Excluded. Correct.
  - Case: kind `note` or `project`. Excluded. That matches the board's kinds: task, note and project.
- `profileRunSettings`:
  - Case: recipe "", profile "", no default for "". `Default("")` returns "" with no error, so the result is nil, nil. Correct.
  - Case: profile `missing`. `Lookup` errors, so all-on. Correct.
  - Case: a named profile with no block for the recipe. Error, so all-on. Conservative, and correct.
- `releasedRunTurnsOn` and `settingAt`:
  - Case: the task's own settings set the key false and the profile sets it true. The own setting wins, so off. This matches the run, which lays the task's settings over the profile.
  - Case: a nil profile. `settingAt` reads `settings[module]` on a nil map, gets nil, and returns not-held. Correct.
  - Case: the path runs through a non-map, for example `loom.code` is a bool. Not held. Correct.
  - Case: an empty list. `valueOn` returns false. Correct.
  - Case: a list naming one row. True. Correct.
- `keyOn` and `valueOn` after the split:
  - Case: a failed read. On. Correct.
  - Case: a bool or a list from yaml.v3. Behaviour is the same as before the split. Correct.
- `RenderRoleFile` request_unpointed:
  - Case: an empty request map. Every request is off, the marker is "on" and the line renders. Correct.
  - Case: every request on. The marker is "" and the condition is false. Correct. An empty condition value is accepted, as the existing request conditions already show.
  - Case: nil seams. Every request is on and the line does not render. Correct.
- `prompt_test.go` added check:
  - Case: the table's four rows. `wantUnpointedLine` is derived from `tt.requests`. For `nilSeams` it uses `everyRequest`, which is all true, so the expectation is false. Consistent.

**Findings**

1. MEDIUM, design.
   - Location: `internal/orchcli/rolerequests.go:106` (`releasedRunSettings`, parent filter).
   - Summary: the filter decides which runs can mail this orch from `boardengine.ParentBeam` over the board's current project links. The orch that actually receives a run's mail is the pair's recorded parent, which `hubgeom.ParentOf` reads from the origin record first. A running task moved to another project, or a member whose beam project has since been marked done, sends its request mail to its recorded parent orch. That orch's role then drops the pointer, and the mail is caught only by the generic unpointed line.
   - Evidence:
     - `internal/hubgeom/parentof.go`, the `ParentOf` doc: "A pair's origin record decides … Only when the slug has no origin record does the local board decide".
     - `pattern/PATTERN-config-layers.md:156`: "A task moved to another project reads the new project's chain, while `hubgeom.ParentOf` still lands it on its recorded parent".
     - `internal/boardengine/parentbeam.go:31`: done projects are skipped.
2. LOW, design.
   - Location: `internal/orchcli/rolerequests.go:81` (`roleRequests`, the `keyOn` over the orch worktree's lookup).
   - Summary: the orch's own lookup stacks its anchor's local override layer, and the request keys are `CategoryNone`, so they are open to that layer. A local `false` over a tracked `true` reads off for the orch. A task's pair does not inherit the orch anchor's local layer, though: Seed-Child rewrites the pair's local layer to the task's run settings, so the run sees the tracked `true` and sends the mail.
   - Before the diff, `settablePerTask` kept every request pointer on, so this pointer is newly dropped. Only the fallback line covers it.
   - Evidence:
     - `internal/driftengine/config.go:208`: `"judge_ask_parent": configengine.CategoryNone`.
     - `internal/fabricengine/junctionnames.go:57`: `ConfigDirs` includes the `Anchor`.
     - `pattern/PATTERN-config-layers.md:61`: Seed-Child rewrites the pair's local layer.

I created no throwaway repositories.

**Tool calls**

1. `configreg.SettingLookup` and the categories of the request keys: my context lacked which layers the lookup stacks and whether the request keys are open to the local layer.
2. The board kinds and `hubgeom.ParentOf`: my context lacked the full kind set and how a run's real parent orch is decided.
