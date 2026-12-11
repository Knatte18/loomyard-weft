# No TypeScript comment, testing or build skills for agent sessions

`ts-language-skills-missing` · Task · enhancement, shuttle · starting · Worktree-Create

Seen in the TypeScript sandbox hub trial (docs/research/typescript-hub-trial.md), 2026-12-11.

The writer, reviewer and fixer on the TypeScript hub loaded only the language-neutral skills (scribe:prose, scribe:code-quality, scribe:testing).
The scribe plugin had no TypeScript skills, so `language.skills` had nothing to name, and docs/typescript-hub.md does not mention the key.

## Decision (operator, 2026-12-11)

The TypeScript skills are written in the scribe plugin, the same way as its golang, python and csharp sets;
They landed in scribe (ecc6f66) on 2026-12-11:
`scribe:typescript-comments`, `scribe:typescript-testing` and `scribe:typescript-build`.

## Work in lym

The typescript preset of `lym config preset` names those three in `language.skills`,
and docs/typescript-hub.md documents the key.
