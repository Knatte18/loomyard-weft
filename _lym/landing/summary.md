# The caller provisions the farm with its Go and a tier run's OS packages

A farm on a fresh base distro is now brought to the caller's exact Go version and the OS packages its tier runs need, with nothing installed by hand.
The caller sends its own Go distribution.
The farm installs the packages from its distro's own sources before it grants that caller a slot.

## What changes

**Protocol (`internal/farmwire`, protocol version 2 → 3).**
- `Hello` gains `go_versions`, `git_version`, `tmux_version` and `packages`:
  the Go versions the farm keeps, its `git --version` and `tmux -V` lines, and which of the caller's named packages it has installed.
- New frames:
  - `Provision` (caller → farm): the caller's `go env GOVERSION`, whether its distribution follows, and the packages it needs.
  - `GoData` / `GoEnd` (caller → farm): the distribution's tar stream and its end.
  - `ProvisionState` (farm → caller): ready, or down with the cause.
- `RunRequest` gains `go_version`.
- The frozen-message doc now allows fields appended to `Hello`.
  An older end ignores them, and no field is renamed or dropped.

**Farm server (`internal/farmserve`, new `provision.go`).**
- A connection grants no lease until the caller's Provision is met.
  Leases that arrive earlier wait and are queued in arrival order.
  If the Provision fails, every lease on that connection is refused with the cause.
- **Go distribution.** A sent distribution is spooled and unpacked in a `.incoming-*` staging directory under the Go directory, then renamed to its version.
  - The stream may carry only regular files and directories, and must hold `bin/go`.
  - A version that is no Go release (`go1.N[.M][rcN|betaN]`) is refused.
  - A server start removes staging directories an earlier server left.
- **Packages.** The farm installs every named package that the dpkg status doesn't list as installed.
  It also installs `git` or `tmux` when its version line fails `toolfloor`'s floor, and is down if the line still fails afterwards.
  - Package names must match `[a-z0-9][a-z0-9+.-]*`.
  - The install runs `apt-get update`, then `apt-get -o DPkg::Lock::Timeout=300 install -y --no-install-recommends <packages>`, both with `DEBIAN_FRONTEND=noninteractive`.
  - An update whose output names a held lock runs again every 5 s (`AptRetryPeriod`), within 300 s (`AptLockBound`).
  - One install runs at a time, under the server's context, so a dropped connection doesn't kill dpkg mid-install.
- **Runs.** The runner takes `go` from `<Go dir>/<go_version>/bin`, or from `PATH` when the request names no version.
  A run whose version the farm lacks is refused with the way forward.
- **Runner wiring.** The runner mode takes `-go-dir`, and the commands mode takes the Go directory as a second argument.
- **New `Options` fields:** `GoDir`, `DpkgStatus`, `AptGet` and `ToolLines`.
  In `lymfarm`, `-test-root` sets the Go directory, and the new `-test-apt-get` and `-test-dpkg-status` flags set the next two.

**Listener (`internal/farmlisten`).**
- Once a farm of the same protocol version is held, the listener sends a Provision.
  If the farm's Hello lacks the caller's exact Go version, it then streams its `GOROOT` with every symlink resolved, so each link's target content travels under the link's name.
  A link that leads back into an enclosing directory is refused.
  A send that fails partway closes the connection without an end frame.
- The farm's `ProvisionState` is recorded on the held farm (`provisioned`, `down`).
  A down farm gets no lease, and `DownReason` names its cause.
- Each relayed run is stamped with the listener's Go version.

**Wiring and config.**
- `lym gate farm listen` reads `go env GOVERSION GOROOT` once at start.
  If that fails, it logs a warning and the farm's runs use the farm's own `go`.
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
  - contract tests that run the dpkg reader on the host's own status file, and compare a real unprivileged `apt-get update` and `apt-get -s install` of a package the sources lack, both against a `file:` source, with their recordings.
- **Recordings:**
  - `internal/farmserve/testdata/apt-get/` holds the update, held-update, held-install and install answers, recorded as root in Septim's WSL2 (Ubuntu 26.04.1, apt 3.2.1) on 2026-12-01.
    It also holds `simulate-missing`, recorded on the same machine later that day.
    `SOURCES.md` holds the recording commands.
  - `testdata/dpkg/neve-status` is Neve's dpkg status, cut to four stanzas so it lacks `jq`.

## Design decisions

- **The caller sends Go, never other binaries.** A Go distribution's binaries are statically linked and run on the farm once its links are resolved.
  The caller's gcc, git and tmux are built against its own distro release, so the farm installs those from its own sources.
- **Hello's packages refer to the last Provision.** The farm speaks first, so a Hello can only report on the packages the caller named on an earlier connection; a fresh server reports none.
  Provisioning itself reads the dpkg status fresh, so this field is informational.
- **The default package list is this repository's.** A hub with other needs sets `gate.farm.packages` in its hub file.
- **The tier0 server test fixes the tool lines.** It sets `ToolLines` to report no git or tmux, so no tier0 test spawns either.
  The real lines are read in tier1 through the built server.
- **A changed package list needs a listener restart.** Editing `gate.farm.packages` does not drain the listener, which hands each farm the list it was started with.

## To check by hand

- The `apt-get -s install` contract, in `TestAptGetContract` in `internal/farmserve/apt_integration_linux_test.go`:
  check that it compares the exit code and the error line naming the package with the `simulate-missing` recording.
- No test compares the install or held-lock recordings with a real `apt-get`, since both need root.
  Compare them in a trial on Septim.
- Provisioning a real fresh distro as root has not been run:
  pair a farm that lacks `jq` and the caller's Go version, and check that both arrive before the first run is granted.

## Merge danger

**Door:** one-way
**Blast radius:** farm

A farm and a listener must both speak protocol 3, so a farm paired before this change is given no run.
After landing, a farm needs a fresh `lym gate farm pair`, and so does reverting this change.
Packages the farm installs and Go distributions it keeps under `/var/lib/lymfarm-go` stay on the farm machine after a revert.
