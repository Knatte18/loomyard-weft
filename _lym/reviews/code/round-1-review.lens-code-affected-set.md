```yaml
lens: code-affected-set
outcome: reported
```

Task: the affected-set lens, meaning what the diff's changes force outside the lines it touches.

**Affected set per change**

1. `lym rewrite check` now formats in place and obeys `gate.format`. The statements of what that key switches off:
   - Covered: `docs/languages.md:95-97`, `docs/overview.md:1182`, the `check` help, the `rewriteengine` package doc.
   - Not covered: `internal/gateslot/template.yaml:9`, `internal/gateslot/doc.go:165-166`, `internal/gateslot/config.go:61-64`, `internal/gateslot/keynames.go:13`, `docs/overview.md:499` (F1).
   - `internal/sourceformat/doc.go` names no closed list of callers, so it still holds.
2. New output key `notes`. The help, the lead and checker steps of the spec, and the integration test cover it. No other reader exists.
3. `Sources.Format` and the changed `Check` contract. The one production caller, `internal/rewritecli/cli.go`, sets the field. No other caller or test builds `Sources`.
4. `prompt` is now short, with a new `prompt_file` on the block and its review.
   - Covered: the `divide` help, lead step 3 and 4 of the spec, `docs/overview.md:1180`, `lymdirs.RewriteDirName`, `pattern/PATTERN-lym-files.md`, the integration test.
   - The worker and reviewer stencils' text still holds, since the full prompt renders from them unchanged.
   - Not covered: the doc comments in `contracts/stencils/stencils.go:768,773` (F2).
5. A new check reason, the agent never read its full prompt. The help, package doc and test cover it.
6. The spec's new checker role. The task stencil and `contracts/orchrole/orch-role.md:329` still hold. `contracts/specs/specs.go:170` is not covered (F2).
7. The `divide` help lost sentences. The output keys `rate` and `rate_from` they described are still printed (F3).
8. Rule documents. The formatter and comment kind registries in `PATTERN-language-table` are unchanged. No PATTERN change is declared, and `PATTERN.md` needs no entry change.
9. Commit messages. A `Root-Cause:` trailer is present and names a defect the diff removes. There are no departures, no loosened assertion and no measured claims.

**Findings**

- **F1. MEDIUM, consistency, `internal/gateslot/template.yaml:9`.** The descriptions of `gate.format` still say it governs two things, and it now governs three.
  - The template comment, which is what an operator sees in the config, ends "false turns both off and makes no formatting commit".
  - `internal/gateslot/doc.go:166`, `internal/gateslot/config.go:61-63`, `internal/gateslot/keynames.go:13` and `docs/overview.md:499` repeat the two-part list.
  - An operator who sets the key to false is not told that rewritten files then go unformatted.
  - Evidence: those lines, against `internal/rewritecli/cli.go:419-431` and `docs/languages.md:96`.
  - Fix: add the formatting by `lym rewrite check` to each of the five.

- **F2. NIT, consistency, `contracts/stencils/stencils.go:768`.** Three doc comments describe the old hand-over.
  - `RewriteTemplateWorker` and `RewriteTemplateReviewer` (line 773) are each called the prompt "which a lead hands it". The lead now hands over only the short prompt, and the agent reads this one from `prompt_file`.
  - `contracts/specs/specs.go:170` calls the spec the instruction of "a rewrite's coordinator and its leads", which leaves out the checkers.
  - Evidence: `contracts/specs/rewrite-coordinator-spec.md`, lead step 3 and `## A checker`.

- **F3. LOW, consistency, `internal/rewritecli/cli.go` (`divideCommand` help).** The diff drops "divide prints the rate and where it came from", but the verb still prints `rate` and `rate_from`.
  - The help now leaves those two output keys undescribed, and nothing in the board entry asks for the cut.
  - Evidence: the `output.Ok` call in `divideCommand`, against the removed help lines in the diff.
  - Fix: restore the sentence.

**Tool calls (2)**

1. Read the `gate.format` comments in `gateslot/config.go` and `keynames.go`, the formatter text in `docs/languages.md`, the format lines in `docs/overview.md`, and the doc comments in `stencils.go`, `specs.go` and `orch-role.md`. My context held only single grep lines of these.
2. Searched `PATTERN.md`, `pattern/` and the Go tree for further statements about formatting and for other users of the rewrite packages and spec. My context held no such search over the pattern files or `cmd/`.

I created no throwaway repository.
