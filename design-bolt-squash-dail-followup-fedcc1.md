# Weigh lym report's loss of folded board history before turning on fabric.bolt_squash

`bolt-squash-dail-followup-fedcc1` · Note · enhancement, fabric, docs

The daily board squash folds the board branch's old days. lym report raddle then no longer reads a store added and removed within one folded group or removed before the baseline, older done labels go, and surviving commit times move to the folded group's commit. The decision record named only the ended-set walk as a reader of older board history. Before the operator turns the default-off fabric.bolt_squash switch on, weigh whether this report loss is acceptable or whether the reports need the data kept by another route.

The arbiter of run bolt-squash-daily left this work outside the run when it ruled finding F3 of round 1 at Code-Bouncer: Accept that a squash removes the board history lym report reads (removed raddle stores, older done labels). The fixer states the limit in docs/overview.md's sentence on lym report raddle and in internal/reportengine/doc.go's Raddle section. Once fabric.bolt_squash has folded the days, a store added and removed within one folded group, or removed before the baseline, is no longer read, and surviving commit times move to the folded group's commit.
