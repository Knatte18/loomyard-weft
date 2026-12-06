```yaml
lens: code-affected-set
outcome: reported
```

Task: review the diff through the code-affected-set lens. That means finding everything outside the changed lines that states, reads or asserts the changed wording, and reporting any of it the diff leaves wrong.

**Per change, the set found:**

1. **F6 prime-session reason** (`internal/areaengine/session.go` `NarrowsToPair` doc, `internal/areaengine/doc.go` package doc, `docs/overview.md` area paragraph). This replaces "since it has no task pair to narrow to" with the reason the prime's verbs need the hub's domain.
   - Same three sites: covered.
   - `internal/areacli/session.go:97`, the `hubWideRoles` doc comment, still says "A session of the prime keeps the hub's domain too, since it has no task pair to narrow to." Not covered: it keeps the reason the diff replaced everywhere else.
   - No test, stencil or fixture asserts this prose. The grep found only the `websterengine` "no task pair" comments, which are unrelated.
2. **F5 stored-strand sentence** (`docs/overview.md`). "launched before its hub's area was on … resumes with the area's whole domain" becomes "stored before its hub's area was turned on … resumes unnarrowed: it keeps the area's whole domain".
   - `internal/areacli/doc.go:74-75` keeps the old phrasing ("launched before its hub's area was on … resumes with the area's whole domain until it is launched afresh"). It means the same thing and the diff did not need to change it: covered, no defect.
   - The `internal/shuttleengine` doc and `areasession.go` describe the session-verb wrap but make no claim about stored strands: no change needed.
3. **Repository rules and declared PATTERN changes.**
   - The directive declares no PATTERN changes, so none are owed.
   - `PATTERN-closed-area` has no background file.
   - `PATTERN-code-conventions`: the `doc.go` edit documents only its own package, so it complies.
4. **Commit messages** (`a9175397f`, `fea1c36c6`).
   - Neither carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed for a doc-only change.
   - The messages match the diff.

**Findings:**

- **MEDIUM**, class `consistency`, location `internal/areacli/session.go:97`.
  The `hubWideRoles` doc comment still gives the superseded reason ("since it has no task pair to narrow to"). The diff swapped that reason for the "create, start, land and remove the hub's task worktrees and act across them" reason in `NarrowsToPair`, the areaengine package doc and the overview. The repository now explains the same rule with two different reasons, and the change description calls the old one a description of the case rather than a justification.
  Evidence: `internal/areacli/session.go:97`; compare `internal/areaengine/session.go:24-25` and `docs/overview.md:1103-1104`.

Tool calls:
1. Grepped the repository for the old wording ("no task pair", "launched before its hub", "resumes with the area", "resumes unnarrowed") and the closed-area pattern file. The manifest covered only the three changed files, not other sites stating the same rule.
2. Read `internal/areacli/session.go:88-105`, `internal/areacli/doc.go:60-80` and grepped "prime" in the areacli and shuttleengine docs, to see the full text of the two hits from call 1.

I created no throwaway repositories.
