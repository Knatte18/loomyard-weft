---
round: 1
focus:
  - "internal/farmlisten/dependencies.go `minimumVersion`: does it return the lowest version for every range form NuGet writes in an assets file's target dependencies, such as `[1.0.0, )`, `[1.0.0]`, `(, 2.0.0]`, a prerelease, and a bare version? Does a trailing `]` or a stray space ever leave a malformed version?"
  - "internal/farmlisten/dependencies.go `worktreePackages`: the new loop adds the dependencies of every target library, project-type libraries included. Does that over-send versions a restore never reads, or miss a case the NU1301 failure needs, such as a dependency of a package the assets file lists only under a download dependency?"
  - "The change against the board entry's Goal: it asks for the package set to cover every project the tier builds, test projects included, and a tier2 `--host farm` run on lym-csharp that restores offline and passes. Does the diff reach the cause the entry names, and is anything the entry asks for left unmade?"
  - "The commit's `Root-Cause:` trailer: does it name the defect the diff removes, and does the commit message's claim about restores with no lock file hold against the code, given that lock-file paths are read separately?"
  - "internal/farmlisten/dependencies_test.go: does the extended case pin the new behaviour, and does it hold only what one broad test should, with no tautological expected values and no widened assertion at the base?"
  - "The doc comments in dependencies.go and doc.go: do they describe the new behaviour accurately and follow the package's comment conventions?"
---

Seed focus drawn from the diff of one commit over three files in `internal/farmlisten`.
