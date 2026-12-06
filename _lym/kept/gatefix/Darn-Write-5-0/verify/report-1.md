The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/python-farm/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/langtable.TestShipped_RowsKeepTheGateFactsOfEachLanguage/python:
internal/langtable/langtable_test.go:47: Shipped().Lookup("python").Gate mismatch (-want +got):
langtable.Gate{
... // 4 identical fields
RedFirst:            s"python-checkout",
RedFirstSharedBuild: false,
- 	FarmLanguage:        "",
+ 	FarmLanguage:        "python",
BuildCache:          s"none",
Extras:              s"none",
Narrowing:           nil,
}

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
