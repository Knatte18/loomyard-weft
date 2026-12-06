```yaml
lens: code-correctness
outcome: reported
```

I reviewed the diff's added stencil and board-policy branches for correctness.

The diff changes no Go code: it adds one paragraph to each darn fragment and one bullet to the board policy. I treated each new rule as a branch the writer follows and walked a concrete case through each.

| Branch | Case run | Result |
|---|---|---|
| Fragment rule (both fragments), parent answers | The change alters `lym gate test` and the parent replies allowing calls. The writer plans before figures only, says so in the post, files a note with `depends_on` this task, and names the note in the design decisions. | Correct. A run agent may file notes (`darn-template-write.md:99`), and `lym board set-deps` takes a note (`internal/boardcli/cli.go:1283`). |
| Fragment rule, parent's answer allows an after-figure call anyway | The parent's answer lists an after call. "Plan no after figures" (gated `:55`) sits beside "Run only the calls your parent's answer allows" (gated `:63`). | Partly correct. The parent's allow list is the narrower rule and wins, so the result is not wrong. The text does not say whether a parent can override the new rule. Not a finding. |
| Fragment rule, no parent or post refused, with no `Added after Discussion` entry or note | The writer takes the stop branch (gated `:77`, ungated `:50`). The new text still tells it to file the note and name it in the design decisions. Under the stop branch the change description is a stop report. | Ambiguous, not wrong. Filing the note before stopping is harmless, and naming it in the stop report fits the spec. Not a finding. |
| Antecedent of "Before any of them" | The old text read: "The measurement calls … fall outside these rules. Before any of them, ask your parent…". The inserted lines now sit between them, so "them" follows "name that note in the change description's design decisions". | Wrong reading possible. "Any of them" may now point at the inserted steps rather than the measurement calls. This could make a writer file the note before posting to its parent, or read the ask-first rule as covering only the note steps. |
| Board-policy bullet | A board session writes an entry that measures `lym gate test` cost after changing the gate. It plans before figures only and files the after measurement as a dependent note. | Correct. It is consistent with the note-dependency rule at `board-policy.md:13`. |

Findings:

1. LOW, class `consistency`, locations `contracts/stencils/darn/darn-fragment-make-change-gated.md:60` and `contracts/stencils/darn/darn-fragment-make-change.md:33`. The inserted paragraph separates "Before any of them, ask your parent…" from "The measurement calls…", so "them" now follows the note-filing steps. The writer may misread which actions need the parent's prior approval, including whether to file the note before the post. Evidence: gated fragment lines 52–61, ungated fragment lines 25–34.

Tool calls (none of this was in the manifest):
- A grep of the darn template, the heddle policies and `boardcli`/`boardengine` for `set-deps`, `depends_on` and run-agent refusals, to check that a run agent may set a note's dependency.
- A grep of `internal/boardcli` and `internal/boardengine` for the `set-deps` verb and run-agent refusal sites, to confirm the verb exists and that only task creation or promotion is refused.

I created no throwaway repositories.
