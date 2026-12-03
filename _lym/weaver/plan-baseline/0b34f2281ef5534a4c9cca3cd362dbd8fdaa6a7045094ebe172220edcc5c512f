# Card 1 — lymtemp-area-root

**Create:**
- `plan:internal/lymtemp#AreaRootPath` -> `func AreaRootPath(tempDir string, uid int, hubPath string) string`
- `plan:internal/lymtemp#OpenAreaRoot` -> `func OpenAreaRoot(hubPath string) (*Root, error)`
- `plan:internal/lymtemp#Root.NewRun` -> `func (r *Root) NewRun() (dir string, err error)`

**Edit:**
- `internal/lymtemp#resolveRootPath`
- `internal/lymtemp#TestResolveRootPath`
- `internal/lymtemp#TestOpenRoot`

**Extends:**
- `internal/lymtemp/doc.go`
- `//pattern/PATTERN-lym-files.md`

**Intent:** Give `internal/lymtemp` the per-hub area root of D6, beside the lym root `lym-<uid>`.

`AreaRootPath` answers `<tempDir>/lyma-<uid>-<8 hex>`, the 8 hex being the first four bytes of the SHA-256 of the cleaned absolute hub path, hex-encoded.
It uses `crypto/sha256` and `encoding/hex` from the standard library, so the package stays a leaf over the standard library and `internal/lock` (`TestLeafInvariant_AllowlistOnly` keeps holding).
The prefix `lyma-` is one named constant.
`OpenAreaRoot` opens the area root of `hubPath` under `os.TempDir()` as `openRoot` does: created 0700 when absent, then refused by `checkRoot` unless it is a real directory, mode exactly 0700 and owned by the user.
A refused root is an error naming the path and the way forward: remove the directory, or give it to the user with mode 0700, then run `lym area start` again; the start fails on it (card 12).
`Root.NewRun` makes a run directory under `r` with the same name, mode and lock as `newRun`, and holds its lock for the process's life, so the root's sweep never takes it while the process lives.
The supervisor process (`lym area supervise`, cards 11 and 12) calls it on `OpenAreaRoot`'s root, and that directory is the run directory D6 points `TMPDIR` and `GOTMPDIR` at.

`resolveRootPath` also takes an area root as the root: when `tempDir`'s base carries the run prefix and its parent's base opens with `lyma-<uid>-`, it answers that parent.
So lym inside an area, whose `TMPDIR` the supervisor points at a run directory under the area root (D6), takes the area root as its temp root and makes its own run directories there,
and `ProcessRoot` inside an area answers the area root.
A run directory under another user's area root never matches, since the uid is part of the prefix.

Tests, all tier0, adding under 0.05 seconds to one `tier0` run:
`TestResolveRootPath` gains rows for a run directory under an area root of this uid (answers the area root) and of another uid (answers `<tempDir>/lym-<uid>`), and for `AreaRootPath` of two hub paths (distinct, each `lyma-<uid>-` plus 8 hex).
`TestOpenRoot` gains a row that a fresh area root is created 0700 at `AreaRootPath`'s path, and a row that `NewRun` on an area root makes a 0700 run directory directly under it that the root's `Sweep` leaves in place while the process lives.
`OpenAreaRoot` reaches the same `openRoot` and `checkRoot` whose link, mode and owner checks the existing rows pin, so D6's criterion on a refused root needs no row of its own.

The package doc gains the area root: its name, its checks, and that a run directory under it takes it as the root.
`PATTERN-lym-files`' Temp root background gains, per D17: the per-hub area root `lyma-<uid>-<h>` beside `lym-<uid>`, with the same creation and owner checks, and a run directory under it taken as the root's.
Its creel socket sentence already reads `creel/<shortname>-<h>/creel.sock` from the creel part and stays.

**ImpactSummary:** Adds two exported lymtemp functions and one exported `Root` method, and widens one unexported resolver; ProcessRoot's callers see a change only inside an area, which nothing creates until card 11.
