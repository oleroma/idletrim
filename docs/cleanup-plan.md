# Code cleanup plan

Bring IdleTrim up to the shared code rules: AGENTS.md step 2 (read `.agents/docs/style.md` before
writing code, every bug fix adds a test, scratch files go in `build/`) and complexity limits in the
full checks. One feature branch per step. Refactors only: behaviour doesn't change, and the tests
pass before and after. Show Olex each step's plan before starting it, and tick steps off here as they merge.

## Where it stands (audit of main, 2026-12-04)
- Stray files: none committed by accident. `docs/HANDOFF.md` ("Last updated 2026-11-23") is a
  handoff note that AGENTS.md points to; `tools/proto.py` and `tools/prompts.py` are documented in
  the README and stay.
- Complexity (C#): 294 functions; 3 over 100 lines, 2 with CCN over 25. Worst by far:
  `Tests.Drive` (`Tests.cs`, 497 lines, CCN 126): the whole test suite is one function. Then
  `Tests.RealVideo` (137 lines, CCN 31), `MainForm.SetInputs` (CCN 25), `Indexer.Run`
  (`Analysis.cs`, CCN 24), `Engine.MakePlan` (CCN 24), `MainForm.DragEdge` (CCN 24).
- Huge files: `MainForm.cs` 1,416 lines.
- Style: about 84 lines with bare numbers, 34 ifs nested 6+ levels, 27 `Count == 0`/`Length == 0`
  checks (many are fine in C#; use `IsNullOrEmpty`/`Any()` only where it reads better).
- Tests: 941 lines of tests for 5.3k lines of code. No bug-fix commits since October.
- Nothing was run: the build and tests need Windows (.NET 8 WinForms). Run them on the PC first.

## Plan
1. **Baseline.** Run quick-test and full-check on the PC on main and note the result, so later
   steps can show nothing broke.
2. **Split `Tests.Drive`** into one named test per behaviour, so a failure names what broke.
   Same checks, same results: count the checks before and after.
3. **Complexity limits in full-check** (a hook change: Olex tests it himself): CA1502 (cyclomatic
   complexity) and CA1505 (maintainability index) as errors in `.editorconfig`, with loose
   thresholds in a `CodeMetricsConfig.txt` so today's code passes. The build already uses
   `-warnaserror`. List the functions closest to the limits.
4. **Split the worst app functions:** `MainForm.SetInputs`, `MainForm.DragEdge`, `Indexer.Run`,
   `Engine.MakePlan`. Add tests first where a function has none. Lower the limits after each.
5. **Split `MainForm.cs`** by responsibility (no file over ~1,000 lines) while doing step 4.
6. **Style pass** per area, alongside step 4: named constants for bare numbers, early returns for
   the deep ifs. Don't churn code you aren't otherwise touching.
7. **Docs.** Fold what's still true in `docs/HANDOFF.md` into the README, ask Olex, then drop it.
