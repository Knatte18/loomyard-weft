```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to a goal point, and each goal point to the changes that build it.

**Per change**

| Change | Traces to |
|---|---|
| `contracts/specs/loom-plan-spec.md:359-360`: a verify failure no source edit can fix gets no fixer | "Correct what the docs say wrongly". The code changed in range, in d7b5a4c8e (`internal/weaverengine/failedstep.go:41`, `verify.go:310`). |
| `docs/hub-view.md:292-293`: the dossier is added to a run's records | Same goal point. Changed in range by 5c26b7b6b (`internal/viewcli/records.go:86`). |
| `docs/overview.md:409`: an autonomy cell write also triggers the hub reconcile | Same goal point. Changed in range by cbcec9270 (`internal/configcli/hubwide.go:145`, `internal/hubgeom/hubgeom.go:55`). |
| `docs/shared-libs/configengine.md:173-174`: the same trigger | Same goal point and commit. It completes an existing list of triggers. |

No change is untraced. All four files are in the named scope.

**Per goal point**

- **Scope** (`README.md`, `docs/` and `contracts/specs/`, less research and benchmarks): held by all four changes.
- **What to check** (claims about code changed since `c2fcc0054`): built by the four changes, but incomplete; see finding 1. I found no earlier landed round of this job in the commit log, so `c2fcc0054` is the right start.
- **Read the code first, and file a note where a `PATTERN.md` rule or a spec sides against the code**:
  - The four corrections match the code I read.
  - I met no text that a rule or another spec sides with against the code, so no note was due.
  - The `docs`-labelled board list shows none from this run.
- **Delete a text with no subject, add no sections**: no section was added. I found no in-scope text that lost its subject in the range.
- **The change description lists each corrected claim**: `_lym/landing/summary.md` covers all four edits.
- **`Added after Discussion` entries**: the record has none.

**Findings**

1. **MEDIUM, scope, `docs/overview.md:323`**: the sweep missed a stale claim about code changed in the range.
   - **Defect:** the `internal/dobbyengine/` row still says a dobby sends its triage lines to its orch, "or at full hands each line, and its intake and tidy lines, to the autonomy module". Commit cbcec9270 renamed the level `full` to `on`, so `full` is no longer a current level name.
   - **Evidence:**
     - `docs/overview.md:2934` says a stored `halts` or `full` only "still reads as" `off` or `on`.
     - `internal/reedengine/bar.go` now has the levels `off` and `on`.
     - At `c2fcc0054`, `internal/stopclass/stopclass.go:62` still had `LevelFull Level = "full"`.
     - My search of the in-scope markdown for the old names found no other stale use. The mentions at `docs/overview.md:2933-2934` describe the old names on purpose.
   - **Fix:** write "or with auto on hands each line, …", and list the correction in the change description.

**Checked, not a finding**

`docs/quarry-holistic-fix-log.md:5` names `docs/research/quarry-port-log.md`, which does not exist. The file was already absent at `c2fcc0054`, and the text itself calls that log closed. It is outside the range the goal sets.

**Tool calls (4)**

1. Searched the in-scope docs for old autonomy level names, and read the level constants at `c2fcc0054`. My context held only a narrower search.
2. Searched the in-scope docs for the other changed subjects, and the board specs for profiles. My context lacked those passages.
3. Read the board's `docs`-labelled entries and searched the log for earlier rounds of this job. My context had neither.
4. Checked doc pointers into the research data deleted in the range, and the retro and profile passages of the overview. My context showed the missing path but not when it went missing.

I created no throwaway repository.
