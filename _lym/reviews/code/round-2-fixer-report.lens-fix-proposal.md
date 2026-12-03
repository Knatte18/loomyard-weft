```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposal for F1 (refuse when the hub's NuGet folder lacks a package, keep the fallback otherwise), as carried out.

**1. MEDIUM: the refusal's only way forward cannot clear some packages the refusal can now name**
- **Changed text:** `internal/gatecli/farmattempt.go`, the new `errors.Is(err, farmlisten.ErrPackagesLacking)` branch, and the `docs/gate-farm.md` text "fails the gate call with a refusal that names it, until `dotnet restore` fetches it there".
- **Summary:** the refused set is wider than the set `dotnet restore` can fetch, and the message names no other way out.
- **Orphaned restore output:** `worktreePackages` (`internal/farmlisten/dependencies.go`, the `assetsFileName` case) reads every `obj/project.assets.json` the walk finds, whether or not a project file still sits beside that `obj`. A deleted or renamed project leaves its untracked `obj/` behind. If the global packages folder was since cleared, or `NUGET_PACKAGES` moved, `dotnet restore` never restores the orphan's packages. Every farm-placed call is then refused.
- **Fallback folders:** a package that restore resolves from a NuGet `fallbackPackageFolders` entry is named in lock and assets files but is not copied into the global packages folder. `packageArchive` looks only in the folder `dotnet nuget locals global-packages --list` names, and a grep of `internal` for `fallbackPackageFolders` and `packageFolders` finds nothing. `dotnet restore` succeeds and the next call is refused again. This rests on NuGet's fallback-folder behaviour, which I did not run here.
- **Before the fix:** both cases ran the tier on the hub and could pass. Now they halt the call, in `auto` placement too.
- **Smallest remedy:** the refusal in `farmattempt.go` should also name `--host local` as a way past it, and the doc sentence should say the same. This keeps the required refusal.

**2. LOW: "run `dotnet restore` in the worktree" is now the exit from a hard stop, and it may not run as written**
- **Changed text:** the same refusal, which reuses `packageArchive`'s way forward.
- **Summary:** `worktreePackages` collects lock files from the whole worktree, but a bare `dotnet restore` at the worktree root covers only the one project or solution there.
- **Concrete case:** in the change's own fixture the projects sit under `dotnet/` with no project or solution file there or at the root, so a bare restore at the root fails with MSB1003. A tracked `packages.lock.json` of a project outside the root solution stays unrestored the same way, and the tier is refused for a package it may never build.
- **Remedy:** the `--host local` addition from finding 1 covers this. Naming the project to restore would be a further improvement.

I found nothing wrong with the rest of the proposal:
- The budget re-run asks for no missing packages (`followUpLease`), so it cannot refuse.
- A Go module failure never wraps `ErrPackagesLacking`.
- A refusal goes through the same `report` path as the existing counter refusal.

Tool calls:
1. Read `internal/farmwire/dependency.go` (lines 90–240) and grepped `internal` for fallback-folder handling; my context lacked how a package is judged present.

I created no throwaway repository.
