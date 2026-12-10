```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced every function and branch the diff adds or changes with a concrete input. None of them gives a wrong result, swallows or misreports an error, or leaves state inconsistent on a failure path. No findings.

**Cases run:**
- **`orchengine.roleValues`**
  - With every request on: each request marker is set to "on" and `request_unpointed` to "".
  - With `code_review` off: its marker is "" and `request_unpointed` is "on".
  - This matches the old inline code in `RenderRoleFile` exactly. With the nil `Requests` seam, `requestsOf` falls back to `everyRequest`, which equals the old loop. Correct.
- **`orchengine.HubRole`**
  - Input: `roleValues(everyRequest())`, filled with no optional markers and not single-line.
  - The values are the same ones the old nil-seam render filled without error. The conditional request bullets render, and the unpointed bullet is dropped.
  - A fill error returns `"", nil, err`, unwrapped beyond `fill`'s own "orch: fill" prefix. Correct.
- **`orchengine.listedSideFiles`**
  - Real role, side-file lines 35–57:
    - `"- \`role-run-calls.md\`: before …,"` splits to name `role-run-calls.md` and its event.
    - The next line, `"  and before you change …"`, is indented and non-blank, so it is joined with one space.
    - The `{{- if}}` blocks trim to plain bullets, each parsed the same way.
    - The `request_unpointed` bullet opens `"- A request"`, not ``"- `"``, so it is skipped. Its continuation is not joined because `continuing` is false.
  - Edge cases:
    - A blank line resets `continuing`.
    - A bullet naming a file that is not in `OnDemand` is skipped and resets `continuing`.
    - A side-file bullet that ends right at the colon, followed by a continuation line, would give an event with a leading space. No role line has this shape, so it is not reachable. Correct.
- **`heddleengine.RenderOrchPrompt`**
  - With no reader installed it returns `false, nil` and writes nothing.
  - A reader error is wrapped as "read the orch role: …".
  - A `ReadLayers` error is returned unwrapped and wrapped by each caller. Correct.
- **`heddleengine.orchPromptText`**
  - Input: shipped glossary (orch-prompt), a repository entry with a condition, an override warning set, and an empty side-file list.
  - The intro ends with "\n", so a blank line precedes each `##` heading.
  - `Ordered` puts the shipped entries first, with any override text, then derived, then repository. Derived holds only the settings entry, which no orch-prompt filter matches.
  - The condition note is appended, the fence widens past backtick runs, and an empty side-file list renders the table header with no rows. Correct.
- **`heddleengine.writeChanged`**
  - Same bytes: returns `false`.
  - Missing file: writes it and returns `true`.
  - Read error other than not-exist: returns an error naming the file.
  - Same behaviour as the old `RenderOverview` body, with the name parameterised. Correct.
- **`Replayer.Claims`**
  - `ORCH.md` is now claimed by heddle.
  - A commit touching only `ORCH.md` (for example, a reconcile-walk commit) reaches `Apply` with no `heddle.json` file, so the base, parent and commit bytes are nil. That is the same path a `HEDDLE.md`-only commit already took.
  - The empty stores apply no change, and both files are re-rendered from origin. Correct.
- **`Replayer.Apply`**
  - `Empty` is now `!applied && !rendered && !orchRendered`. With only `ORCH.md` differing, the result is not empty, so the commit is not dropped as empty. That is correct.
  - A `RenderOrchPrompt` error aborts the replay, the same way a `RenderOverview` error already did. The only new error source is a fill failure of the role embedded in the binary, which fails the same way on every run of that build and is covered by `TestHubRole`.
- **`heddlecli.saveLocked`**
  - When the `ORCH.md` render fails after the save and the `HEDDLE.md` render, it returns an error that names `ORCH.md` and the way forward. This mirrors the existing overview-failure branch. Correct.
- **`hubreconcile.reconcileHubWide` snapshot**
  - When `ORCH.md` is missing, `snapshotFile` stores nil. On a failed commit, `restoreConfig` deletes the file the walk created; on an existing file it writes the prior bytes back.
  - `configChangeDrafts` reads only module config paths, so the extra `prior` key records no event. Correct.
- **`hubreconcile.renderHeddleFiles`**
  - When the overview render fails and the `ORCH.md` render succeeds, it logs a warning naming the overview, continues, and returns `["ORCH.md"]`.
  - When nothing changed it returns nil, and appending nil to `written` is a no-op. Correct.
- **`cmd/lym orchRoleReader`**
  - A `HubRole` error is returned with a zero `OrchRole`.
  - The `SideFile` → `OrchSideFile` conversion compiles, since both structs have the same fields. Correct.
- **`InstallOrchRoleReader`**
  - Swaps the pointer and returns a restore function. It is called once per pre-run, under the same guard as the heddle replayer, so every process that replays heddle files has the reader. Correct.

**Findings:** none.

**Tool calls:**
1. Read `internal/hubreconcile/walk.go` for `snapshotFile`, `ownWrites` and the walk's Write closure, to run the snapshot and restore paths. The manifest held only the diff hunks.
2. Read `walk.go` for `failRestoringConfig` and `restoreConfig`, and `events.go` for `recordConfigChanges`, to see how a nil snapshot of a new file is restored and whether the extra `prior` key records events.
3. Read `internal/heddleengine/shipped.go` for `Layers.Ordered` and `events.go` for `configChangeDrafts`, to check the order of override and derived entries and the event filter.

I created no throwaway repositories.
