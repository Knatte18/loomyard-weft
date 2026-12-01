# The caller provisions the farm with its Go and a tier run's OS packages

A farm on a fresh base distro now reaches the caller's exact Go version and the OS packages its tier runs need, with nothing installed by hand.
The caller sends its own Go distribution. The farm installs the packages from its distro's own sources before it grants any slot.

## What changes

**Protocol (`internal/farmwire`, protocol version 2 → 3).**
- `Hello` gains `go_versions`, `git_version`, `tmux_version` and `packages`. The farm's Hello now reports the Go versions it keeps, its `git --version` and `tmux -V` lines, and which of the caller's named packages it has installed.
- New frames:
  - `Provision` (caller → farm): the caller's `go env GOVERSION`, whether its distribution follows, and the packages it needs.
  - `GoData` / `GoEnd` (caller → farm): the distribution's tar stream and its end.
  - `ProvisionState` (farm → caller): ready, or down with the cause.
- `RunRequest` gains `go_version`.
- The frozen-message doc now allows fields appended to `Hello`. An older end ignores them, and no field is renamed or dropped.

**Farm server (`internal/farmserve`, new `provision.go`).**
- A connection grants no lease until the caller's Provision is met. Leases that arrive earlier wait. If the Provision fails, every lease on that connection is refused with the cause.
- **Go distribution.** A sent distribution is spooled and unpacked in a `.incoming-*` staging directory under the Go directory, then renamed to its version.
  - The stream may carry only regular files and directories.
  - A version that is no Go release (`go1.N[.M][rcN|betaN]`) is refused.
- **Packages.** The farm installs every named package that the dpkg status doesn't list as installed. It also installs `git` or `tmux` when its version line fails `toolfloor`'s floor.
  - Package names must match `[a-z0-9][a-z0-9+.-]*`.
  - The install runs `apt-get update`, then `apt-get -o DPkg::Lock::Timeout=300 install -y --no-install-recommends <packages>`, both with `DEBIAN_FRONTEND=noninteractive`.
  - An update whose output names a held lock runs again every 5 s (`AptRetryPeriod`), within 300 s (`AptLockBound`).
  - One install runs at a time, under the server's context, so a dropped connection doesn't kill dpkg mid-install.
- **Runs.** The runner takes `go` from `<Go dir>/<go_version>/bin`, or from `PATH` when the request names no version. A run whose version the farm lacks is refused with the way forward.
- **Runner wiring.** The runner mode takes `-go-dir`, and the commands mode takes the Go directory as a second argument.
- **New `Options` fields:** `GoDir`, `DpkgStatus`, `AptGet` and `ToolLines`. `lymfarm` exposes the first three as test flags: `-test-root` sets the Go directory, plus `-test-apt-get` and `-test-dpkg-status`.

**Listener (`internal/farmlisten`).**
- Once a farm is held, the listener sends a Provision. If the farm's Hello lacks the caller's exact Go version, it then streams its `GOROOT` with every symlink resolved, so each link's target content travels under the link's name. A link that leads back into an enclosing directory is refused.
- The farm's `ProvisionState` is recorded on the held farm (`provisioned`, `down`). A down farm gets no lease, and `DownReason` names its cause.
- Each relayed run is stamped with the listener's Go version.

**Wiring and config.**
- `lym gate farm listen` reads `go env GOVERSION GOROOT` once at start.
- New guard key `gate.farm.packages`, defaulting to `[gcc, git, tmux, jq]`.
- `gitexec.VersionLine` exposes the `git --version` line, and `lymdirs.FarmGoIncomingPattern` names the staging pattern.

## Tests

- **tier0:**
  - the install rule over Hello values: missing packages, git/tmux floors, unparsed lines;
  - the package-name and Go-version bounds, including an install that refuses a bad name before it runs anything;
  - the rendered `apt-get` argv and environment, and the two constants;
  - the held-lock and cause readers over every recorded `apt-get` answer;
  - the dpkg status reader over its recording;
  - when the caller sends its Go;
  - the GOROOT stream with links resolved, and the refused loop.
- **tier1:**
  - the installer's held-lock retry, the bound, and a failed install, against a stand-in that answers the `apt-get` recordings;
  - a built farm server that installs the missing `jq` through that stand-in before the first grant, or is marked down and refuses the lease when the install finds the lock held;
  - a built farm server that receives a GOROOT whose `src` is a relative link outside it, keeps it as a directory, and whose next run uses its `go`;
  - contract tests that hold the dpkg reader and a real unprivileged `apt-get update` against a `file:` source to their recordings on the host.
- **Recordings:**
  - `internal/farmserve/testdata/apt-get/` holds the update, held-update, held-install and install answers, recorded as root in Septim's WSL2 (Ubuntu 26.04.1, apt 3.2.1) on 2026-12-01. `SOURCES.md` holds the recording script.
  - `testdata/dpkg/neve-status` is Neve's dpkg status, cut to four stanzas so it lacks `jq`.

## Design decisions

- **Hello's packages refer to the last Provision.** The farm speaks first, so a Hello can only report on the packages the caller named on an earlier connection; a fresh server reports none. Provisioning itself reads the dpkg status fresh, so this field is informational.
- **The default package list is loomyard's.** `gate.farm.packages` defaults to loomyard's set. A hub with other needs sets the key in its hub file.
- **No `apt-get -s install` contract.** The acceptance text also asked for a contract on `apt-get -s install` of a package the sources lack, compared with "that answer's recording". No such answer was recorded: the held-install answer fails on the lock, not on a missing package. That part is left out rather than compared against a recording made by hand.
- **The tier0 server test fixes the tool lines.** It sets `ToolLines` to report no git or tmux, so no tier0 test spawns either. The real lines are read in tier1 through the built server.
- **A changed package list waits for the next connection.** Editing `gate.farm.packages` does not drain the listener; the new list goes out when the farm next connects.

## Merge danger

**Door:** one-way
**Blast radius:** farm

The protocol bump means a farm and a listener must run the same build. After landing, a farm needs a fresh `lym gate farm pair`, and so does reverting this change.
Packages the farm installs and Go distributions it keeps under `/var/lib/lymfarm-go` stay on the farm machine after a revert.
