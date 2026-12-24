<!-- This is what the worker and the reviewer of a rewrite block may not do.
     It declares no marker and no engine block.
lym-stencil: sha256=518de217137ab1ad2149d74c07c6c383e0f1bf69b882c15e47b8023aa40e9d52 build=eee484f0cee9919263916c1ef68ac8ad15643c42 time=2026-12-24T12:35:41Z -->

- Change no code. A directive, such as `//go:build` or `# noqa`, is code.
- Run no git command that writes, and no build or test.
- Never `cd`: reach another directory through an absolute path, `git -C <dir>` or `env -C <dir>`.
