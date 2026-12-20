# Finalize a beam once its recorded pull request is merged

`beam-ready-auto-finalize` · Task · feature, landing, dobby · draft

Depends on: [`beam-ready-own-squash-merge`](design-beam-ready-own-squash-merge.md)

Comment on [issue #528](https://github.com/Knatte18/loomyard/issues/528):

> The same holds for `lym beam ready` itself: once the beam's recorded pull request is merged on GitHub, the beam's work is in its parent, so closing the beam (recording the landing, removing the pair, marking the project done) needs no separate ready step. lym should detect the merged pull request and finalize the beam on its own.
