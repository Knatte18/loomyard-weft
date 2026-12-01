# Fixing code round 1 of farm-tier-run

A full gate over the changed packages failed twice on `TestFarmRunMatchesLocal/PrebuiltCarriesTheCallersIdentity`, which passes alone.
Finding the cause took several full runs and temporary diagnostics, and it is still only inferred: see the fixer-report's open observation.

Red-checking the memory guard and watchdog rows by turning the guards off left their `.test` shell copies running, one of them spinning a core.
They had to be killed by pid; the rows now kill what they leave.
