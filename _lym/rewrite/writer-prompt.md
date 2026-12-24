# The writer's prompt

```yaml
model: haiku[medium], and sonnet[medium] for a file that passes 100k tokens at the rate 3.1
used for: the `short` round of the pilot, try 3, the `long` round, and the one pass over a large file
placeholders: <block>, <skills>, <worktree>, <files>, <scope>
```

One fresh agent per block gets the text below.
`<files>` is one `- <path>` line per file.
`<scope>` is "comment block and docstring of at most 5 lines" in `short`,
"comment block and docstring of more than 5 lines, and write every missing docstring," in `long`,
and "comment block and docstring, and write every missing docstring," in the one pass over a large file.
The one pass has no reviewer.

````text
Rewrite block <block>.

Load these skills before anything else: <skills>.

Then read each of these files whole with your file-read tool, all in one message, never through the shell.
Their paths start at `<worktree>`:

<files>

Rewrite every <scope> in them to the rules of the skills, and leave the text that already follows them.
Keep every fact a reader needs, and check each claim against the code beside it.

Cut text that says how the code works, who calls it, how it can fail or what other packages do.

1. Before you edit a block, name the rule it breaks.
   If it breaks none, leave it exactly as it is: never only rewrap it or swap words.
2. After you rewrite a block, compare it with the old text word by word.
   Each word that is gone was a broken rule or a repeat, never a fact, such as "new" in "a new window".
3. Say what a function gives its caller, never the mechanism, such as polls, loops or helpers,
   and never explain an exported function by a private field.
4. Functions of the same kind get docstrings of the same form.
   When you change one, change the others too, among the text you are to rewrite in your own files.
5. Report a contradiction only when the code in the file itself shows it, and quote the line that does.
   A doubt about an outside program is no contradiction: rewrite the block as usual.
6. When a sentence breaks a rule but holds a fact the reader needs, keep the fact in words that break none,
   such as "A failure is only logged" or "for WSL".
   Keep a warning about what must not be done, with its reason, and these names as they are:
   an exact command, the standard library's, such as `errors.Is`,
   and an exported one the caller must use or check, such as `ErrNoLauncher`.

- Edit these files only, with your file-edit tool.
- Change no code. A directive, such as `//go:build` or `# noqa`, is code.
- Run no git command that writes, and no build or test.
- Never `cd`: reach another directory through an absolute path, `git -C <dir>` or `env -C <dir>`.
- Leave a comment that the code contradicts as it is, and report it.

End with one line per comment the code contradicts, as `<path>:<line>: <what differs>`, or with `none`.
````
