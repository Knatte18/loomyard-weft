---
round: 1
focus:
  - "internal/shellguard/llmcredit.go, llmCreditLinePattern: walk the ways the decision record says a message may be given (-m, several -m, a heredoc in the same command, any letter case) plus the other spellings of the flag and quoting (--message=, attached or unquoted values, CRLF or tab escapes as JSON encodes them, quotes or backslashes between the key and the name). Which of these carry an LLM credit line and still pass, and does the row's comment state each gap it keeps?"
  - "internal/shellguard/llmcredit.go, the two-pattern Patterns row: confirm that both patterns must match for a denial, then settle which everyday commands that do not add such a line are denied, such as a commit beside a grep or log, a quoted or heredoc body that mentions the line, or a message that quotes it at a line start. Compare each with the record's pass cases and with the false denials the comment names."
  - "internal/shellguard commitCommandPattern, heredoc.go afterClosedHeredocsPattern and rows.go: does the commit match reach a commit after, inside or beside a heredoc in every shape the doc.go wording claims, and does the extracted helper leave the shell-edit and amend rows matching exactly as before?"
  - "The decision record's Also section asks to check text lym ships for anything that tells an agent to add such a line, and the diff changes only internal/shellguard and two test files. Search the shipped stencils, prompts, skills and config templates for it, and check whether the change description accounts for the outcome."
  - "The record says the row holds in every session, on Claude and Codex, the orch included, as the --amend row does: trace every place the amend row is installed, listed or counted (engine hook settings, notices, row-count tests in every tier, docs enumerating the rows) and settle whether llm-credit appears in each."
---

Seed pass over `eda5b4ba45506380b991455776c54dc51ec630ce..HEAD`: two commits, one new shell guard row with its tests.
The weight of the review is in the two grep patterns, where both misses and false denials are decided.
