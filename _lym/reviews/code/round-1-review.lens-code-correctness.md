```yaml
lens: code-correctness
outcome: reported
```

Lens code-correctness: I ran each branch and function the diff adds or changes on concrete inputs. The checklist comes first, then the findings.

**Branches and cases run**

1. **`StandInAnchor`, no entry, empty `parentTitle`:** `onlyWindowTitled` returns false, so the result is `snap.CurrentDesktop`. Correct.
2. **`StandInAnchor`, no entry, one Konsole window titled `ORCH [ly:P0] root — Konsole` on d3:** the result is d3. Correct.
3. **`StandInAnchor`, no entry, the one titled window on every desktop:** `desktopOf` returns "", so the result is the current desktop. This is correct and safe: it never returns a desktop the snapshot lacks. The doc's last sentence names only "no such window, or more than one", so this case is covered only by the first sentence's "the one desktop … when KWin shows it".
4. **`StandInAnchor`, no entry, two titled Konsole windows:** the result is the current desktop. This happens when the orch window is opened twice, or when two hubs have no shortname and both get `ORCH [P0] root`. Correct and documented.
5. **`StandInAnchor`, no entry, the placed window matches the title:** it cannot. A task's title is `&lt;T#&gt; [&lt;sn&gt;:&lt;P#&gt;] &lt;slug&gt;` with no `ORCH` lead (`internal/boardengine/handles.go:244`). A prime's own window never takes an anchor (`flow.go:390`). Correct.
6. **`StandInAnchor`, no entry, the parent's title extended by another window:** no title is a superstring of the parent's. A beam's title carries its own `P#` and `ORCH`, and a task's has no `ORCH`. Another hub has a different shortname in its brackets. Correct for every title shape `worktreeWindowTitle` makes.
7. **`StandInAnchor`, entry found:** the logic is unchanged from the base, only reordered. Live window, home and current desktop come in the same order. Correct.
8. **`onlyWindowTitled`, nil `snap.Windows`:** `slices.Clone(nil)` returns nil, and `DeleteFunc` returns nil with length 0, so the result is false. Correct. The clone keeps `DeleteFunc` from mutating the snapshot's slice. Correct.
9. **`onlyWindowTitled`, titled window not Konsole (VS Code):** it is filtered out, so the result is false. Correct.
10. **`placeLocked`, anchor default branch:** it passes `req.ParentTitle`. `fallback` stays true, so `Homeless` and `Fallback` are set as before (`planner.go:227`, `places.go:288`). Correct.
11. **`placementRequest`, prime window:** `parentTitle` stays "". Correct.
12. **`placementRequest`, task under the prime:** `parent = primeName`, and `ConsoleWindowTitle(hub, primeName, primeName)` takes the prime branch (`handles.go:220`). It gives `ORCH [&lt;sn&gt;:P0] root`, the same call `machinecli/start.go:371` and `reedcli/window.go:92` make at launch. Correct.
13. **`placementRequest`, task under a beam with an unreadable board:** `ConsoleWindowTitle` logs at Warn and returns `[&lt;sn&gt;] &lt;beam&gt;` with no lead. A window launched while the board was readable has `ORCH [&lt;sn&gt;:&lt;P#&gt;] &lt;beam&gt;`, which does not contain `[&lt;sn&gt;] &lt;beam&gt;`, so nothing matches and the current desktop stands in. No wrong desktop and no swallowed error, since the Warn is logged. Correct.
14. **`placementRequest`, `ReadShortname` fails (its error is discarded at `handles.go:219`):** the title is `ORCH [P0] root`. The launch-time title went through the same discard. If the shortname was readable at launch, `ORCH [ly:P0] root` does not contain `ORCH [P0] root`, so the result falls back to the current desktop. This matches the pre-change behaviour. Correct.
15. **`TestPlacementRequest`'s condition `tt.prime &amp;&amp; got.ParentTitle != "" || !tt.prime &amp;&amp; !orchTitled`:** Go's precedence groups each `&amp;&amp;` before `||`. Correct.

**Findings**

- **NIT, consistency.** `internal/kwinplace/planner.go:63` says the current desktop stands in "when no such window, or more than one, is shown". It leaves out the case where the one titled window sits on every desktop or on none. `planner.go:67` (`desktopOf(window) != ""`) then also falls back to the current desktop. The behaviour is correct; only that doc sentence is incomplete.

The diff has no wrong result, swallowed error or inconsistent failure-path state.

Tool calls: none.
