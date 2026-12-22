# Lym commits for an agent in a tent, asked through a mailbox of files

`tent-commit-mailbox` · Note · feature, shuttle, git, cli

Depends on: `ten:tent-core`

An agent in a tent of the new tenter can read git data and never write it, so lym makes its commits outside the tent.
The operator approved the way the agent asks for one on 2026-12-22: a mailbox of files.

## How it works

1. The policy lists a small mailbox directory under `write`, outside the repository, so it is never committed.
2. The agent runs one command, such as `lym commit -m "<message>" <paths>`, which writes a request file there and waits.
3. Lym watches the directory from outside, checks the request and commits.
4. Lym writes the answer beside it: the commit hash, or why it refused.
5. The agent reads the answer and works on, so it can commit several times in one turn.

Tenter needs nothing new for this, since the mailbox is an ordinary writable directory.

## What lym must hold to

- A request is untrusted data: a message and paths inside the project, never free git arguments.
- Lym opens a request only when it is a regular file, and follows no link, in the mailbox or in the paths.
- Git outside the tent runs no hook, filter or nested repository of the tree the agent wrote.

## Open until Loomyard takes the new tenter into use

- Whether the agent's other lym commands, such as creel posts and board writes, go through the same mailbox.
- Whether a request can also ask for a reset.
