---
schema_version: 1
id: find-replace-goto
domain: 02-editor
status: draft
title: "TODO-02 -- Find, Replace and Go To"
depends_on: ["editing-surface"]
track: N2
---

# TODO-02 -- Find, Replace and Go To

> **Goal:** The Notepad find/replace bar and go-to-line dialog, behaving exactly as Notepad's down to match counting and wrap-around.

> [!IMPORTANT]
> **Current state:** No find UI and no search engine. The `D02 T01` surface owns the buffer and caret this file searches through.

## Inputs

- `resources/baseline/` captures of the find bar, replace mode, and go-to dialog
- [`02-editor/TODO-01-editing-surface.md`](./TODO-01-editing-surface.md) -- the buffer and caret model being searched

**Groomed 2026-09-23:** Registry named: "the `MenuCommands` registry" is the `commands` dictionary in `src/ScratchPad/MenuBar.xaml.cs` (lines 39-80), driven through `AppMenuBar.SetEnabled(automationId, bool)`; no type is named MenuCommands.

## Outcome

- Find, find next/previous, replace, and replace-all match Notepad including options and counts.
- Go-to-line lands on the right line with Notepad's validation and errors.
- Search never mutates the buffer except through replace, which is undoable.

**Adjacency:** list=applicable @ D02 T02 §6; document=not-applicable (no printed output in this file); settings=applicable @ D01 T02 §2; reporting=not-applicable (a text editor reports nothing); notifications=not-applicable (no notification surface in this file); permissions=not-applicable (single-user desktop app, no roles); audit=not-applicable (no audit trail in this file); exchange=not-applicable (no import/export in this file); reverse=applicable @ D02 T01 §4

**Adjacency rationale:** Find options persist through the D01 store; replace is undone through the D02 undo stack. The cross-tab results list is the list.

## Implementation Order

| Order | Section | Deliverable | Depends On | Status |
| :---: | :-----: | ----------- | ---------- | :----: |
|   1   |   §1    | Search engine over the buffer | D02 T01 §2 |  [ ]   |
|   2   |   §2    | Find bar UI | §1 |  [ ]   |
|   3   |   §3    | Replace mode | §2 |  [ ]   |
|   4   |   §4    | Go-to-line dialog | D02 T01 §2 |  [ ]   |
|   5   |   §5    | Options persistence and edge cases | §2, §4 |  [ ]   |
|   6   |   §6    | Find across all open tabs | §1, §2 |  [ ]   |

---

## 1. Search Engine over the Buffer


**Surface:** no

Why this section exists: the UI is thin; the engine carries the semantics. Case, whole-word, direction, wrap, and counting are settled and tested here.

**Groomed 2026-09-13:** Notepad audit: the wrap scope rule and the absent direction control are now explicit.

**Groomed 2026-09-23:** Options corrected: stock exposes Match case and Wrap around plus next and previous; this section's own later items (no Up/Down direction control) and §2 (no whole-word toggle) govern, so read item 1 without case-whole-word-direction.

- [ ] `src/Notepad.Core/SearchEngine.cs` finds matches with Notepad's options: case, whole word, direction, wrap-around. Done when: the option-matrix fixtures pass.
- [ ] Match counting matches Notepad's count exactly on the fixture corpus. Done when: every count agrees.
- [ ] Zero-length and regex-free semantics match Notepad (no regex unless Notepad has it). Done when: the behavior is recorded and tested.
- [ ] The engine never mutates the buffer; replace goes through the undoable edit path. Done when: a mutation probe test passes.
- [ ] Search scope follows Notepad: with wrap around off the search runs cursor-to-end only, with wrap around on it covers the whole file; there is no Up/Down direction control in the current bar. Done when: the scope fixtures pass. Source: https://www.howtogeek.com/359042/everything-new-in-notepad-in-windows-10-redstone-5/
- [ ] Commit: `"editor: add the search engine"`

**Test checkpoint:** `dotnet test --filter SearchEngine` green across the option matrix and counts; mutation probe passes. Cheaper substitute that fails: search tested only through the UI with three cases.

## 2. Find Bar UI


**Surface:** yes

Why this section exists: the find bar is the surface users touch. It must place, behave, and count like Notepad's. -> SOURCE: plan-review-D00-T02-s21-2026-09-24-d02t02s2 D00-T02-S21-PR23 (find tab and focus contract from the D00 T02 §21 plan review).

**Fidelity:** Notepad find bar -- stock crops filed flat under `resources/baseline/stock/` with `-n11.2607.14.0-win25h2` names. Placement, options, match counter, and keyboard flow match the capture. **Corrected 2026-09-17 (groom):** the seed dir `resources/baseline/find-bar/` never existed (same seed error as D01 T02 §§1/3/4); this section's capture-first drive files the crops per the D01 T02 §4 precedent.

**Job:** The user can find text as in Notepad. Consumer: the caret, which lands on the match.

**Treatment:** WinUI bar with Notepad's layout and flow. Cheaper substitute that fails the checkpoint: a dialog standing in for the bar.

**Chrome:** Consume the shared bar styles. Do not invent a second find treatment.

**Groomed 2026-09-13:** Notepad audit: the exact exposed option set, F3/Shift+F3, and within-session memory with autofill are now explicit.

- [ ] `src/ScratchPad/FindBar.xaml` binds to the §1 engine with Notepad's options and counter. Done when: the capture comparison passes. **Corrected 2026-09-17 (groom):** the seed path `src/Notepad/` never existed (same seed error as D01 T02 §§1/3/4/5). **Recorded 2026-09-16:** D01 T02 §1 ships Edit > Find, Find next, and Find previous disabled; this section enables all three through the `MenuCommands` registry and drives them on landing.
- [ ] Enter, Shift+Enter, Escape, and option toggles flow as Notepad's. Done when: the keyboard flow is driven.
- [ ] No-match and wrap-around feedback match Notepad's. Done when: both are driven.
- [ ] The bar exposes exactly Match case and Wrap around under More options; no whole-word toggle and no Up/Down direction radio appear. Done when: the capture comparison confirms the set. Source: https://www.anoopcnair.com/latest-features-of-notepad-in-windows-11/
- [ ] F3 finds next and Shift+F3 finds previous through the bar. Done when: both keys are driven.
- [ ] The bar remembers entered values and option states across openings within the session, and opening it with a selection autofills the search field. Done when: memory and autofill are driven. Source: https://blogs.windows.com/windows-insider/2018/07/11/announcing-windows-10-insider-preview-build-17713/
- [ ] The physical-chord test for Ctrl+F, F3, and Shift+F3 (Edit > Find, Find next, Find previous) lands in `tests/UI/AcceleratorTests.cs` when this section's command is live, and the `docs/ui-input-audit.md` rows move from `disabled` to `covered` naming it. Done when: `BindingManifestTests.LiveTreeManifestIsClean` passes with those rows covered. Owed under the D00 T02 §21 exemption rule: the binding manifest guard holds the rows open against this section until it lands.
- [ ] Find, replace, and go-to share one tab contract: the bar targets the active tab at invocation, follows a tab switch or dismisses as the capture shows, returns focus to the editor on close, and keeps its state per window. Done when: a tab-switch fixture proves the target and focus return. (D00-T02-S21-PR23.)
- [ ] Commit: `"editor: build the find bar"`

**Test checkpoint:** UI drive walks find, next/previous, options, no-match, and wrap; capture comparison passes. Cheaper substitute that fails: the bar tested without the counter.

- -> XREF: D00 T02 §21 -- the binding manifest guard holds this section's Ctrl+F, F3, and Shift+F3 chord exemption open until the chord test above lands.


## 3. Replace Mode


**Surface:** yes

Why this section exists: replace mutates through undo. The mode must match Notepad's replace, replace-all, and count reporting. -> SOURCE: plan-review-D00-T02-s21-2026-09-24-d02t02s3 D00-T02-S21-PR24 (replace-all edge cases from the D00 T02 §21 plan review).

**Fidelity:** Notepad replace mode -- stock crops filed flat under `resources/baseline/stock/` with `-n11.2607.14.0-win25h2` names. Layout and count reporting match the capture. **Corrected 2026-09-17 (groom):** the seed dir `resources/baseline/find-bar/` never existed (same seed error as D01 T02 §§1/3/4); this section's capture-first drive files the crops per the D01 T02 §4 precedent.

**Job:** The user can replace text as in Notepad. Consumer: the buffer, through the undoable edit path, and the caret.

**Treatment:** Replace mode of the find bar per the capture. Cheaper substitute that fails the checkpoint: replace-all that skips the count.

**Chrome:** Consume the shared bar styles. Do not invent a second replace treatment.

- [ ] Replace and replace-all honor the §1 options and report Notepad's count. Done when: the count fixtures pass. **Recorded 2026-09-16:** D01 T02 §1 ships Edit > Replace disabled; this section enables it through the `MenuCommands` registry and drives it on landing.
- [ ] Every replace is one undo unit per Notepad's grouping. Done when: undo-after-replace fixtures pass.
- [ ] Replace-all across a dirty buffer keeps dirty semantics exact. Done when: the dirty fixtures pass.
- [ ] The physical-chord test for Ctrl+H (Edit > Replace) lands in `tests/UI/AcceleratorTests.cs` when this section's command is live, and the `docs/ui-input-audit.md` rows move from `disabled` to `covered` naming it. Done when: `BindingManifestTests.LiveTreeManifestIsClean` passes with those rows covered. Owed under the D00 T02 §21 exemption rule: the binding manifest guard holds the rows open against this section until it lands.
- [ ] Replace-all covers zero matches (no dirty flag, no undo entry, count 0), identical replacement (no dirty flag), and undo-to-clean after a replace-all. Done when: the three fixtures pass. (D00-T02-S21-PR24.)
- [ ] Commit: `"editor: add replace mode"`

**Test checkpoint:** Replace and replace-all driven with counts; undo grouping proven. Cheaper substitute that fails: replace that bypasses undo.

- -> XREF: D00 T02 §21 -- the binding manifest guard holds this section's Ctrl+H chord exemption open until the chord test above lands.


## 4. Go-to-Line Dialog


**Surface:** yes

Why this section exists: small surface, exact behavior. Validation, errors, and landing must match Notepad's. -> SOURCE: plan-review-D00-T02-s21-2026-09-24-d02t02s4 D00-T02-S21-PR25 (go-to wrap rule from the D00 T02 §21 plan review).

**Fidelity:** Notepad go-to dialog -- stock crops filed flat under `resources/baseline/stock/` with `-n11.2607.14.0-win25h2` names. Layout, validation, and error text match the capture. **Corrected 2026-09-17 (groom):** the seed dir `resources/baseline/goto/` never existed (same seed error as D01 T02 §§1/3/4); this section's capture-first drive files the crops per the D01 T02 §4 precedent.

**Job:** The user can jump to a line as in Notepad. Consumer: the caret, which lands on the line.

**Treatment:** Dialog per the capture. Cheaper substitute that fails the checkpoint: silently clamping bad input.

**Chrome:** Consume the shared dialog styles. Do not invent a second dialog treatment.

- [ ] `src/ScratchPad/GoToDialog.xaml` validates with Notepad's errors (non-numeric, out of range, wrap-mode restriction). Done when: each error is driven. **Corrected 2026-09-17 (groom):** the seed path `src/Notepad/` never existed (same seed error as D01 T02 §§1/3/4/5). **Recorded 2026-09-16:** D01 T02 §1 ships Edit > Go to disabled; this section enables it through the `MenuCommands` registry and drives it on landing.
- [ ] Valid input lands the caret exactly (line, column rules as Notepad's). Done when: the landing fixtures pass.
- [ ] The dialog remembers nothing it should not and persists nothing. Done when: the behavior is recorded and tested.
- [ ] The physical-chord test for Ctrl+G (Edit > Go to) lands in `tests/UI/AcceleratorTests.cs` when this section's command is live, and the `docs/ui-input-audit.md` rows move from `disabled` to `covered` naming it. Done when: `BindingManifestTests.LiveTreeManifestIsClean` passes with those rows covered. Owed under the D00 T02 §21 exemption rule: the binding manifest guard holds the rows open against this section until it lands.
- [ ] The go-to availability rule under word wrap is the one D02 T01 §5 records from the baseline (no second statement), with logical-line navigation pinned. Done when: both sections cite the same captured rule. (D00-T02-S21-PR25.)
- [ ] Commit: `"editor: add go-to-line"`

**Test checkpoint:** Errors and landings driven; capture comparison passes. Cheaper substitute that fails: validation that clamps instead of reporting.

- -> XREF: D00 T02 §21 -- the binding manifest guard holds this section's Ctrl+G chord exemption open until the chord test above lands.


## 5. Options Persistence and Edge Cases


**Surface:** no

Why this section exists: find options persist across sessions in Notepad, and the edge cases (huge files, huge match counts) must not hang the bar.

**Groomed 2026-09-23:** Contradiction resolved toward the source: §2 says options are remembered within the session and this section says they survive relaunch; the cited source (build 17713) says only that values are remembered. Record from a live probe whether they survive relaunch; the default is session-only with no store key (cost of changing: one bool pair).

- [ ] Find options persist through the settings store with Notepad's scope. Done when: quit and relaunch keeps them.
- [ ] Huge match counts render and perform within the committed budget. Done when: the perf test measures it.
- [ ] Search in a dirty, wrapped, or zoomed buffer behaves identically. Done when: the combination fixtures pass.
- [ ] Commit: `"editor: persist find options and cover edge cases"`

**Test checkpoint:** Persistence driven; perf budget measured in the local run; combination fixtures green. Cheaper substitute that fails: options kept in memory only. **Corrected 2026-09-17 (groom):** was "measured in CI"; CI runs no suites since 2026-09-17.

## 6. Find Across All Open Tabs


**Surface:** yes

Why this section exists: one search, every open tab, a results list, one-click jumps.

**Fidelity:** new build, no baseline (stock Notepad searches one tab).

**Job:** The user can search all open tabs at once. Consumer: the results list, which jumps on click; the search engine (§1), which runs per buffer.

**Treatment:** The §1 engine runs over every open buffer; matches gather in a results list with tab, line, and context; one click jumps. Cheaper substitute that fails the checkpoint: tab-by-tab search with a tally.

**Chrome:** Consume the shared list styles. Do not invent a second results treatment.

**Needs:** Windows host (build/test)

- [ ] Search runs over every open buffer through §1. Done when: matches in each tab are found under host drive.
- [ ] The results list shows tab, line, and context per match. Done when: the list matches fixtures exactly.
- [ ] One click jumps to the match with the tab activated. Done when: jumps land on the right tab and line.
- [ ] Scope stays open tabs only; files on disk are out. Done when: the negative test passes.
- [ ] Commit: `"editor: find across open tabs"`

**Test checkpoint:** multi-buffer search, results list, jumps, and open-only scope are all driven in the room. Cheaper substitute that fails: results that jump nowhere.

## Verification

- [ ] `dotnet test` green
- [ ] Option matrix, counts, and undo grouping all proven
- [ ] `python3 scripts/todo-graph.py validate` clean
