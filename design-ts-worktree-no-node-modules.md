# A fresh TypeScript task worktree has no node_modules, so npx fetches strangers

`ts-worktree-no-node-modules` · Task · bug, gate, shuttle · starting · Worktree-Create

Seen in the TypeScript sandbox hub trial (docs/research/typescript-hub-trial.md), 2026-12-11.

A task worktree gets no node_modules until the first gate call runs gate.build. The darn writer, before that call, ran `npx tsc --noEmit` in its worktree; npx found no local tsc, downloaded the unrelated registry package `tsc@2.0.4` and ran it, which printed that it is not the TypeScript compiler. The session ran no other type check before committing.

So an agent that checks its own work in a fresh worktree gets no check, and executes a package nobody chose. To weigh: install at worktree creation, run gate.build before the first writer session, or give sessions an npm setting that stops npx from installing.