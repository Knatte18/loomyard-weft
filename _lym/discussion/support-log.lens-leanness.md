```yaml
lens: leanness
outcome: reported
```

Task: a leanness review of the decision record and support log, looking for content that should move or be cut.

**MEDIUM — `## Auto-mode assumptions` repeats D1, D2, D3, D5 and D6.**
Every bullet restates a decision word for word in substance:
- the verb name repeats D1;
- apt only repeats D3;
- the vendor installers confirmed at a terminal repeat D2 and D3;
- no logins or kernel changes repeats D6;
- the `gate.farm.toolchains` rows repeat D5.

The plan writer gains nothing from the second copy, and "say it once" applies.
Keep only what the decisions do not already state, or reference them, for example "D1 to D7 are auto-picks; see the support log's ledger".
The support log's question ledger already records the self-picks.

**LOW — the `## Constraints` PATTERN bullets repeat the decisions' rationales.**
- `PATTERN-child-processes: D7` is a pure pointer back to D7.
- The `PATTERN-github-auth` bullet restates D6's rationale.
- The `PATTERN-language-table` bullet restates D4's rationale.
- The `PATTERN-cli-cobra` bullet restates D1.

Keep each PATTERN fact in one place, either the decision's rationale or Constraints, and drop the pointer-only bullet.

**LOW — Scope's Out list repeats D6.**
"Running a login" and "Changing the kernel or a sysctl" say again what D6's last sentence says ("reported only and never installed").
One place is enough. The Out list could name them in a word each, without the way-forward detail.

**LOW — Goal's second sentence is support-log material.**
"A check alone is not the aim (operator, 2026-12-14)…" justifies the design rather than stating the goal.
The installs-on-yes requirement is already in D1 and D2.
Moving the provenance to the support log's interview loses nothing the plan writer needs.

**LOW — the support log's Turn 2 restates the decisions.**
It lists D1 to D7 again in summary. The decision record holds them.
A one-line "picks recorded as D1 to D7; see the ledger" is enough.

**MEDIUM, outside the leanness lens — `## Acceptance criteria` asks for narrow tests per case.**
- The D4 bullet asks for four separate parser refusals.
- The D6 bullet strings four separate cases together.

The rubric's "A test asked per case" bullet prefers one broad table test per package.
Phrase each as one broad test covering the cases.

**LOW, outside the lens — the Ubuntu package versions in Constraints lack a pin.**
They are cited as "from that release's package lists", with no URL or recorded command output.
That falls under the rubric's "unpinned tool fact". Name the source, such as packages.ubuntu.com for noble.

Tool calls made: none.
