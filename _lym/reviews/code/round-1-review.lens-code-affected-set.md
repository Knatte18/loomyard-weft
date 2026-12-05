```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's changes force outside the lines they touch.

**Per change, the set I found:**

1. **Weaver step 2 read bound** (`contracts/stencils/weaver/weaver-template-batch.md:85-89`)
   - Same stencil, line 59 ("read per card, as the steps below say"): consistent, covered.
   - Lines 38-39, the journal `Reads:` span: kept in the new text, covered.
   - `internal/weaverengine/render_test.go`: no assertion on the changed prose, covered.
   - `contracts/specs/loom-plan-spec.md:132` and `contracts/stencils/loom/loom-block-plan-cards.md:14,76` define `Uses:` as "what the card reads" and say nothing of when it is read: consistent, covered.
   - `internal/heddleengine/shipped.json:13`, the round-of-edits instruction the same session receives: left in tension, see F1.
2. **Webster header and step 2 read bound** (`contracts/stencils/webster/webster-body-implementer.md:7-8, 59-64`)
   - "bounded as step 2 says": resolves to step 2 (lines 45-76), which holds the read rule. Covered.
   - The single-message, no-slices and no-re-read rules: kept at lines 60, 64 and 65. Covered.
   - `internal/websterengine/template_test.go:872,885` assert only the "## The FRESH-READ rule\n\nNo code reaches you from Master" opening, which is unchanged. Covered.
   - The `lym quarry resolve` stencils and code (`loom-block-plan-glyphs.md:16`, `internal/quarrycli`): unaffected.
   - `webster-body-verify-fix.md` and `weaver-body-verify-fix.md` "before you edit anything" lines: these govern another role's own files, not card targets. Unaffected.
   - `shipped.json:13`: same tension as change 1, see F1.
   - No other stencil under `contracts/stencils/webster` or `contracts/stencils/weaver` still says to read every target and `Uses:` file (grep: only the two changed files mention `Uses:`). Covered.
3. **fslink allowlist entry** (`internal/fslink/linkcalls_enforcement_test.go:29`)
   - main's copy of the same file carries an entry with the same key but a different `Why`, added after the merge base. `git merge-tree main HEAD` reports a content conflict in this file. See F2.
4. **lymcwd allowlist entry** (`internal/lymcwd/enforcement_test.go:126-129`)
   - main's copy (lines 127-128) has identical text, so it auto-merges. Covered.
   - The second commit's message (`117927ce1`) has no body explaining why a task about stencil reads changes two guard allowlists. See F2.
5. **Declared PATTERN changes**: the directive declares none, so there is nothing to land. No PATTERN.md or `pattern/` entry describes the implementer's read rule (grep hit only `pattern/PATTERN-test-speed.md:280`, which is unrelated).

**Findings**

- **F1 — MEDIUM — consistency**
  - Location: `contracts/stencils/weaver/weaver-template-batch.md:88` and `contracts/stencils/webster/webster-body-implementer.md:8,63`.
  - Summary: "Read a `Uses:` entry only when an edit needs it" makes the implementer read mid-card, between edits. That contradicts the shipped standing instruction the same session receives, which counts a card as a round. It says to read everything the round needs in one message, make a second round of reads only for files the first round named, and never spread an edit, a read and another edit over turns.
  - Evidence: `internal/heddleengine/shipped.json:13`. The Webster header (line 8) and `_lym/landing/summary.md` both frame `Uses:` reads as on demand, so they cannot be read as part of the first message.
  - Fix: say the `Uses:` spans an edit needs are read in the card's one up-front read message, never between edits. Or state which instruction wins.

- **F2 — MEDIUM — scope**
  - Location: `internal/fslink/linkcalls_enforcement_test.go:29` (commit `117927ce1`).
  - Summary: the out-of-scope allowlist commit duplicates a fix main already carries. Its fslink `Why` differs from main's line, so the branch conflicts with main in this file on landing. The commit message has no body naming why a stencil task touches guard allowlists, and `_lym/landing/summary.md` does not mention the change.
  - Evidence: `git show main:internal/fslink/linkcalls_enforcement_test.go` line 29; `git merge-tree --write-tree main HEAD` reports "CONFLICT (content): Merge conflict in internal/fslink/linkcalls_enforcement_test.go"; `git log 07a2b723b..main` lists `3229d5a47` touching these files.
  - Fix: make the branch's fslink entry byte-identical to main's, or take it through a merge from the parent. Then name the guard fix in the change description.

**Tool calls**

1. Grepped `contracts`, `docs` and the stencil tests for other copies of the read rule and for prose assertions. The manifest held only the two changed stencils and a file-level grep of the tests.
2. Read `loom-plan-spec.md:128-136`, `loom-block-plan-cards.md`, `loom-block-plan-glyphs.md`, `loom-rubric-plan-review.md` and `PATTERN.md`/`pattern/` for rules on `Uses:` reads. The manifest held only line hits, not their wording.

I created no throwaway repositories.
