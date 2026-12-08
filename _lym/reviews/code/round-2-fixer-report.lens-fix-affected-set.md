```yaml
lens: fix-affected-set
outcome: reported
```

Task: run the fix-affected-set lens on the round-2 fix, an edit to the third Design decisions bullet in `_lym/landing/summary.md`.

Unchecked findings: none.

F1's premise covers one site: that bullet, which still lacked the correction the ruling asked for. The whole `summary.md` is in my context and no other sentence in it mentions `darn.report_dir`. Its opening paragraph and "What changes" make no claim that the passage covers study runs. The new bullet makes all three points the fix asks for: the docs profile sets no `report_dir`, which `internal/runprofile/template.yaml:96-98` confirms; this change only reports the empty landing and keeps the description findable; and landing the report as a file is left to a follow-up.

No findings.

Tool calls made: none. My context already held the whole changed file and the template rows.
Throwaway repositories created: none.
