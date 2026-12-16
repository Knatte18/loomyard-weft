```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes with concrete inputs.

**Cases run**
- `ParseLocalEntry`:
  - topic, entry line, then background: correct.
  - entry line followed directly by text with no blank line: refused as "continues", which is intended.
  - empty rule (`- \`PATTERN-a\` — `): refused, since the regex needs `.+`. The parser never declares an empty rule, so this is correct.
  - rule over 280 characters: refused. Correct.
- `LocalEntry.Text` / `WithRule`: round trip holds, and a link tail is dropped. Correct.
- `LocalOverview` / `RenderLocal`:
  - entries without a topic come first. Correct.
  - a background that already opens with `# &lt;ID&gt;` is not given a second heading. Correct.
- `ReadLocalOverview`: Marker + `\n\n` + body gives the body. `stripLeadingComment` trims the leading newlines (stencil.go:213-224), and the cut at the first `\n# PATTERN-` gives the overview with one trailing newline. Correct.
- `ReadRules`:
  - neither form: nil.
  - local only: the local overview.
  - both, with one ID shadowed: committed text, then local with that bullet dropped. An empty topic heading can be left behind, which is cosmetic.
  - local holding only shadowed entries: the committed text unchanged.
  - All correct.
- `CommittedEntries`: correct on loomyard's `PATTERN.md`, where every line opens with `-` or `#`. A wrapped entry (a continuation line) is refused; see F3.
- `Store.Set` with the size check: an import over the cap fails part-way in memory. `applyChange` then saves nothing (verbs.go:641-645). Correct.
- `ApplyPatternChanges`:
  - remove held / not held, change held, add with and without a committed form, an identical repeat: all correct and idempotent.
  - a slug held by an entry that is not a PATTERN entry: wrong; see F1.
- `applyLocalPattern` (loomcli):
  - no record, a record with no section, a malformed section: correct.
  - nothing changed: `errLocalPatternUnchanged` comes back unwrapped through `applyChange`, so `errors.Is` matches and nothing is saved or rendered. Correct.
  - a repository with only the committed form whose record declares changes: it still wires heddle and takes the Bolt lock; see F2.
- `ChangeStoreAndRender`:
  - a save error returns the error. Correct.
  - render: `renderInto` seeds the exclude lines through `EventFor` before it renders (verbs.go:596-607), so existing worktrees get `PATTERN.local.md` excluded. Correct.
  - render failures and the sync warning become warnings. Correct.
- `Finalize.applyLocalPattern` / `joinNotices` / `pushParent`:
  - nil dep gives no notice. A multi-line error collapses to one line. Correct.
  - the fresh merge, `landHeld` (batch members and already-landed runs) and `landPrefix` all reach `pushParent`.
  - a re-step after a `pushRecords` or `LandLocally` failure repeats the write, which is idempotent. Correct.
- `patternPlanFindings` exemption:
  - in local only: exempt.
  - in local and committed: flagged.
  - an add held by neither form beside a committed one: flagged.
  - This matches the landing's routing. Correct.
- `entrySummary`: a PATTERN entry is summed up by its rule; an unparsable one falls back to the heading and is logged. Correct.
- `finishWrite` fields refactor: correct.
- Reinterpretation ID change: a hub that ran the old ID runs the new one once and gains `PATTERN.local.md`. Correct.

**Findings**

- **F1 — MEDIUM, design.** `internal/heddleengine/patterntarget.go`, `ApplyPatternChanges` (diff 009, lines ~168-198); also `ImportPatternEntries` (~149-157).
  - `ApplyPatternChanges` looks up `s.Get(patternSlug(id))` and never checks that the held entry is aimed at `pattern-file`.
  - A hub entry for another target whose slug happens to be `pattern-&lt;id&gt;` gets deleted when the task declares `removes` for a committed entry of that ID.
  - For a `changes` or `adds` of that ID, `ParseLocalEntry` fails and the whole landing write becomes a failure notice.
  - `ImportPatternEntries` → `Store.Set` (store.go:266-285) likewise turns such an entry into a PATTERN entry by replacing its targets and text.
  - Fix: treat a held entry not aimed at `pattern-file` as not held in `ApplyPatternChanges`, and refuse that slug on import.

- **F2 — LOW, design.** `internal/loomcli/localpattern.go`, `applyLocalPattern` (diff 011, ~249-268).
  - Every landing that declares any PATTERN change opens the heddle store. This includes a repository with only the committed form, where nothing can be local.
  - It runs `wire` → `RequireDrivableWorktree`, then the Bolt write lock with a bounded wait (verbs.go:611-622).
  - A busy lock or a wiring failure therefore sends the orchestrator a false notice. The notice says the changes of local PATTERN entries were not written, with a way forward to write them by hand, though no local entry exists.
  - Fix: skip the store when the anchor holds no `PATTERN.local.md` and no declared change could add one. Or move the decision into the store callback and send the notice only when a local entry was affected.

- **F3 — LOW, design.** `internal/pattern/local.go`, `committedEntriesIn` (diff 013, ~251-257).
  - A committed entry wrapped onto a continuation line is valid committed format: `findBullet`/`EntryBullet` read continuation lines as part of the bullet (projection.go:86).
  - The import joins only one continuation line, and then `ParseLocalEntry` refuses it with "continues onto the next line".
  - So `import-pattern` fails on a valid committed `PATTERN.md` instead of joining the bullet into one line.
  - The background path is also always `pattern/&lt;ID&gt;.md`, whatever the line's link target names, so a link to another file reads the wrong file or fails.

Tool calls:
1. `stencil.stripLeadingComment`, `heddleengine.Marker`, `heddlecli` `saveLocked` and `renderEveryWorktree`: to check that the local overview read strips the marker, and how a change error and render failures propagate. Not in the manifest.
2. `stripLeadingComment` body, the tail of `applyChange`, `renderInto`, `Store.Set`: to check the unwrapped error return, exclude seeding before render, and how `Set` treats an existing slug. Not in the manifest.
3. Grep for `continues(` in `internal/pattern` and `patternlint`: to check whether the committed format allows wrapped entries. Not in the manifest.

No throwaway repository was created.
