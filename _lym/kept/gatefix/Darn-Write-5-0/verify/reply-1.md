Fixed: `TestCLIForm_EveryCommand` reported the `lym board intake import` Long text at 2298 bytes against the 2000-byte cap.
I shortened the field line for `vetted_comments`, the success and failure paragraph, and the vetting paragraph in `internal/boardcli/intake.go`.
The rationale for the comment count and the unseen-edit gap moved into the package doc in `internal/boardcli/doc.go`.
Committed as `fix: shorten intake import help under the Long cap`.

`lym gate test --gate darn-guards` and `lym gate test --gate darn-write` both pass, and `lym loom lint-comments` reports ok.
Nothing left unfixed.
