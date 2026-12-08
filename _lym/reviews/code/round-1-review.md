---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/discussionparser/append.go:138
    summary: A multi-line decision or rationale whose first line is an ATX heading is now written as a real heading below its label, which splits the Decisions section and truncates the entry for every span reader; the diff refuses the analogous open fence but not this.
    fix: "In insertDecision, extend the per-field loop at append.go:138 so that, besides fenceLeftOpen, it splits field.text on \"\\n\", computes fencedLines over those lines, and returns an error when any line i has !fenced[i] && isHeadingLine(lines[i]) (both are unexported helpers of package discussionparser, in append.go and identity.go). The error names the field and quotes the heading line, e.g. \"decision decision holds the heading line %q, which would split the record's sections; indent it, fence it or drop its leading #\". Add one row to TestAppendDecision_RefusedFieldWritesNothing with Decision \"## Foo\\nmore\" asserting that error prefix and an unchanged record, and mention the refusal in the AppendDecisions doc comment and doc.go beside the open-fence sentence."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/decision.go:1214
    summary: "The open-fence refusal reaches `lym loom decision add` through the generic err branch, so its trailing `way forward:` clause says only to re-run the verb, which refuses the same text again; the real step, closing the fence, sits outside the clause PATTERN-refusal-way-forward requires."
    fix: "Export a sentinel from internal/discussionparser/append.go, e.g. `var ErrDecisionTextUnbalanced = errors.New(...)`, wrap it with %w in the fence error (and in F1's heading error), and add a case `errors.Is(err, discussionparser.ErrDecisionTextUnbalanced)` to the switch at internal/loomcli/decision.go:1208 before `case err != nil`, refusing with a new constant beside decisionWayRetry at decision.go:85 such as `way forward: close the fence or remove the heading the error names in --decision or --rationale, then re-run \"lym loom decision add\"; nothing is appended`. Drop the trailing \"; close the fence\" from the discussionparser error text once the clause carries it."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/discussionparser/append.go:114
    summary: strings.TrimSpace strips the leading indent of a multi-line text's first line, so a text opening with an indented code block loses that block, contrary to the new doc claim that a block on the first line stays a block.
    fix: "At append.go:114 keep strings.TrimSpace for the empty checks, but write a multi-line text with only its leading blank lines and trailing whitespace removed: for example compute `written := strings.TrimRight(strings.TrimLeft(d.Decision, \"\\r\\n\"), \" \\t\\r\\n\")` (dropping whole leading blank lines only) when the trimmed text holds a newline, and pass that to fenceLeftOpen and labeledParagraph. Alternatively narrow the claim at append.go:63, append.go:186 and doc.go:10 to name fences, lists and quotes rather than every block. Unverified: whether fenceLeftOpen then still sees an indented first-line fence the same way the record does; it does, since both read the same written text."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/discussionparser/append.go:139
    summary: "A one-line decision or rationale that starts with a fence run, such as ```text or ~~~, is refused as opening a fence, though it is written after `Decision: ` on the label's line, where it opens none."
    fix: "At append.go:139 run fenceLeftOpen only when field.text holds a newline, since labeledParagraph writes a one-line text on its label's line; update the insertDecision and AppendDecisions doc comments to say a multi-line Decision or Rationale that leaves a fence open is refused."
---

The diff does what the board entry asks: a multi-line decision or rationale starts on the line after its label, so a fence or list on its first line stays a block, and a text that leaves a fence open is refused with an error naming the fence.
`lym gate test ./internal/discussionparser` passed (tier0, 324 passed, 0 failed).
No Go reader parses the `Decision: ` or `Rationale: ` label: every reader of added entries works by heading and fence, so the new layout changes nothing for them.

### [MEDIUM] A first-line heading in a multi-line text breaks the record's structure

**Location:** `internal/discussionparser/append.go:138`

**Issue:** `labeledParagraph` now writes a multi-line text whose first line is `## Foo` as a real H2.
`decisionsInsertOffset` ends `## Decisions` there, so the next `decision add` lands between this entry's `Decision:` line and `## Foo`.
`addedDecisionSpans` (`identity.go:101`) ends an entry at any heading, so `IdentityText`, `AddedDecisionTexts`, `DroppedCreates`, `withdrawnPatternIDs` and `CheckAddedEntriesSubset` see a truncated entry, and its `Drops Create:` or `Withdraws:` lines are lost.
A first line of `### Added after Discussion (x, 2026-01-01): t` makes a phantom entry.
`Validate` reports none of it.
A heading on a later line was already reachable; the diff extends it to the first line while it guards the analogous fence case.

### [LOW] The open-fence refusal's way forward only says re-run

**Location:** `internal/loomcli/decision.go:1214`

**Issue:** The error falls to the `case err != nil` branch and gets `decisionWayRetry`, so the `way forward:` clause tells the caller to re-run a verb that refuses the same text again.

### [LOW] Trimming drops a first-line indented code block

**Location:** `internal/discussionparser/append.go:114`

**Issue:** A text opening `    code\n    more` is written as `code` followed by an indented line, a paragraph, not a code block, against the doc claim at `append.go:63` and `doc.go:10`.

### [LOW] A one-line text starting with a fence run is refused

**Location:** `internal/discussionparser/append.go:139`

**Issue:** `fenceLeftOpen("```text")` is true, so the text is refused with "would fence off every later section of the record", though written as `Decision: ```text` it fences nothing.

## Rejected

- Merge danger door and blast radius (focus entry 2): no Go reader, spec or stencil parses the label layout, and an older binary reads a new-layout entry by heading and fence alone, so `two-way` and `discussionparser` hold.
- Test economy (focus entry 5): the new row and the two fence rows extend existing broad tests, the map-to-table change keeps every earlier case, and the error-prefix assertions tighten rather than loosen.
- fenceLeftOpen on CRLF text, a longer closer, a closer of the other character, an inline triple-backtick span and a 1–3 space indent (focus entry 3): each gives the CommonMark answer, and a text balanced on its own stays balanced below its label, since the insertion point lies outside any fence.
