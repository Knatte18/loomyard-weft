# Card 5 — open-beneath

**Create:**
- `plan:internal/areaengine#OpenBeneath` -> `func OpenBeneath(root, rel string, flags int, mode uint32) (*os.File, error)`
- `plan:internal/areaengine#DialBeneath` -> `func DialBeneath(root, rel string) (*net.UnixConn, error)`
- `plan:internal/areaengine#ChdirBeneath` -> `func ChdirBeneath(root, rel string) error`
- `plan:internal/areaengine_test#TestOpenBeneath` -> `func TestOpenBeneath(t *testing.T)`

**Extends:**
- `internal/areaengine/doc.go`

**Intent:** D3's symlink rule as the one way a host-side process opens a path under the hub root, the area root or an area hub's creel socket directory.

`OpenBeneath` opens a directory descriptor on `root` itself (`O_PATH|O_DIRECTORY|O_NOFOLLOW`), then `openat2` on `rel` with `RESOLVE_NO_SYMLINKS|RESOLVE_BENEATH` and the given flags and mode.
A link anywhere on the path, or a `rel` leaving the root, fails with the kernel's error, wrapped naming the root and the relative path.
`DialBeneath` opens the socket's path that way with `O_PATH` and connects to `/proc/self/fd/<n>`, so a link planted at the socket's path or above it reaches nothing.
`ChdirBeneath` opens the directory that way and `fchdir`s to it.
Off Linux all three refuse with `errors.ErrUnsupported`.
The supervisor (card 11), `lym area stop` (card 13), the attach client (card 16) and the relay's forwarding read (card 22) use only these to touch a path under those roots.

`TestOpenBeneath`, tier0, under 0.2 seconds added to one `tier0` run, over a temp directory (D3's criterion of a planted link, at the lowest tier that fits):
a regular file under the root opens; a link to a file outside the root, at the leaf and as an intermediate directory, fails and the outside file is unchanged; `../x` fails;
a unix socket a test listener binds under the root accepts `DialBeneath`, and a link to it fails;
`ChdirBeneath` into a linked directory fails and the working directory is unchanged (the subtest that changes directory restores it and is not parallel, since the working directory is process-global).

**ImpactSummary:** Three new Linux helpers in areaengine with no caller yet.
