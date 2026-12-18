# Drive report for run `peer-service-pairing`

- Written: 2026-12-18T18:13:21Z
- Position: history length 35, progress "blocked at Code-Burler-Fix"
- Reason: Code-Burler-Fix round 1's gate stopped on a failure that no fix or review round mends: The verify command's only failures are test packages over their time budget or their cost baseline: github.com/Knatte18/loomyard/internal/farmlive; the change under test edits the test or fixture files of github.com/Knatte18/loomyard/internal/farmlive; tier1 github.com/Knatte18/loomyard/internal/farmlive rose past its cost baseline on neve: sleep seconds 64, 8.5 past the 55.5 a baseline of 37 allows. No rerun or fixer mends it, so the run stops here; way forward: send the run back to cut each named package's tests to a few broad ones under PATTERN-test-speed, or, for a cost the change must raise, to state it with "lym gate baseline raise <package> --reason <why>", then resume it; each package's budget finding line in the output names what rose; full log: /home/knatte/Code/loomyard-LYMHUB/peer-service-pairing/.lym/verify/verify-16.log; the accepted review is kept, so a resume with "lym loom resume" once that is settled hands the finished fix to judgment
- Friction directory: /home/knatte/Code/loomyard-LYMHUB/peer-service-pairing/_lym/loom/friction
- Repair directory: /home/knatte/Code/loomyard-LYMHUB/peer-service-pairing/_lym/shed/peer-service-pairing/drive-reports

## Rules applied

- the on-disk build changed since the last step: hand over to a fresh driver
- handing the run over to a fresh driver of the on-disk build b4513d4a4682

## Attempts


## Messages to the parent

