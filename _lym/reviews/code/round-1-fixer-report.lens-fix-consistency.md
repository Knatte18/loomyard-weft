```yaml
lens: fix-consistency
outcome: reported
```

Task: the fix-consistency check of the fixer's change set, covering twins and cross-references of the changed text.

**1. MEDIUM: `.claude/skills/board-policy/SKILL.md:64` (unchanged twin of the F5 docs-to-research change and of the shipped board policy)**
The repository's own board-policy skill still reads "A bench, spike or other exploration the operator approves runs as a task with profile `docs`. It runs in its own worktree, so its report lands as a commit."
- `internal/heddleengine/board-policy.md:56` has the same bullet with profile `research`.
- Under this change, `docs` has no `report_dir`.
- `benchPairAdmitted` (`internal/fabriccli/roleguard.go:173`) admits only `research`, and the comments F5 just rewrote say so.
- A bench filed by following the skill therefore gets no report passage and is refused its bench pairs.
- `_lym/landing/summary.md:57-58` says the remaining `docs` rules are outside this repository, but this one is inside it.

**2. MEDIUM: the F9 shape rule claims more than the code holds**
- `pattern/PATTERN-research-preamble.md`, Enforcement: "for a list item that opens with a link but is not in the `- [name](path)` shape".
- `cmd/lym/researchpreamble_test.go`, comment on `researchListLinkPattern`: "whatever its indent, bullet or link target".
- The pattern is `^\s*[-*] \[[^\]]*\]\(`. A `+ [x](y.md)` bullet, a `1. [x](y.md)` item, a `-  [x](y.md)` item with two spaces and a link name holding `]` match neither pattern. Each still passes silently and its report goes unchecked.
- `_lym/landing/summary.md` ("refuses an index entry out of the `- [name](path)` shape") states the same unbounded claim.
- Either widen the bullet class or state the bound: `-` or `*` bullets only.

**3. LOW: `_lym/landing/summary.md`, Design decisions, "**No config reinterpretation for `profiles`.**" against the changed `**Door:** one-way`**
F4 made the door one-way because the diff changes what the `docs` profile and the bench-pair guard mean. The bullet's heading still reads as a denial of that. Its body is only about the reconcile mechanism: "`docs.darn.darn.report_dir` drops and `research` appears".

I found no other disagreement in the F1, F2, F6, F7, F8, F10, F11 or F12 text. A search of `by:` lines under `docs/research` printed no value lacking both a model and `unknown`. That search only matched lines starting `by: `.

Tool calls (3 of 6):
- A repo-wide grep for `docs` run, bench or profile wording, "report preamble", "same outcome" and `linksExistingFile`. My context had searched only `internal`, `cmd`, `contracts`, `pattern` and `docs/modules`.
- A grep of the `by:` values under `docs/research` for ones with no model. My context held only the searches for the two exact old values.
- A read of the skill's bullet, its git log and the matching lines of the shipped board policy. My context held neither file's text.

I created no throwaway repositories.
