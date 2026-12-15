# Move the tenter dependency from a main-commit pseudo-version to the v0.8.0 tag

`tenter-pin-v080-tag` · Note · enhancement, fabric

Depends on: [`tent-drop-bolt-git-grants`](design-tent-drop-bolt-git-grants.md)

**Seen:** `tent-drop-bolt-git-grants` could not wait for tenter v0.8.0, so it pins tenter to commit 37bce16 on tenter main by its pseudo-version.

**Idea:** once tenter tags v0.8.0, move go.mod and go.sum to the tag. Trivial change, profile `speed`.