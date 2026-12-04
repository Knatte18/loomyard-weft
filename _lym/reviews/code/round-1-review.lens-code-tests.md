```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each critical behaviour the diff adds or fixes, I looked for the test that pins it, and I checked whether the diff adds narrow tests one broad test could hold.

**Per critical behaviour, the test that pins it**

1. **A toolchain the farm keeps with modes umask 077 closed fails a run whose commands drop to a separate run user.** This is the fault the entry asks a test for.
   - The pinning test is `TestFarmRunOfADotnetFixtureOnARootModeFarmUnderUmask077PassesItsTests` (`internal/gatecli/farmdotnetrootmode_integration_linux_test.go:65-81`).
   - It skips under any hard core limit below 1. Every gate tier sets that limit, so no gate run executes it until the prelude change lands.
   - The parent's added decision accepts this skip, so it is no finding.
   - The change description says the root-mode steps after the core limit have never run inside a user namespace (`_lym/landing/summary.md`, Design decisions). So the test has never been seen passing or failing on this path. That is the handler's call under correctness and the "To check by hand" item, not a test-economy finding.
2. **farmserve's run user name, home and shell, and its dpkg status path, keep their values after moving to `lymdirs`.**
   - Not critical: the values are copied unchanged and the compiler checks every reference. Still, the dpkg path is exercised by `TestReadInstalledPackagesContract` (`internal/farmserve/provision_integration_linux_test.go:82-97`), and the run user name by the root-mode test through the passwd copy.
3. **`StartRootFarm` cleanup: process group killed, maps written, waiting script exits on a failed map.**
   - This is test-kit behaviour. A break leaves a stray test process; it loses no data and corrupts no record or run state. Not critical, so a missing test is no finding.
4. **The `readSubordinateRange` and `writeRunUserPasswd` helpers.**
   - Test-kit helpers, not critical. The root-mode test reaches them at the public surface whenever it runs.

**Narrow tests the diff adds**

- The new root-mode test repeats the body of `TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests` (`internal/gatecli/farmdotnetumask_integration_linux_test.go:20-35`) except for its farm start and its skip. As a rule they could be one table test with a row per farm start.
- But the parent's decision says "the old non-root umask test stays as it is". Merging them would change that test, so the decision licenses keeping both. No finding.

**Loosened checks**

- The umask test loses only doc-comment sentences. Every assertion is unchanged. No finding.

**Findings**

None.

Tool calls:
1. Ran `ulimit -Hc` and checked `/etc/subuid`, `/etc/subgid`, `newuidmap` and `newgidmap` on this host, to see whether the root-mode test could run at all here. My context held no host facts. The result: this shell's hard limit is unlimited, the user has one subuid and one subgid range, and both programs are installed. Gate tiers set the limit to 0, so the test still skips under `lym gate test`.

No throwaway repositories were created.
