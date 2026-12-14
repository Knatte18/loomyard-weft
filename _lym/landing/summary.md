# Sign a release at deploy and install verified releases on a receiver

A production deploy on a machine that holds a release key now writes a signed release,
and a farm listener on a machine that trusts that key can install it.
Until now a linked machine got a new build only by hand,
and the farm's server is swapped to whatever `lymfarm` a caller sends, with no check of where it came from.

The farm side is not built here: no farm server offers a release or names release serials in its Hello yet,
so no receiver installs anything from this change alone.
The listener keeps its current update path, which sends the farm its own `lymfarm`.

## What changes

- New `internal/lymrelease`: the manifest and its ed25519 signature, key and pin storage, the serial,
  the plugin tar, mirror and tree hash, the release directory, the verified-release check and the install.
  Its package doc states what an install replaces and keeps.
- The `tools/deploy` package doc now says that a signed production deploy also writes a release,
  which linked machines install through their farm listener.
  It no longer claims to be the only install route or that each machine deploys on its own.
- `lym machine release key` creates the machine's release key and prints the public half.
  `lym machine release trust <machine> <public-key>` pins it on a receiver, and `trust --clear` removes the pin.
  Both refuse inside a tent.
- Outside macOS the production `lym` is now linked statically (cgo kept for tree-sitter, `netgo,osusergo`, `-trimpath`),
  on every production deploy, with or without a release key.
  The deploying machine therefore needs a static C library.
- `tools/deploy` on a key-holding machine signs the release after installing,
  then runs `lym gate farm replace-listener` (new) in each hub on the machine whose farm is on.
- New internal verb `lym quarry probe`: it parses an embedded Go source and prints the build's commit.
- `farmwire` gains release serials in Hello and the offer, fetch and chunk frames; `ProtocolVersion` is unchanged.
- The listener records its binary's hash and the farm's serials, takes release offers,
  and logs a `release-refused` hub event when a new `lym` fails its probe.

## Design decisions

- The signature covers the binaries' hashes and a plugin tree hash, so whoever carries a release need not be trusted.
  The tree hash uses git modes on the signer and the owner's execute bit on the receiver, so umask and mtimes do not count.
- The serial is the larger of the UTC time in nanoseconds and the last known serial plus one.
  With an empty release directory the floor comes from the serials a connected farm names.
  With no connected farm either, the deploy installs the binaries, writes no release and exits with an error:
  run `lym gate farm pair` in a hub whose farm is on, then deploy again.
- A pin wins over the machine's own key and is a receiver's whole trust root.
  A machine that trusts its own key never installs an offered release, and neither does a dev build.
- An install runs under a machine-wide lock and renames `lym` last, so one that dies part way is redone at the next offer.
  The new `lym` is probed before it replaces the old one.
  A failed probe records the serial as refused and keeps that farm from taking the hub's runs, with the reason shown.
  A bad signature or wrong platform records nothing.
- `replace-listener` never waits on an active run: a listener that records one is left to drain.
- A release installs only on a receiver of the signer's `GOOS/GOARCH`.

## What the tests hold

- `internal/lymrelease`: a manifest signs and verifies; a changed hash, another key and another platform are refused;
  a differing installed `lym` is no verified release; the serial still rises after the clock goes back.
  A skipped plugin and a mirrored one, also under another umask, count as installed, and a recorded but missing one does not.
- `tools/deploy`: the production `lym` build sets the static link flags and tags,
  and each listed hub's listener is replaced through `replace-listener`, past a refused start.
  `internal/farmcore` holds that an idle listener on another binary is ended and another started.
- `internal/machinecli`: `release key` and `trust` refuse in a tent, `key` refuses on a machine that pins another key,
  and `trust` writes and clears the pin.

## To check by hand

- Not observed: that the static `lym` parses source on an older distribution's userland.
  From a plain clone of this branch (a linked worktree's `.git` points outside the mount), on a machine with Docker:

  ```sh
  CGO_ENABLED=1 go build -trimpath -tags netgo,osusergo \
    -ldflags '-linkmode external -extldflags -static' -o /tmp/lym-static/lym ./cmd/lym
  docker run --rm --user "$(id -u):$(id -g)" -e HOME=/tmp \
    -v /tmp/lym-static/lym:/usr/local/bin/lym:ro -v "$PWD":/src:ro -w /src \
    buildpack-deps:bullseye-scm lym quarry toc internal/lymrelease/manifest.go
  ```

  It should print that file's table of contents; note the output on the pull request.
- The check of the signed commit against the built `lym`'s VCS stamp, `signRelease` in `tools/deploy/release.go`:
  with an installed `lym` stamped with another commit, or with none, the deploy should write no release and exit with an error.
- No macOS build was run for the branch that leaves the static link off there.
- No signed production deploy or install on a second machine was run.
- No test covers these:
  a probe the machine could not start counting as interrupted rather than refused,
  no permission bit but the owner's execute bit being taken from a plugin tar header,
  the size cap on a fetched release part,
  and the bounded wait of `replace-listener` for the listener's start lock.
- `internal/testcover.TestRunAlone/MemoryCapped` is flaky: it failed once in the integration run and passed on rerun.

## Merge danger

**Door:** two-way
**Blast radius:** deploy
