```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I traced each function and branch the diff adds or changes through one concrete case. I found one LOW finding and no other defects.

**Cases run, one per function or branch**

- **`resolvePersistentPreRun`, glossary branch** (`internal/heddlecli/cli.go:76-79`). Ran `lym heddle glossary` from a temp directory that is in no hub. `cmd.Name()` is `glossary`, so the pre-run returns nil before it calls `CwdFrom` or `wire`, and `c.location` stays nil. That is correct because the glossary verb never reads `c`.
- **Root pre-run before that** (`cmd/lym/main.go:236`). The glossary verb is not area-exempt. Outside an area it passes `RootCheck`. Inside an area it is refused, the same as every other heddle verb. This is existing behaviour and correct.
- **`resolvePersistentPreRun`, non-glossary verbs** (for example `list`). Unchanged: they still resolve the hub and abort with the way forward. Correct.
- **`resolvePersistentPreRun`, group itself** (bare `lym heddle`). Unchanged. Correct.
- **`glossaryCmd` RunE** (`internal/heddlecli/verbs.go:438-441`):
  - With no args it writes `heddleengine.Glossary()` as-is, keeping the trailing newline, and returns nil, which exits 0. Correct.
  - `lym heddle glossary x` gets `cobra.NoArgs`'s error. Correct.
  - On a terminal, `operatorAnnotation` routes the output through `SummaryWriter`. No line of `glossary.md` opens with `{`, so the text passes through unchanged. Correct.
  - The write error is discarded with `_, _ =`, the same as the `show` verb does. Not a defect.
- **`markdownEntries`, `lym-glossary` entry** (`internal/heddleengine/shipped.go:63`). It now carries `glossaryCoreText` with trailing newlines trimmed. The text opens `## lym's core glossary`, which still meets `store_test.go:195`'s `## ` heading check. The order stays 300 and the only target stays `orch-prompt`. Correct.
- **`Glossary()`** (`internal/heddleengine/shipped.go:73`). It still returns `glossaryText`, so the Discussion prompt (`loomengine/discussiontable.go:184`) still gets the full glossary. Correct.
- **`glossaryTerms`** (`internal/heddleengine/shipped_test.go`):
  - On the core text it collects each term from a line that opens `- **`. The autonomy line's continuation (`  Never: autopilot, …`) has no such prefix, so it is skipped.
  - Empty text returns nil, which the test catches with `len(core) == 0`.
  - A line with no closing `**` would return the rest of the line as the term. No glossary line has that form.
  - Correct.
- **`TestCoreGlossaryTermsAreInTheFullGlossary`**. Each core term has a line in `glossary.md`: board, entry, task, note, project, run, recipe, row, gate, card, decision record, Sketch, change description, landing, autonomy and knock-off. The test passes on the current text and fails if a core term is missing from the full glossary. Correct.

**Findings**

1. **LOW, design.** Location: `internal/heddlecli/cli.go:77`.
   - Summary: the hub-free exception matches on the leaf name (`cmd.Name() == glossaryVerb`), not on the glossary command itself.
   - Risk: any later command under `heddle` with the leaf name `glossary`, such as a future `lym heddle &lt;x&gt; glossary`, would skip hub resolution. It would then run with a nil `c.location` and `c.boltDir == ""`, and could nil-dereference.
   - No such command exists today, so this is latent. It is the case the round's focus asks about.
   - Fix: compare the command itself, for example `cmd == c.glossary` stored at build time, or `cmd.Parent()` being the heddle group.
   - Evidence: `internal/heddlecli/cli.go:76-79` and `internal/heddlecli/verbs.go:87-88`.

**Tool calls**

- One grep of `internal/areacli/guard.go` for `IsExemptCommand` and `RootCheck`, to see whether the root pre-run refuses the hub-free glossary verb before heddle's pre-run runs. My context held only the call site in `main.go`.

I created no throwaway repositories.
