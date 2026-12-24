# lym rewrite: a Haiku reviewer per block, and Sonnet alone for large files

`rewrite-block-reviewer` · Task · enhancement, stencil

Depends on: [`rewrite-trial-rest`](design-rewrite-trial-rest.md)

The rewrite instructions of `lym rewrite` know one worker per block.
The pilot `rewrite-trial-rest` showed that a second, fresh reader per block puts back facts the worker lost,
and that this helps more than a longer prompt or a higher effort.

## What to change

- After a worker finishes a block, a fresh `haiku[medium]` reviewer reads the block's diff and files and puts back lost facts.
  It changes nothing else.
- The worker stays `haiku[medium]`.
- A file whose reckoned context passes 100k tokens for a `haiku[medium]` worker goes to one `sonnet[medium]` worker alone,
  in a block of its own and with no reviewer.
  That worker takes `short` and `long` in one pass, so the file is in one round's plan only.
- `lym rewrite divide` picks the large files from the rate and puts both kinds of block in the same plan.
  It prints each block's model, and whether it takes a reviewer.
  It has today no round that takes `short` and `long` together, and one model per plan.
- The defaults for ordinary files, `short` and `long`: `haiku[medium]`, a target of 75000 tokens and a rate of 3.1 tokens per byte.
- `lym rewrite check` runs on a reviewed block after the reviewer, so that it judges the final text.
- The coordinator text starts the reviewer and counts its tokens beside the worker's.

The worker's template is `contracts/stencils/rewrite/rewrite-template-worker.md`.
Take the two prompts below as they stand, with the template's own placeholders.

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
# The reviewer's prompt

```yaml
model: haiku[medium]
used for: the `long` round of the pilot; `short`, try 3, ran an earlier form of the lines on lost facts and vague names
placeholders: <block>, <skills>, <worktree>, <diff>, <files>
```

One fresh agent per block gets the text below, after the writer is done and its block passes the check.
`<diff>` is a file with the block's `git diff`, and `<files>` is one `- <path>` line per file.

````text
Review the rewritten comments of block <block>.

Load these skills before anything else: <skills>.

Another agent rewrote comments of the files below to the rules of those skills. Only comments changed.
Read the diff and each file whole with your file-read tool, all in one message.
The `-` lines of the diff are the old text. The paths start at `<worktree>`:

- <diff>
<files>

Go through the diff hunk by hunk, compare the old text with the new, and look only for:

- a lost fact: something the reader needs that neither the new text, the name nor the signature says,
  also when another function's comment says it;
- a lost warning about what must not be done, or its lost reason;
- a vague name: an outside program, an exact command or a standard-library name that became a general word,
  but not a name of this repository's own;
- a false claim: new text that the code beside it does not bear out.

Put back what is missing in the shortest words, and correct what is false. Rewrite nothing else.
These cuts are right, so leave them: how the code works, who calls it, how it can fail, what other packages do,
and the docstring of a test function.

- Edit the source files only, with your file-edit tool, and only comments the diff changed.
- Change no code. A directive, such as `//go:build`, is code.
- Run no git command that writes, and no build or test.
- Never `cd`: reach another directory through an absolute path, `git -C <dir>` or `env -C <dir>`.

End with one line per comment you changed, as `<path>:<line>: <what was missing or false>`, or with `none`.
````
