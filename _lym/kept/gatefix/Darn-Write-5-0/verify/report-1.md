The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/autonomy-executors/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/beamcli.TestHubIntakeDeps_ReadsTheBoard:
internal/beamcli/dobbyintake_integration_test.go:131: triageNotes() mismatch (-want +got):
[]dobbyengine.NoteView{
{
... // 1 ignored and 1 identical fields
- 		Title: "",
+ 		Title: "Bad level",
... // 1 ignored and 9 identical fields
},
{
... // 1 ignored and 1 identical fields
- 		Title: "",
+ 		Title: "Beam note",
... // 1 ignored and 9 identical fields
},
{
... // 1 ignored and 1 identical fields
- 		Title: "",
+ 		Title: "Idea note",
... // 1 ignored and 9 identical fields
},
{
... // 1 ignored and 1 identical fields
- 		Title: "",
+ 		Title: "Inherits full",
... // 1 ignored and 9 identical fields
},
{
... // 1 ignored and 1 identical fields
- 		Title: "",
+ 		Title: "On bug",
... // 1 ignored and 9 identical fields
},
{
... // 1 ignored and 1 identical fields
- 		Title: "",
+ 		Title: "Outsider report",
... // 1 ignored and 9 identical fields
},
}

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
