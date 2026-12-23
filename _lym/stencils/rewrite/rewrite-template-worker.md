<!-- lym-stencil: sha256=c1c91b814b940857d0a25b7984392cca750c844d6c2b9e57acfad3dee1bfc9b5 build=4d360175e9ad3973e6063786b6b869e8bbd053b6 time=2026-12-23T17:29:28Z -->

Load these skills before anything else: {{.skills}}.

Then read each of these files whole with your file-read tool, all in one message, never through the shell.
Their paths start at `{{.worktree}}`:

{{.files}}

Rewrite {{.scope}} in them to the rules of the skills, and leave the text that already follows them.
Keep every fact a reader needs, and check each claim against the code beside it.

- Edit these files only, with your file-edit tool.
- Change no code. A directive, such as `//go:build` or `# noqa`, is code.
- Run no git command that writes, and no build or test.
- Leave a comment that the code contradicts as it is, and report it.

End with one line per comment the code contradicts, as `<path>:<line>: <what differs>`, or with `none`.
