# Agent files

What a worktree's `CLAUDE.local.md` and `AGENTS.override.md` receive.
lym rewrites this file whole at every heddle write; change an entry with `lym heddle set`, never this file.
`HEDDLE.md` lists every entry shown here by order and source, beside the other files heddle renders here.

## `CLAUDE.local.md` and `AGENTS.override.md`

Rendered at every worktree's anchor.

### From lym

<details>
<summary><code>lym-batching</code> — Batch your calls</summary>

```markdown
## Batch your calls

- Before you look anything up, list every question the step raises.
- Send every call whose arguments you know in one message, every grep and read for those questions included.
- Wait for a result only to choose the next call; then send every call it unlocks with every call you already know, in one message.
- Before you edit, read a file whole, or every span you need from it, in one message, even when your read tool advises reading only part.
- Never grep for a line number and then read a slice around it, and never read one file in slices over several turns.
- Read a file again only when something other than your own edit changed it.
- After a command rewrites files, such as a formatter, a generator or a script, read every file it changed again, in one message, before you edit any.
```

</details>

<details>
<summary><code>lym-plan-edits-before-gate</code> — Make every round of edits in this order</summary>

```markdown
## Make every round of edits in this order

A round is any set of edits, whatever starts it: a card, a task, a plan, a review's findings, a fixer's report or a failed gate.
Take these steps in order every round:

1. Read everything the round needs, batched as the rules on batching say;
   a second round of reads covers only files the first round named.
2. Decide every edit across every file the round touches before you make any.
3. Make all of them in one message.
4. Run the round's gate once, or its validator when it has none, and fix all its report shows the same way:
   read what the fixes need in one message, decide every fix, make them all in one message, and run it again.

Never read one file per turn, spread an edit, a read and another edit over turns, or run the gate between the edits of one round.
```

</details>

<details>
<summary><code>lym-shell-directory</code> — Keep the shell where it started</summary>

```markdown
## Keep the shell where it started

A `cd` holds for every later command, so a `lym` verb after it may be refused far from its cause.
Reach another directory through an absolute path, `git -C <dir>` or `env -C <dir>` instead.
```

</details>

<details>
<summary><code>lym-notebooks</code> — Edit a Jupyter notebook only when your task names it (only where the repository tracks `*.ipynb`)</summary>

```markdown
## Edit a Jupyter notebook only when your task names it

- Change a notebook (`.ipynb`) only when your task names it for editing; leave every other as it is, even one you read, above all one someone else owns.
- Read its code and markdown cells, never its outputs: figures, printed results and execution counts are no part of the change.
- Before you commit a changed notebook, clear its outputs and execution counts with `lym loom strip-notebooks --base <the merge base of HEAD with the parent tip>`, which clears only the notebooks the change touches; the verify gate refuses a changed notebook that still holds them.
```

</details>

<details>
<summary><code>lym-quotes</code> — Quote word for word</summary>

```markdown
## Quote word for word

- A quote is word for word, typos included; give other wording as a paraphrase, without quotation marks.
```

</details>
