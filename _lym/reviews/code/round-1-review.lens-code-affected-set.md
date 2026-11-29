```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: I traced what the progress-format change, the summary-contract change and the Master stencil edits force outside the changed lines.

**Per change, the set found:**

1. **`RenderProgress` output now has indented digest lines and no inline `(pattern departures: …)` suffix** (`internal/websterengine/render.go:558`). Covered.
   - Its only production consumer is the `progress` marker in `RenderMasterPrompt` (`render.go:484`), filled into `webster-template-master.md:63`. The stencil describes the new lines at `:70-71`.
   - Its tests are the `TestRenderBatchLists` rows (`template_test.go:1178-1214`), and the changed row was updated. The other rows pin batches with no digest, which keep the bare status line. The `progress: none` fixture at `template_test.go:238` is unaffected.
   - A search for the old inline `(pattern departures:` text found no other reader. `beginbatch.go:175` and `webster-body-implementer.md:24` concern the separate `prev_digest` line from `digestSummaryLine`, which is unchanged.
   - Docs: the `doc.go` "Digest persistence" section says "a crash-resumed Master read[s] it". That still holds, and more strongly now. The `doc.go` Crash/resume section names no progress format. `loom-plan-spec.md:308` and `runplan/state.go:170` use "resume trail" for the commit-subject trail, not this section. Unaffected.
   - The `has_digest` field in `lym webster status` (`internal/webstercli/status.go:79`) is unchanged. It is not forced, because the issue offered either route.
2. **Master stencil, Progress section (`webster-template-master.md:69-71`).** Mostly covered.
   - `:69` still says the trail "lists one `NN-slug: <status>` line per already-reported batch", and `:70` adds the indented lines underneath. These are consistent.
   - The section "Read ONLY the digest fields" (`:112-131`) is not updated. It says the record-batch envelope "is the only implementer output you ever see, by design" (`:131`). The indented progress lines now give the Master batch output too: renames from fork reports, plus deviations and departures. See finding F1.
3. **Master stencil, summary contract (`webster-template-master.md:352-355`).** Covered.
   - `:352` still says "built strictly from the minimal reports and digests you actually read". `:355` adds the progress-lines source for batches already `done`. Read together they agree.
   - The renames added to the summary match the `renames` field already listed at `:122` and `:130`.
   - No Go code parses `summary.md` for these lists. Go only appends the verify-fix commits section, so there is no Go reader to update.
4. **New helpers `progressDigestLines` and `joinedOrNone`** are unexported, and `RenderProgress` is their only caller. Nothing else is affected.
5. **Repository rules, PATTERN and commit messages:**
   - No PATTERN entry describes the progress format. The rule that stencils are read via `stencilstore` is unchanged, and no new name or path constant is involved. The directive declares no PATTERN changes.
   - The commit `e0a103010` carries a `Root-Cause:` trailer that names the renderer defect the diff removes. Neither commit carries a `Pattern-Departure:` trailer. No issue.

**Findings:**

- **F1. LOW, consistency.** `contracts/stencils/webster/webster-template-master.md:131` says the record-batch digest "is the only implementer output you ever see, by design". The diff now also hands the Master implementer-derived lists (renames, deviations, departures) through the Progress section (`:70-71`), and the summary is told to use them (`:355`). The diff leaves this "only" sentence contradicting the new source.
  - Fix: qualify `:131` so it also names the Progress section's indented lines, which are read from the run state.
  - Evidence: `webster-template-master.md:70-71`, `:131`, `:355`.

Tool calls:
1. grep for `RenderProgress`, `.progress` and the Progress section wording across `.go`, `.md` and `.yaml`. The manifest did not list the consumers of the progress marker or the other tests.
2. grep for "deviations, departures", "resume trail" and "progress section" in docs and specs, plus `render.go:476-490`. This checked rule documents and specs beyond `doc.go`, and confirmed the marker's call site.
3. grep of the matched spec and state lines, plus `webstercli/status.go`'s digest field. This confirmed those docs do not describe the progress format, and checked the status verb the issue names.
