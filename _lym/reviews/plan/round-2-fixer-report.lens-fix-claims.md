```yaml
lens: fix-claims
outcome: reported
```

Task: check the claims made by the fix (fix-claims lens).

One finding.

**MEDIUM: card 11, the doc comment holding the docker command as an indented code block**

- **Changed text:** "It gives the image … and, as an indented code block, the command, … `docker run --rm -v <checkout>:/src -v <lym>:/usr/local/bin/lym:ro -w /src buildpack-deps:bullseye-scm sh -c '…'`."
- **Problem:** written as one code-block line, the command fails the comment lint. The card's gate runs that lint, so the step cannot be carried out as written.
- **Evidence:**
  - The command is far over `LineLengthLimit = 120`.
  - `isExemptFromLength` (`internal/commentlint/linelength.go`) exempts only headings, blockquotes, table rows, and a code span or unbroken word that alone reaches the limit. It does not exempt indented code, and `findNewLongLines` checks every new comment line.
  - The indented-code skip in `internal/commentlint/doc.go` applies to the paragraph-level line-break check, not to line length.
- **Change:** have the card say the command is split over several code-block lines, each under 120 characters, with shell `\` continuations.

**MEDIUM: card 8, the temporary `lym` copy when steps 1 and 5 are skipped**

- **Changed text:** "it copies the `lym` part to a temporary file beside `Machine.LymBinary` … " together with "Then it runs the steps in order, skipping each step whose target already hashes to the manifest's value".
- **Problem:** the copy is now made before any step, including when the installed `lym` already matches and steps 1 and 5 are skipped. Nothing removes it then, so it stays beside the installed binary.
- **Evidence:** the card states removal only for a mismatch ("leaves no temporary file"), a failed probe and an interrupted probe. Before this change, the copy was made inside step 1.
- **Change:** have the card say the copy is removed when steps 1 and 5 are skipped.

The other added claims I checked hold:

- The link scan matches only calls on the `os` package.
- The seed pass returns on the annotation before it resolves a hub.
- `lymbin.RunWithEnvSplit` exists.
- The overview's tier0 total adds up to 7.5 s.

Tool calls:

- Read `internal/fslink/linkcalls_enforcement_test.go` lines 56-96, because the context held only grep lines, not the check that the selector's receiver is `os`.
