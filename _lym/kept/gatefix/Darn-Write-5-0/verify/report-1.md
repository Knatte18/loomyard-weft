The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/lym-dir-outside-anchor/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/testkit/envkit.TestSeamMarkers_ReflectiveTestsAreMarked/RealTree_EveryReflectiveTestIsMarked:
internal/testkit/envkit/envkit_test.go:532: internal/battencli/wire_seams_test.go: TestWire_EverySeamFilled reaches envkit.NilSeams but its //lym:seam markers miss internal/shellguard#StrayLymDirs; way forward: add a `//lym:seam <unit>#<Type>` line for each struct it reflects over
internal/testkit/envkit/envkit_test.go:532: internal/loomcli/wiring_beam_test.go: TestWire_BeamRecipe reaches envkit.NilSeams but its //lym:seam markers miss internal/shellguard#StrayLymDirs; way forward: add a `//lym:seam <unit>#<Type>` line for each struct it reflects over
internal/testkit/envkit/envkit_test.go:532: internal/loomcli/wiring_darn_test.go: TestWire_DarnRecipe reaches envkit.NilSeams but its //lym:seam markers miss internal/shellguard#StrayLymDirs; way forward: add a `//lym:seam <unit>#<Type>` line for each struct it reflects over
internal/testkit/envkit/envkit_test.go:532: internal/loomcli/wiring_seams_test.go: TestWire_EverySeamFilled reaches envkit.NilSeams but its //lym:seam markers miss internal/shellguard#StrayLymDirs; way forward: add a `//lym:seam <unit>#<Type>` line for each struct it reflects over
internal/testkit/envkit/envkit_test.go:532: internal/testkit/envkit/envkit_test.go: TestFullEnv_FillsEverySeam reaches envkit.NilSeams but its //lym:seam markers miss internal/shellguard#StrayLymDirs; way forward: add a `//lym:seam <unit>#<Type>` line for each struct it reflects over
internal/testkit/envkit/envkit_test.go:532: internal/testkit/envkit/envkit_test.go: TestNilSeams_ReportsExactPaths reaches envkit.NilSeams but its //lym:seam markers miss internal/shellguard#StrayLymDirs; way forward: add a `//lym:seam <unit>#<Type>` line for each struct it reflects over
internal/testkit/envkit/envkit_test.go:532: internal/testkit/envkit/envkit_test.go: TestNilSeams_SkipsNilLegalPaths reaches envkit.NilSeams but its //lym:seam markers miss internal/shellguard#StrayLymDirs; way forward: add a `//lym:seam <unit>#<Type>` line for each struct it reflects over

gate test: failed runs: guard tier0 (exit 1); the exit code is guard tier0's
