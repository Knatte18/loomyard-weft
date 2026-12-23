# Refuse the push of a task branch that adds a secret file

`secret-files-in-code-commits` · Note · enhancement, fabric

Depends on: [`remove-webster`](design-remove-webster.md)

## Seen

Lym refuses a secret file, such as `.env` or `*.pem`, in its own fabric commits and in the commits of a planned batch.
A darn writer, a fixer and a sampler commit code with plain `git commit`, and nothing checks those commits.
Their task branch is pushed to origin during the run, so a secret in one is public before any review of a public repository.

## Idea

One check that covers every recipe: refuse the push of a task branch whose unpushed commits add a path
`internal/secretpath` matches, or one `fabric.yaml`'s `secret_paths` names, also when a later commit deletes the file.
The refusal names the commit and the file, and stops the run for its parent.

Reuse the matcher and the read of added paths that `remove-webster` keeps.
Where the push check covers a batch's commits too, the batch's own check goes.
One test through an existing push flow is enough.
