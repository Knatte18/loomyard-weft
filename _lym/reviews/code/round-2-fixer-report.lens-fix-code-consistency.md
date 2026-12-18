```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the F1 and F2 fixes for agreement with their surroundings and the sets they had to cover, through the consistency lens.

**Findings:** no findings.

**Findings whose set I left unchecked:** none. I reran one search for both findings, covering the phrases the F1 fix rewrote and the `darn-guards` key.

- **F1 docs:** the old phrases ("changed test of another tier", "unrun changed tests as a", "whether the derivation narrows") now appear only in the rewritten `internal/gatecli/doc.go:240`. No other doc, comment or YAML carries a stale twin. The `template.yaml` line has the new wording ("names each changed test it leaves unrun"), and `_lym/landing/summary.md` validated `ok`.
- **F2 declaration sentence:** `pattern/PATTERN-test-only-code.md:34` agrees with `PATTERN-test-speed.md` lines 70, 184–190 and 203, which all treat `darn-guards` as a declared gate key. It also agrees with `template.yaml:38`, which says a hub may declare the key and the template leaves it out, since the new sentence is scoped to this repository's hubs.

I left `internal/gatecli/stepsdoc.go` unread because the review already quotes the lines it needs ("Explicit targets add no such run", "Bound: a `--guards` call over explicit targets names none"), and the new `doc.go` text matches them.

**Tool calls:**
1. `grep -rnE ...` over `internal`, `pattern` and `docs`: searched for twins of the rewritten phrases and for `darn-guards`, since my context held none of those sites.

I created no throwaway repositories.
