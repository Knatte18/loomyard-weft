# One scoper table with a python row, the python impact derivation and .py in the shell guard

`python-scoper` · Task · feature, gate, dobby, process · running · Code-Burler-Review

Decision record: [Sketch](decision-python-scoper.md)

Filed from the Sketch `python-support`.

Takes: D1 whole: one table keyed by scoper name with rows go, none, dotnet and python, read by every site that branches on a scoper name today (gateslot's red-first mode map, scoperSources and validation; gatecli's scope.go, tiers.go, run.go, only.go, green.go and farmroute.go's scoperLanguages; buildcache's trim map; beamcli's dobbyprime skip), the validation message naming the table's names, own as diff and card as diff with a stderr line under python. Of the python row, this part sets red-first mode unsupported (as none) and no farm language, so red-first passes and every tier runs on this machine until python-red-first sets the checkout mode and python-farm-deps sets the farm language python; each of those parts updates the python row of the D1 test. D2 whole in internal/pythonimpact (new), wired as the python row's diff scope. D10 whole: py in shellguard's sourceFilePattern.
Delivers: gate.scoper: python validates and narrows a diff to the pytest test files its imports reach, Whole with a reason otherwise; a shell edit of a .py file is refused.
Exports: the scoper table row type and its lookup in gateslot; pythonimpact's lexer and Derive for a diff

The part changes these packages:

- internal/gateslot (about 90 changed lines)
- internal/gatecli (about 300 changed lines)
- internal/buildcache (about 25 changed lines)
- internal/beamcli (about 10 changed lines)
- internal/pythonimpact (about 1000 changed lines)
- internal/shellguard (about 15 changed lines)
