```yaml
lens: leanness
outcome: reported
```

Lens task: leanness review of the decision record and support log, looking for content to move or cut.

1. **MEDIUM, D9: quarry's grammar is restated in the record.**
   D9 repeats quarry's Python forms: the source-root unit rule, the member form, the kind mapping, the head span, `glyph.Python` and `UnitPath`. Its Bound also explains why quarry's `name` predicts kind `method`.
   quarry owns these forms, as the python project entry says ("quarry owns the glyph grammar for Python; lym takes it as quarry exposes it").
   Restating them in lym's record gives a second copy that goes stale if quarry amends them before v0.5.0.
   Completeness test: D9's own plan writer needs only the lym-side points, which are the four bullets plus "re-sign compares heads only".
   Fix: cut the forms paragraph and point to quarry's `docs/glyph.md` at v0.5.0. Keep the re-sign bound as one line. The relayed forms belong in the support log, Turn 3.

2. **MEDIUM, Open risks bullet 1 (emphasis, not a cut).**
   The record leaves it to the farm test to find out whether `uv pip install --offline` with `UV_FIND_LINKS` installs the exported hashed requirements.
   That is a fact D7 rests on, handed to a later step, which the rubric's "deferred research question" bullet names.
   The leanness fix is not to grow the risk text. Either settle the fact now, or state in D7 what a failure would mean, such as the farm keeping Python runs local.

3. **LOW, Goal vs Scope: the parts are listed twice.**
   The Goal's sentences name every part: scoper, red-first, counter, farm, doc and plan glyphs. Scope "In" lists the same parts with their D-ids.
   Fix: keep the Goal to its first two sentences, the outcome, and let Scope carry the list.

4. **LOW, Constraints: the PATTERN bullets repeat the rationales.**
   The `PATTERN-code-conventions` bullet repeats D1's Rationale, and the `PATTERN-gate-farm` bullet repeats D7's Rationale.
   Fix: keep each fact in one place, either the Constraint or the Rationale.

5. **LOW, Auto-mode assumptions: each bullet repeats a decision verbatim.**
   The section is required by the spec, so it stays. Its bullets could be cut to a few words plus the D-id, since the decisions already state them.

6. **LOW, Acceptance criteria: two Review bullets overlap.**
   The `Review:` bullet for D5 duplicates the D8 bullet, because D8's list already holds D5's setup: `.venv` made by `gate.build`, `.venv/bin/python -m pytest`, and pytest as the one runner.
   Fix: merge them into one bullet naming both D5 and D8.

7. **LOW, D2 Rationale: deliberation narrative.**
   "the operator asked how far the scoper reads imports" is support-log material, already in its ledger.
   The rest of the Rationale stays: the suffix rule needs no source-root rule and handles src and flat layouts.

8. **LOW, D6: the rationale is stated twice.**
   The Bound ("a system interpreter is not relocatable") and the Rationale ("a uv-managed CPython is self-contained, where a system Python is spread across `/usr`") say the same thing.
   Fix: keep one.

No further tool calls were made; everything this lens needed was already in context.
