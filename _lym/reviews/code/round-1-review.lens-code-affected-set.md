```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I traced what each change in the diff forces outside its own lines and found nothing left wrong.

**What each change reaches:**
- **`ReleasedPhrase` removed and the `slackKindPhrases` literal rewritten** (`internal/creelengine/slackpost.go`):
  - `openingSlug` (slackpost.go:116) is the only reader. Its test row "Released" goes with it (slackpost_test.go). Covered.
  - `internal/slackengine/knockoffmention.go:22-29` re-exports only the knock-off, held, merge-ready and split-ready phrases, never the released one. Covered.
  - `internal/reportengine/digest.go:21` `operatorWaits` never listed released. Covered.
  - `internal/creelengine/doc.go:39` describes `[operator] <kind phrase> <slug>` in general terms without listing phrases. Covered.
  - No other Go reference to `ReleasedPhrase` exists; the repo-wide grep is empty. Covered.
- **The released line moves to the pane and loses `[operator]`** (`role-autonomy.md` Releasing notes and `role-triage.md`'s full-stamped step):
  - No other text in `contracts/`, `contracts/stencils/`, `docs/` or the heddle shipped layer still says to post `[operator] released`. Covered.
  - `docs/overview.md:1059` and the table row at `docs/overview.md:2261` describe the hook's `[operator]` filter, which is unchanged and still true. Covered.
  - No Go test asserts the old wording. Covered.
- **Reaching Slack now names the four action lines** (`role-autonomy.md:306-313`):
  - The knock-off text (role-autonomy.md:113-116), the held text (:263), the split-ready text (:289) and the merge-ready text (:300) each still open with `[operator]`, which matches. Covered.
  - `role-slack.md:20-24` now carries the status-line exception, consistent with Reaching Slack. Covered.
  - `contracts/orchrole/orch-role.md:113` describes only knock-off lines. Covered.
- **Repository rules:**
  - `PATTERN-code-conventions` holds: the phrases stay named constants and no literal is repeated.
  - No PATTERN changes were declared, so nothing had to land.
  - The commit messages carry no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed. The removed test row went with a deliberate behaviour removal, not a loosened check.
  - The commit claim "no released line reaches the relay" agrees with the role texts.
- **Heddle `orch-rules`:** the Go code only holds its slug as a constant (`internal/orchcli/rules.go:22`). The section itself lives in the hub's heddle layer, outside this repository, so the diff has nothing to change there.

**Findings:** none.

**Tool calls:**
1. Grep across Go, md, tmpl and yaml files for released-line and Reaching Slack wording and for `ReleasedPhrase`, plus a listing of the stencil tree. My context had no repo-wide search of tests and stencils for this wording.
2. Grep of `contracts/stencils`, `stopclass`, `orchengine`, `heddleengine` and the overview for released or status-line Slack wording, plus a Go grep for `"released"` literals. This checks stencils and Go string literals the manifest did not cover.
3. Grep of the package `doc.go` files in `slackengine`, `creelengine`, `reportengine` and `hubevents` for kind-phrase lists, which the manifest did not read.

I created no throwaway repositories.
