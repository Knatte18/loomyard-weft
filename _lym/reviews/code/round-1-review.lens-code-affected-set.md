```yaml
lens: code-affected-set
outcome: reported
```

I checked what the diff's changes force outside the lines it touches (the code-affected-set lens). Only one LOW gap turned up.

**Change → affected set (covered or not)**

- **`lym-glossary` shipped entry now embeds the core** (shipped.go:63).
  - Readers and assertions:
    - render_test.go:785 and :806 now expect the core text: covered.
    - store_test.go:195 checks only that the entry opens with `## `; the core opens with `## lym's core glossary`: covered.
    - PATTERN-heddle-instructions.md:13–14 and heddleengine/doc.go:5–7 are updated: covered.
    - The `GlossarySlug` doc comment is updated: covered.
  - The orch-role stencil does not quote the glossary: covered.
  - Codex and other engines get the orch-prompt passages through the same unchanged channel: covered.
- **`Glossary()` / `glossaryText` stays the full glossary.**
  - discussiontable.go:184 and discussiontable_test.go:213 still read the full glossary: covered.
  - The Discussion stencil's marker comment (loom-template-discussion.md:20) is updated: covered.
  - docs/reference/weaving-glossary.md:5 still points at glossary.md for lym's own terms, which is still right: covered.
  - docs/research/orch-unattended-rules.md:23 is a dated research report, not a live description: no change needed.
- **glossary.md header gains a pointer to the core** (glossary.md:4–5). Its reader is the Discussion prompt, through `{{.glossary}}`.
  - The stencil's term-settling rule (loom-template-discussion.md:141–142) tells Discussion to add a settled term's line "to the glossary". Discussion therefore adds only to glossary.md.
  - The core's own rule (glossary-core.md:8) also sends every settled term only to glossary.md.
  - Nothing tells a writer to add or update a core line when the term is in everyday use. The test only checks that every core term is also in the full glossary, not the other way round, so the core and full glossary can drift apart unnoticed. This is the finding below.
- **New verb `lym heddle glossary`, exempted from hub resolution by name** (cli.go:77, verbs.go:421–443).
  - The heddlecli doc.go verb list, the hub sentence and the group's Short and Long text are updated: covered.
  - verbs.go file header updated: covered.
  - It is an operator-audience verb, so on a terminal its output goes through `SummaryWriter`. Raw text that does not start with `{` passes through unchanged (summarywriter.go:28–55), the same way `show` already prints raw text: covered.
  - Root pre-run: the area `RootCheck` refuses a cwd under an area hub only for a process outside that area (guard.go:55–63). An orch inside its area is unaffected, and no other root step needs a hub: covered.
  - Agent deny lists: no shell-guard row or settings deny names `lym heddle`, so the core can name the verb without breaking PATTERN-refusal-way-forward: covered.
  - docs/overview.md has no list of heddle verbs; it names only `lym heddle set`: no change needed.
  - The orch role file names only `lym heddle get`: no change needed.
- **Commit messages and departures.** The one commit has no `Pattern-Departure`, `Loosened-Check` or `Root-Cause` trailer, and none is needed: covered.
- **Declared PATTERN changes.** The directive declares none, and the PATTERN.md entry text is unchanged: nothing to land.

**Findings**

1. **LOW · consistency.**
   - Location: internal/heddleengine/glossary-core.md:8, with contracts/stencils/loom/loom-template-discussion.md:141–142.
   - Summary: the rule for adding a settled term sends it only to glossary.md. Neither the core nor the Discussion stencil says to add or update the core line when the term is in everyday use, or when an existing core term's meaning or banned words change. The core can silently disagree with the full glossary. `TestCoreGlossaryTermsAreInTheFullGlossary` checks only that the core's terms appear in the full glossary, not that their meanings or banned words agree.
   - Evidence: glossary-core.md:8; loom-template-discussion.md:141–142; glossary.md:4–5 (which says only that a core exists); shipped_test.go:163–178.

**Tool calls**

1. Grepped contracts and internal for other glossary readers and heddle verb lists: the manifest lacked any search outside the heddle packages.
2. Grepped the Discussion stencil's glossary lines and the area exempt-command list: the manifest lacked the stencil body and `IsExemptCommand`.
3. Read `RootCheck` and `IsExemptCommand` in internal/areacli/guard.go: needed to know whether an area hub refuses the hubless verb.
4. Grepped the orch role file and the deny and settings files for `heddle`: needed to know whether an agent deny or role text covers `lym heddle`.
5. Read the heddle line in internal/heddleengine/template.yaml: the previous grep named the file, so I checked whether it lists verbs.

I created no throwaway repositories.
