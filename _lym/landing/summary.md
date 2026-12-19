# Refuse autonomous sessions script interpreters of other languages

An autonomous session should analyse with lym's own verbs, with jq, grep or awk, or with a helper in its repository's own language.
It should not run an ad hoc script in another language, such as Python in a Go repository,
or read lym's record files, such as gate run records, in place of the verb that reports them.
The run limits stencil now states both rules.
A figure no lym verb reports is named in the session's report, to be filed as a note.
The shell guard enforces the interpreter rule; the rule on record files is stated only, with no guard behind it.

## Shell guard

A new `foreign-script` row refuses every interpreter in the language table that the hub's own row does not list.
The hub's row is the one `gate.scoper` names.
The row is installed for every non-interactive launch, on both the Claude and Codex engines.
A hub whose language row lists no source extension, the `none` row included, gets no such row and keeps every interpreter.
Interactive sessions keep every interpreter too.

## Design decisions

- The interpreters are table data in `internal/langtable/languages.yaml`: a `script_interpreters` list per language row,
  and `unrowed_script_interpreters` for perl, ruby and php.
  A row that lists one of the unrowed ones lifts it for that row's hubs.
- `shuttle.deny_python: false` no longer lets Python through everywhere.
  It lifts the `python` row alone, so a non-interactive session in a hub of a non-Python language with source extensions is still refused Python.
  This includes a Python-based rename tool that such a session calls directly as `python` or `python3`.
- `gateslot.LoadRefuseRaw` is replaced by `LoadLaunchGuards`, which returns the `gate.refuse_raw` list and the hub's language row.
  When the gate config does not load in full, both are still read from the merged layers.
- The match is on static command text, so it is a guardrail and not a barrier.
  An interpreter behind `uv run`, `npx`, `eval` or a script's shebang passes,
  and a repository program of the same name, such as `tools/node`, is refused.

## To check

- A hub of unknown language must not be refused every interpreter.
  Check in `internal/shellguard/rows.go`, `Rows`, that a row with no source extension, such as `none`,
  adds no `foreign-script` row.

## Merge danger

**Door:** two-way
**Blast radius:** shellguard
