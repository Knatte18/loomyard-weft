```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the F1/F2 fix. The change is docs-only, so there are no branches, callers or tests to run; I stepped through the new claims against the measurements already in context.

1. **MEDIUM**: `docs/tenter-network.md`, last new bullet: "The same log shows a tented Claude Code session sending about 2 KB to untrusted hosts, and at most about 4.2 KB."
   The 4.2 KB maximum is outside the dates the section gives. The bullet above scopes the source to the events "on 2026-12-18 and 2026-12-19", so "the same log" reads as those two days. The fixer's own jq over those days gave 32 Claude sessions with max 2004 bytes. The 4178 maximum appears only over the whole log, which starts 2026-12-13 (96 sessions, median 1984). A reader tracing 4.2 KB to the stated dates will not find it. Either give the whole log's date range for this figure, or say at most about 2 KB for the two days.

2. **LOW**: `docs/tenter-network.md`: "No start in that log sent that much, because the `session_bytes` budget of 16384 then in force cut it first."
   The stated cause does not hold for every start the sentence covers. The log's one-tunnel restore on 2026-12-18 (start `NQP3…`, 2,566 bytes, no budget event) sent far less than 31 KB and was never cut. The claim holds only for the starts that opened many tunnels.

The other figures agree with the parent's measurements: up to 16 tunnels, about 1.9 KB per open tunnel (range 1632–2350), and 21 of 27 cut starts ending with status 0. The outcome clauses in the trial report and `docs/research/README.md` match each other and parse as folded YAML.

Tool calls: none.
