```yaml
lens: forced-edits
outcome: reported
```

Forced-edits review of the plan: what each card's change forces outside the members it names.

- **LOW, card 10 (run-watch posts now carry a run tag):** a doc comment the change makes false is on no card. `internal/dobbyengine/runwatch.go:35` says `RunWatchDeps.Post` "posts one untagged line about the run slug to the nearest live orch". Card 10 tags the post with `PostTags{Run: slug}` and hands it to the module. No card lists `internal/dobbyengine#RunWatchDeps`. Card 10 covers the two beamcli comments, `internal/beamcli/dobbydeps.go:583` and `:1042`, through `hubDobbyDepsStarting` and `knockOffDeps`.
- **LOW, card 10 (the dobby's seams hand their lines to the module):** only part of the set of seam docs is updated. These still say the line is posted to the orch, and no card lists them:
  - `internal/dobbyengine#Deps` (the `Notice` field doc, "posts one line to the nearest live orch", `internal/dobbyengine/loop.go:152`)
  - `internal/dobbyengine#RunNoticeDeps`
  - `internal/dobbyengine#KnockOffDeps` (the `Orch` field doc, `knockoff.go:118-120`)
  - `internal/dobbyengine#TriageDeps`, `internal/dobbyengine#IntakeDeps`, `internal/dobbyengine#ReportDeps`

  Card 8 adds to `internal/dobbyengine/doc.go` only one sentence, about the chase line.
- **LOW, card 6 (`postNotice` and `PostAsProgram` now apply `RunPostReceiver` to run-tagged posts):** a file comment is stale. `internal/orchcli/notify.go:1-5` says each Notify function differs only in which orch it reaches. No card names the file, and `internal/orchcli/doc.go` is only under `Uses`, though orchcli's notices can now go to an autonomy module.
- **LOW, card 6 (a run-tagged `PostAsProgram` now runs the hub-reading rule):** a unit test may break and no card lists it. `internal/orchcli#TestPostAsProgram_PostsOnceThroughTheProgramClient` posts with `Run: a-slug` (lookup agent's list of `notify_test.go`). If it calls `PostAsProgram` rather than the unexported `postAsProgram`, card 5's step 3 now reads `fabricengine.PrimeName` on a location that is no hub. Card 5 turns only failed lock or tick-record reads into "answer the orch", so a `PrimeName` error would come back as an error. The way forward: card 5 also answers the orch on a failed hub read, or card 6 lists the test.
- **LOW, card 2 (new `.lym/autonomy` caches):** `pattern/PATTERN-lym-files.md` ("Durable and ephemeral state") lists every run-related cache under `.lym` by name. The module's tick record, relay record and forwards directory are not added, and no card lists the file.
- **LOW, card 10 (a beam's `Deps.Tick` is no longer nil):** card 10 updates only `TestHubDobbyDeps_PrimeTickStartsThePrimesPusherAndABeamsTickNone`. I did not search the other beamcli tests for an assertion that a beam's `Tick` is nil (no calls left), so the card should name that search.

Tool calls beyond my context:
1. `lym quarry resolve` over every existing glyph the cards list; my context had no quarry answer for most of them.
2. A grep for callers of `NotifyAsker(`, `NotifyFrom(` and `parentReceiver(`, `//lym:seam` markers and "untagged" comments; this checks re-sign caller coverage and seam-test registration.
3. A second resolve pass, the enclosing glyph of the `parentReceiver` call, the orchengine tests that pin the table, creel's seam enforcement and docs naming creel verbs; the first pass's output was unparsed and these were not read.
4. `docs/overview.md`'s creel verb mentions, the `prompt_test.go` table pin, `stencils.go`'s role map and the marker and Go-value scans; these are registrations card 7 and card 1 could force.
5. `markers_test.go`, `govalues_test.go` and `prompt_test.go:200-216`; this checks whether the new stencils or the new row need a registration.
6. Every reader of `isOpenQuestion` (sweep and verbs) and the program-held rows in `awaitsreply_test.go`; this checks what card 3's predicate change forces.
