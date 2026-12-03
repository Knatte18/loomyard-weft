```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. For each function, branch and error path the diff adds or changes, I ran a concrete case and judged the result.

**Cases run**
- `openToEveryUser`, a sent distribution under umask 077. The root is 0755 from the old chmod, `sdk/` is 0700, `dotnet` is 0700 and `dotnet.dll` is 0600. Directories become 0755, `dotnet` 0755 because its owner may execute it, and `dotnet.dll` 0644. Correct.
- `openToEveryUser`, an empty distribution directory. The walk calls fn on the root alone and it gets 0755. Correct.
- `openToEveryUser`, a directory whose `ReadDir` fails. WalkDir calls fn(path, d, nil) before it reads the directory, so the chmod to 0755 runs first. The second call carries the read error and ends the walk. As root this is unreachable. Correct.
- `openToEveryUser`, an entry removed between the directory read and `entry.Info()`. `ErrNotExist` ends the walk. Nothing else removes entries in a toolchain directory while the walk runs: `storeToolchain` holds `toolchainStoring`, and `prepareInstallDirs` runs before the server serves. Correct.
- `openToEveryUser`, a symlink entry in a kept distribution, or a version entry that is itself a symlink. `entry.Info()` is Lstat data with permission bits 0777, so the walk picks 0755. `os.Chmod` then follows the link and, as root, changes the target's mode even when it lies outside the toolchain directory. A dangling link makes `Chmod` fail with ENOENT and the whole walk fails. A sent stream cannot carry a symlink: `unpackFiles` has refused them since `storeToolchain` was introduced (a2ca64192). So only a link placed by hand reaches this. **Finding 1.**
- `openToEveryUser`, a file with the setuid bit or with group-exec but no owner-exec. The setuid bit is dropped and the group-exec file gets 0644. `writeEntry` creates files with the header's `Perm()` alone, so a sent distribution carries neither. Correct.
- `storeToolchain`, new-version branch. It unpacks, checks the program, opens the distribution, takes the lock and renames it into place. If `openToEveryUser(dist)` fails, the function returns the error and the deferred cleanup removes staging, leaving nothing half-kept. Correct.
- `storeToolchain`, kept branch, success. It opens the target under `toolchainStoring`. A run using the same distribution at that moment only sees modes widen, and nothing removes the target outside the lock. The new distribution in staging is discarded. Correct.
- `storeToolchain`, kept branch, `openToEveryUser(target)` fails partway. Part of the copy is opened and the rest stays closed. `provision` refuses the run with "could not keep the … distribution … the caller sent; way forward: the next connection sends it again" (provision.go:441-444). That message names the wrong cause: the sent distribution was fine and the kept copy's chmod failed. Its way forward also does not lead anywhere: `toolchainVersions` still lists the version because its program is a regular file, so the hub reports it held and sends nothing. The next run then uses the half-closed copy. **Finding 2.**
- `prepareInstallDirs`, root mode with a kept 0700 copy of 8.0.100. `toolchainVersions` lists it because root can stat a closed program, `openToEveryUser` opens it, and a failure is warned about while the other versions and languages carry on. In non-root mode the function is skipped, and there the server's own uid runs the commands, so owner bits are enough. Correct.
- `prepareInstallDirs`, a version directory that holds no program. `toolchainVersions` skips it and it stays closed, which is harmless: `storeToolchain` replaces such a directory on the next send. Correct.

**Findings**
1. **LOW, design.** `internal/farmserve/provision.go:573-587`, `openToEveryUser`. The walk runs `os.Chmod` on symlink entries; Chmod follows the link, so the root server changes a file outside the distribution, and a dangling link fails the whole walk. Only a link placed by hand in the toolchain directory reaches this, since `unpackFiles` refuses symlinks (unpack.go:30-33, 54-56). The fix is to skip an entry whose `entry.Type()&fs.ModeSymlink != 0`. Evidence: provision.go:578-586, unpack.go:54.
2. **LOW, design.** `internal/farmserve/provision.go:556-558`, the kept branch of `storeToolchain`. When opening the kept copy fails, the error reaches `provision`'s refusal (provision.go:441-444), which says the sent distribution could not be kept and that the next connection sends it again. The hub sends nothing for a version the farm reports held (provision.go:592-609), so that way forward is false. The fix is to report the failure as one opening the kept copy, with a way forward that works, such as removing the version directory on the farm machine. Evidence: provision.go:441-444, 556-558, 592-609.

Tool calls: none; my inherited context held everything this lens needed. I created no throwaway repositories.
