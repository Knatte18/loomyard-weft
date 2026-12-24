```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the goal points of the decision record (lens `code-scope`).

**Decisions** (the record holds only a `## Goal`, with no `Added after Discussion` entries and no rulings)
- G1: the `rust` preset sets `language.skills` to `scribe:rust-code` and `scribe:rust-testing`, as the Python and TypeScript presets do.
- G2: `docs/rust-hub.md` says which skills the preset sets.
- G3: tests that pin the presets' skill lists cover the Rust row.

**Changes to decisions**

| Change | Traces to |
|---|---|
| `internal/langtable/languages.yaml:414-415`, new `language.skills` entry | G1 |
| `internal/langtable/languages.yaml:393`, preset comment gains "and the Rust skills" | Forced by the G1 change; the TypeScript row's comment names its skills the same way (line 306) |
| `docs/rust-hub.md:15`, preset key list gains `language.skills` | G2 |
| `docs/rust-hub.md:163-170`, the "ships no Rust skills" sentence replaced by the skills, their yaml and what they cover | G2, and the record's "What was seen", which names that sentence as no longer true |
| `docs/rust-hub.md:6`, hub-side file list gains `language.yaml` | Forced by the G1 change, since the preset now writes that module |
| `internal/configcli/preset_test.go:73`, `wantSkills` for the Rust row | G3 |
| `internal/configcli/preset_test.go:67,69-70`, case name, commit count and written list | Forced by the G1 change, since the preset now writes three modules |

**Decisions to changes**
- G1: built by the `languages.yaml` entry, with both skill names and their order as asked.
- G2: built by the `docs/rust-hub.md` hunks at lines 15 and 163-170.
- G3: built by the Rust row of `TestApplyPreset`, which compares the list loaded from the hub config with `wantSkills` (`preset_test.go:172`).

No change is untraced, and no decision is unbuilt.

**Findings:** none.

**Tool calls:** none. No throwaway repository was created.
