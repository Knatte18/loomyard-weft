```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change the diff makes, this traces the code, tests, docs and rules that call it or describe it, and checks whether they still match.

**What each change touches, and whether it stays correct**

- **`Deps.PullBolt` seam added and `Deps.BoltHold` made local-only** (`internal/tenderengine/report.go:109-113`)
  - `tendercli.HubDeps` (`internal/tendercli/deps.go:139-140`) is the only builder that sets `BoltHold`, and it now sets `PullBolt` too: covered.
  - `internal/hibernateengine/world_test.go` builds a `tenderengine.Deps` with neither seam: unaffected.
  - The `tenderengine` doc (`internal/tenderengine/doc.go:58-60`) was updated in the diff: covered.
- **`boltHoldState` split into `pullBolt` and a `boltHoldState` that pulls nothing** (`internal/tendercli/runintents.go:198-232`)
  - The only callers are the two lines in `deps.go`: covered.
  - No `tendercli` test asserts that `boltHoldState` pulls: none to update.
  - `ownerElsewhere` keeps its own pull: unaffected.
- **`Resume` now reads the hold under the lock, and a slug refusal can come from inside it** (`internal/tenderengine/resume.go:142-208`)
  - `tendercli/cli.go:331` is the caller: unaffected.
  - The `tendercli` doc's Bolt hold section (`internal/tendercli/doc.go:51-52`) is still accurate.
  - The `tenderengine` doc's Bolt hold section was updated: covered.
  - `Resume`'s own doc (`resume.go:126`) is now wrong: **finding 1**.
  - `ResumeRequest.Clear`'s doc (`resume.go:29-30`) is still accurate.
  - The `tenderengine` tests in `resume_test.go` (rows at lines 474-497 and 563-578) still hold for the path before `Clear`.
  - The message a caller sees for the bolt-hold refusal now depends on which path refuses: **finding 2**.
- **`readResumeHold` added**: an internal helper with only the two call sites in `Resume`: covered.
- **Docs and rule documents**
  - In `docs/overview.md`, every line that mentions an adopt hold or `bolt-hold` concerns another subject (lines 562 and 1069), so nothing there describes when a resume reads the hold.
  - Grepping `pattern/` for `ReadOwners` and `PullBolt` found nothing. PATTERN-refusal-way-forward still holds, because every new or moved message names its way forward.
  - The directive declares no PATTERN change, so nothing is owed under "Declared PATTERN changes landed".
- **Commit messages**: no `Pattern-Departure:` or `Loosened-Check:` trailer is needed. The first commit carries a `Root-Cause:` trailer. The second commit's subject is out of convention: **finding 3**.

**Findings**

1. **MEDIUM, consistency: `Resume`'s doc says a refused slug has nothing cleared, but that no longer always holds.**
   - Location: `internal/tenderengine/resume.go:126`, which reads: "It refuses a slug whose own entry is a bolt-hold one, with nothing lifted or cleared."
   - The diff adds a second refusal inside `liftEntries` (`resume.go:164-168`). By then `req.Clear` has already run (`resume.go:158-162`).
   - So when an adopt lands between the two checks, the slug is refused after its pause intent was cleared, committed and pushed (`internal/tendercli/runintents.go:77-81`).
   - The diff's own inline comment (`resume.go:148`) and the change description admit this window, but the function doc that states the contract was left unchanged.
   - Fix: qualify the doc line, for example "nothing lifted, and nothing cleared unless an adopt lands after the first check".
2. **LOW, consistency: the same bolt-hold refusal now reaches the caller in two forms.**
   - Location: `internal/tenderengine/resume.go:204-205`, together with `internal/pauserecord/record.go:135-136`.
   - Refused before the lock, the message is the bare `tender: &lt;slug&gt; is held by an adopt on machine ...`.
   - Refused inside the lock, the error passes through `pauserecord.Update`, which prefixes it with `update pause record &lt;path&gt;: `. A failed hold read inside the lock gets the same prefix.
   - The new test row only checks `strings.Contains` (`resume_test.go:145`), so it cannot catch the difference.
   - The way forward is still present in both forms, so this is a message-consistency gap only.
3. **LOW, consistency: the second commit's subject uses a prefix the repository's history doesn't use.**
   - Location: commit `edb37895`, subject `fix: hold the adopt-race hub resume test to the held pair alone, which a lift must not push`.
   - The repository's subjects are plain imperative sentences or name a package prefix (`tender:`, `reed:`); `fix:` names no package.
   - The commit only narrows a test fixture that the first commit added, and its subject describes that change accurately.

I created no throwaway repositories.

Tool calls:
1. Grepped `tendercli` for callers of `pullBolt` and `boltHoldState`, the docs and stencils for adopt-hold text, and the code for "nothing cleared" wording. My context did not have the full caller set or the docs.
2. Grepped `docs/overview.md`, the `tendercli` sources and the PATTERN background files for hold or resume text. I needed to know whether any rule document describes when a resume reads the hold.
3. Read `internal/tendercli/doc.go:40-62` and the hold lines in `overview.md`, to confirm whether the CLI doc stays accurate.
