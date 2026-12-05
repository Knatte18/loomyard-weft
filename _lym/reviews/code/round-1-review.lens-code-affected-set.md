```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each thing the diff changes, I looked for every caller, test, doc, stencil and rule that reads it, and checked whether the diff leaves any of them wrong.

**Per change, the set found:**

1. **`buildSettings` signature gains `contextCap int`.**
   - The one production caller, `claudeengine.go:315`, passes `spec.ContextCap`. Covered.
   - All 12 test call sites pass `0`, so the settings golden stays the same. Covered.
2. **New settings key `autoCompactWindow`, left out at zero.**
   - The Claude manifest records the settings document as one item, sized in bytes and never compared (`claudeengine/manifest.go:94-100`). Nothing to update.
   - Claude Code 2.1.337 accepts the key and enforces a minimum value: its binary holds "Must be an integer of at least" next to `autoCompactWindow`. Covered.
3. **New Codex launch-line setting `-c model_auto_compact_token_limit=&lt;n&gt;`.**
   - `TestBuildLaunchCmd` asserts it in the "EveryInput" row. Covered.
   - The Codex manifest's settings items list only the sandbox mode and the instructions size; `project_doc_max_bytes` isn't listed there either (`codexengine/manifest.go:77-84`). Consistent with the existing items.
   - `docs/overview.md:800-810` lists the Codex launch-line settings (`developer_instructions`, the `agents.*` settings, `project_doc_max_bytes`) and does not name the new one. Gap, finding F1.
4. **New field `Spec.ContextCap` and its rejection of a negative value in `validate`.**
   - `TestSpec_Validate` has the new row. Covered.
   - Only `PiecerSpec` sets the field. No other `shuttleengine.Spec` literal sets it.
   - The `shuttlefake` engine and the `loomcli` smoke engines record the spec and need no change.
   - The shuttle section of `docs/overview.md` documents per-run launch options such as `--advisor` and `Spec.Version` (around lines 729 and 812), but not the cap. Gap, folded into F1.
5. **The Claude engine refuses a cap below 100k.**
   - The `Prepare` doc comment and the new test cover it.
   - The message names its way forward, as `PATTERN-refusal-way-forward` asks. Covered.
6. **`PiecerSpec` sets `ContextCap` to 100k.**
   - The one caller is `piecer.go:343`.
   - The `RunNotice` test asserts 100000.
   - The dobby `doc.go` and the piecer section of `docs/overview.md` were updated.
   - The stencil `beam-template-piecer.md:19` says "your context is small: read only what this stop needs". It is still true and claims no bound. Covered.
   - The `contracts/orchrole` files hold no prose about the piecer's context bound. Nothing to update.
7. **PATTERN entries, commit trailers and stencil wording.**
   - The directive declares no PATTERN changes, so nothing is owed there.
   - Neither commit in the range carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is owed.
   - The diff changes no stencil.

**Findings:**

- **F1**
  - Severity: LOW
  - Class: consistency
  - Location: `docs/overview.md`, the shuttle engine section (lines 729 and 800-810)
  - Summary: the shuttle section lists each engine's launch settings and per-run options (`--advisor` and the Codex refusal of it, `project_doc_max_bytes`, `Spec.Version`) but never mentions the new `Spec.ContextCap`. It doesn't say Claude realizes the cap as `autoCompactWindow` and refuses one below 100k, or that Codex realizes it as `model_auto_compact_token_limit`. The cap appears only in the piecer paragraph (`docs/overview.md:2192-2193`).
  - Evidence: `docs/overview.md:729-730` and `docs/overview.md:800-810`, as read.

Tool calls:
1. Grepped the engine manifests and docs for `advisorModel` and `project_doc_max_bytes`, to find where the overview documents engine launch settings, which the manifest didn't cover.
2. Listed the markdown files that mention the piecer and read overview lines 800-820, to find prose about the piecer's bound and the Codex launch-line paragraph.
3. Grepped the piecer stencil and orch rule files for context-bound prose and read overview lines 715-735, to check the stencil and the shuttle options paragraph.
4. Grepped for `ChannelSettings`, to find how each engine's manifest lists its settings.
5. Read the settings-item builders in both engines' `manifest.go`, to check whether the new key or launch setting needed a manifest entry.

I created no throwaway repository.
