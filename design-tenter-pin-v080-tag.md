# Move the tenter dependency from a main-commit pseudo-version to the v0.8.0 tag

`tenter-pin-v080-tag` · Task · enhancement, fabric · draft

**Seen:** `tent-drop-bolt-git-grants` pins tenter to commit 37bce16 on tenter main by its pseudo-version `v0.7.1-0.20261215110401-37bce16a5b99`.

**Do:** tenter v0.8.0 is tagged and pushed, holding 37bce16 and dfd1564. Move go.mod and go.sum to `github.com/Knatte18/tenter v0.8.0` with `go get` and `go mod tidy`, and fix whatever the bump breaks.