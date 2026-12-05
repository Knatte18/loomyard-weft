```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: find everything outside the diff's lines that its changes force, and report what the diff leaves wrong.

**Per-change affected set:**
- There are no changes. `HEAD` is `396fd1e3e54e147579d43c4c696edc3bf3f887e1`, the review base itself. `git log --oneline 396fd1e3e..HEAD | wc -l` printed `0`, so the range holds no commit and no hunk.
- No signature, output, key, message, file shape or behaviour changes, so nothing outside the range is affected and no caller, test, doc, stencil, fixture or rule document can be left wrong.
- **Stencil wording:** does not apply, because the range changes no stencil.
- **The repository's own rules:** no PATTERN entry is touched, because the range changes no file.
- **Declared PATTERN changes landed:** this round's directive declares no PATTERN changes, so nothing has to land.
- **Commit messages and departures:** the range has no commits, so there is no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer to judge. The record's `No bug fixed` entry covers the missing `Root-Cause:`, and owning that is outside this lens.
- `isEventRecordCommit`, `hubevents.DigestFileRel` and the `RenderDigestFile` header are already on the base through `bbfccc5a6`. The range does not change them, so they are no subject here.

**Findings:** none.

**Tool calls:** none. My context already showed the empty range: the commit count and `HEAD` matching the base.

**Throwaway repositories:** none created.
