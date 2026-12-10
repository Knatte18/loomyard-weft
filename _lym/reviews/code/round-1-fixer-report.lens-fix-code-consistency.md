```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix set agrees with the code, tests and docs around it (fix-code-consistency lens).

**Unchecked list:** F7 (deferred, no change to check). I reran the set searches for F1, F2, F3, F4, F6, F10, F11 and F12. F5, F8 and F9 don't rest on a set.

**Findings:**

1. **MEDIUM — F4's twin in the landing re-check still names `lym adopt <root-driven beam>`.**
   - Concerns `internal/loomcli/pawlwiring.go`, in `pawlRecheck` and `pawlRecheckLines`, which the F5/F6 commit touched.
   - `pawlRecheck` drops the subject: `beamOwner, _, err := ownerOfSubject(location, slug)`.
   - `pawlRecheckLines` then words the owner line with the slug: "the beam %s is owned by %s … run `lym adopt %s` to take it", passing `slug`.
   - A root-driven beam reads the prime owner through `Effective`. When another machine owns the prime, the Beam-Await re-check tells the operator to adopt the beam itself. That makes the beam self-driven, which is the defect F4 fixed in `AdoptSubject` but left in place here.
   - Fix: pass the subject that `ownerOfSubject` returns, which `AdoptSubject` now resolves to `root` or the beam above, into the beam-owner line.

2. **LOW — F11's twins in the `lym beam start` help and package doc are still stale.**
   - `internal/beamcli/cli.go:345` says "With --all it acts on the prime and on every local beam this machine owns."
   - `internal/beamcli/cli.go:395` has the flag help "start the prime and every local beam this machine owns".
   - `internal/beamcli/doc.go:216` says "`--all` names the prime and every local beam this machine owns."
   - `docs/overview.md:959` now says "every self-driven beam this machine owns", so the help disagrees with the overview.

3. **LOW — F12's twin in the decision verb's help still names "the beam's own orch".**
   - `internal/loomcli/decisioncmd.go:26` says "…in the beam's project record; the beam's own orch runs…".
   - The changed `runlock.go:144` and `docs/overview.md:951` now say "the orch that drives the beam".
   - Related wording in the same family: `internal/loomcli/doc.go:56` and `docs/overview.md:1524` say a decision notice reaches "the beam's own orch and the orchs above it", and a root-driven beam has no orch of its own.

Checked and consistent:
- F6: every `lym beam start` notice in pawlengine now goes through `StartCommand` (`beamawait.go:457` is generic prose). All three `Deps` fixtures and both wire-seam lists carry the new seam, and `requirePawl` lists it.
- F1/F2: the remaining battencli `ParentOf` sites (`notices.go:74`, `dobbyparents.go:50`) walk to the nearest live orch or already offer `DriverOf`, so they aren't twins.
- F10: `docs/overview.md:929` makes no `--all` claim.

Throwaway repositories: none created.

Tool calls beyond context:
- Grepped the `lym beam start`, "beam's own orch" and `--all` wording across `internal`, `docs` and `README`. My context held only the sites the review named, not the whole set.
- Grepped pawlengine `beam start` text, every non-test `hubgeom.ParentOf` call, and tests naming `StartCommand` or `lym beam start root`. This reran the F1/F2/F3/F6 set searches.
- Read `battencli/dobbyparents.go:30-75` and `notices.go:60-85`. I needed to judge whether those two `ParentOf` sites are F1/F2 twins, and neither file was in context.
