```yaml
lens: code-affected-set
outcome: reported
```

Task: review only what the diff forces outside the lines it touches (lens code-affected-set).

**List: per change, the affected set**

1. **Deploy order: gate first, then plugins, install and sign**
   - Covered: `tools/deploy/doc.go`, `docs/gate-farm.md:335-342` and `:401-409`, `docs/overview.md:1300-1306`, `pattern/PATTERN-test-speed.md:72` and `:101-102`.
   - Not covered (finding 2):
     - `pattern/PATTERN-test-speed.md:17`
     - `docs/benchmarks/running-tests.md:42`
     - `internal/gateslot/template.yaml:39`
     - `internal/gateslot/tiers.go:202-203`
     - `internal/gateslot/keynames.go:145`
     - `internal/gateslot/doc.go:212`
     - `internal/farmlive/doc.go:7`
   - `update-plugins.sh`, `docs/getting-started.md` and `docs/sandbox-howto.md` name no order, so they stay right.
2. **Deploy lock held only from the install**
   - Covered: `internal/lymdirs/dirs.go:307`, `pattern/PATTERN-lym-files.md:95-96`, `internal/gatecli/farmdoc.go:246`, `docs/gate-farm.md:405-406`.
   - Not covered (finding 3): the "no production deploy is running" text at `internal/gatecli/farmchoice.go:562`, and `internal/netstate/netstate.go:40`.
   - `lymnet/farmcore/route.go:65-66` is also stale, but the board entry says to leave that package alone, so it is no finding.
3. **The release gate runs on the installed `lym`, and the pass signs another build's release**
   - Covered: `docs/gate-farm.md:401-404`.
   - Not covered (finding 4): `internal/gatecli/farmdoc.go:243-245` and `internal/gatecli/farmchoice.go:160-161`.
4. **A moved `HEAD` now installs nothing and still exits 0**
   - Batten's Land row (`internal/battenshed/land.go:339-363`) reads only the exit code. When a landing moved `HEAD`, that landing's own deploy follows, so it is covered.
   - Adopt (`internal/adoptcli/deploy.go:62-69`) is not covered (finding 1).
5. **Signatures: `syncPlugins`, `readHubFarms`, `writeRelease`, `releaseInput.head`, `errCheckoutMoved`**
   - Every caller is inside `tools/deploy` and is updated. Covered.
6. **Deleted `releasesource_test.go` and the moved-HEAD rows**
   - The commit, plugin reference and tracked-files-only assertions are held by `checkReleased`. The moved-HEAD outcome is held by the flow test's second step. Covered.
7. **New use of `lymtemp` in `tools/deploy`**
   - It follows PATTERN-lym-files' temp rule. Covered.
8. **Stencils, specs and plugins**
   - A search found no text about the release gate or the production deploy.
9. **Declared PATTERN changes and `Pattern-Departure` trailers**
   - There are none. The two background edits match the new behaviour, and neither commit message contradicts the diff.

**Findings**

1. **MEDIUM, design. `tools/deploy/signeddeploy.go:71-73` (`run`, the `errCheckoutMoved` branch)**
   - Summary: a moved `HEAD` now exits 0 with the old `lym` still installed, and adopt takes that exit as a completed deploy.
   - Evidence:
     - `internal/adoptcli/deploy.go:62-69` treats any zero exit as success and returns a `deployOutcome` naming the prime's head as deployed.
     - `internal/adoptcli/deploy.go:46` gives the reason for the step: "a run let go under the old lym fails on code that lym does not know".
     - `internal/adoptcli/foreground.go:167-177` then goes on to the workspace and check steps.
     - Before the diff, the same case had already installed the new `lym`.
   - Limit: it needs `HEAD` to move in the prime while adopt's deploy runs. The board entry sets the message but not the exit code, and the change description states exit 0 as a decision.
   - Fix: either have the moved case exit non-zero, or have adopt read the installed build again after a zero exit and stop when it is still behind.

2. **LOW, consistency. `pattern/PATTERN-test-speed.md:17` and the other texts listed under change 1**
   - Summary: these still say the deploy runs the gate "before it signs a release", and some add only that a failure signs none. They omit that the gate now precedes the install and that a failure also refuses the install.
   - Evidence: the diff corrects lines 72 and 101 of `PATTERN-test-speed.md` but leaves line 17 of the same file. `internal/gateslot/tiers.go:203` says "A failed call refuses the release." `internal/gateslot/template.yaml:39` says "signs none when the call fails".
   - The old sentences are incomplete rather than false. The board entry asks to update the texts that describe the order.

3. **LOW, consistency. `internal/gatecli/farmchoice.go:562`**
   - Summary: a farm call can now fail saying "no production deploy is running on this machine" while a deploy is running its release gate.
   - Evidence:
     - The text is chosen by `refusal.deploying`, which `internal/gatecli/farmleaser.go:112` reads from the deploy lock.
     - `signeddeploy.go:84` takes that lock only after the gate has passed.
     - The case needs an installed `lym` with no signed release, as after an earlier red gate under the old order.
     - `internal/netstate/netstate.go:40` likewise still calls it the lock "that a running production deploy holds".
   - Fix: word both by what the lock now says, that no deploy is installing and signing.

4. **LOW, consistency. `internal/gatecli/farmdoc.go:243-245`**
   - Summary: the text says the release the peers lack is that of this machine's own `lym`, "which a deploy signs once the call passes". The deploy now signs the newly built `lym`, not the installed one the peers were refusing.
   - Evidence: the diff edits the next line, 246, and leaves these. `signeddeploy.go:95-108` installs the new build before signing it. `docs/gate-farm.md:402-404` already has the corrected wording. The printed cause at `internal/gatecli/farmchoice.go:160-161` makes the same claim.

**Tool calls (2 of 6)**
- Searched for deploy-lock and deploy-order texts in the repository and the deployed stencils and specs, and read `beamsetting.go:134-150` and `DeployTimeout`. My context had no search of stencils, specs or plugins, and none for lock wording.
- Listed the deploy lines in the main docs and in the adopt, batten and landing package docs. My context lacked adopt's own statement of what a successful deploy means.

I created no throwaway repository.
