---
schema_version: 1
id: automated-test-strategy
domain: 06-quality
status: draft
title: "TODO-01 -- Automated Test Strategy"
depends_on: ["test-backbone"]
track: Q1
---

# TODO-01 -- Automated Test Strategy

> **Goal:** "Automatic and complete" is a written bar with measured compliance: layers, coverage, UI suites, and a flake policy that keeps the suite honest.

> [!IMPORTANT]
> **Current state:** No strategy is written. The `D00 T02` harnesses exist (or land first); this file decides what runs on them and what "complete" means.
>
> **Recorded 2026-09-17 (groom):** since 2026-09-17 CI proves build plus launch smoke only and the suites run locally on the dev box, so the `in CI` enforcement below is a placement §1 must decide per layer (CI vs local runs), not a settled fact. §1 stays the strategy owner; this note only records the constraint.

## Inputs

- [`00-workspace/TODO-02-test-backbone.md`](../00-workspace/TODO-02-test-backbone.md) -- the harnesses this strategy fills
- -> XREF: D00 T02 §5 -- the soak and quarantine procedure this strategy's flake policy extends

## Outcome

- Every layer (unit, integration, UI, protocol, perf) has an owner, a suite, and a bar.
- Coverage is measured per layer with a committed floor that the §1 placement enforces (CI or local runs). **Corrected 2026-09-17 (groom):** was "that CI enforces"; CI runs no suites since 2026-09-17, so §1 places each enforcement.
- UI suites drive the real app for every Notepad surface and every AI surface.
- Flakes are quarantined by procedure with a fix window, never deleted.

**Adjacency:** all=not-applicable (test strategy with no user-facing feature surface; the suites it defines live with their features)

**Groomed 2026-09-23:** CI scope corrected: `build.yml` runs no `dotnet test` since the 2026-09-17 operator decision (its header), so every "CI fails the run" or "green in CI" claim here reads as the §1-placed run (local full or nightly) failing or passing.

## Implementation Order

| Order | Section | Deliverable | Depends On | Status |
| :---: | :-----: | ----------- | ---------- | :----: |
|   1   |   §1    | Strategy doc with layers and bars | D00 T02 §1 |  [ ]   |
|   2   |   §2    | Coverage floors enforced in CI | §1 |  [ ]   |
|   3   |   §3    | Notepad parity UI suites | §1, D02 T02 §5 |  [ ]   |
|   4   |   §4    | AI surface UI suites | §1, D05 T02 §5 |  [ ]   |
|   5   |   §5    | Perf budgets enforced in CI | §1 |  [ ]   |
|   6   |   §6    | Flake policy and quarantine operation | §1, D00 T02 §5 |  [ ]   |
|   7   |   §7    | Deterministic input mode for popup and dialog goldens | -- |  [ ]   |
|   8   |   §8    | UI tests use a throwaway data folder | -- |  [ ]   |

---

## 1. Strategy Doc with Layers and Bars


**Surface:** no

Why this section exists: "automatic and complete" without a written definition is a slogan. The doc makes it a bar with owners.

**Groomed 2026-09-23:** Done-when corrected: the Linux bar is retired (the correction on the same item), so item 4 is done when `dotnet test src/Notepad.Neutral.slnf` is green on Windows with the WindowsPath rule stated.

- [ ] `docs/test-strategy.md` defines the layers (unit, integration, UI, protocol, perf), each with owner, suite location, and bar. Done when: every layer names all three.
- [ ] The doc defines what "complete" means per layer (behavior coverage, not line coverage alone). Done when: each definition is falsifiable.
- [ ] The doc maps every domain's surfaces to the suites that prove them. Done when: no surface is unmapped.
- [ ] The doc sets the platform rule for Windows-semantics unit tests (JumpList, protocol-association, launch-args path suites): neutral code never branches on the running OS for Windows-path strings (the `WindowsPath` rule, D00 T02 §6 track A), and `dotnet test src/Notepad.Neutral.slnf` is green on Linux. Done when: the neutral suite passes on Linux with the rule stated. **Corrected 2026-09-17 (groom):** was "they skip honestly or live in a Windows-only suite ... with every platform skip named"; D00 T02 §6 fixed the 16 Linux failures at root (explicit Windows-path handling, suites passing on Linux, not skipping). -> SOURCE: phase-1 run 4 (2026-09-16), 16 Linux failures while the same suites stand 285/285 on Windows. **Corrected 2026-09-19:** the neutral suite proves green on Windows (slnf or slnx); the Linux-green bar is retired (operator decision 2026-09-19: Windows-only CI) but the `WindowsPath` rule stands.
- [ ] Commit: `"quality: write the automated test strategy"`

**Test checkpoint:** A reviewer verifies every surface maps to a suite and every bar is falsifiable; gaps are filed, not waived. Cheaper substitute that fails: a strategy that says "test everything".

## 2. Coverage Floors Enforced in CI


**Surface:** no

Why this section exists: floors that CI does not enforce are wishes. Measure per layer, fail below the floor.

- [ ] Coverage is measured per layer with the tooling recorded in the strategy doc. Done when: a coverage report exists for every layer.
- [ ] CI fails the run when any layer drops below its committed floor. Done when: a probe deletion of tests fails the run (reverted immediately).
- [ ] Floors ratchet only upward; lowering one needs a recorded decision. Done when: the rule is written and the history shows no silent drop.
- [ ] Uncoverable code (platform shims, defensive branches) is marked with reason, not silently excluded. Done when: each marking names its reason.
- [ ] Commit: `"quality: enforce coverage floors in CI"`

**Test checkpoint:** Probe test deletion fails CI; floors documented; markings reasoned. Cheaper substitute that fails: one global percentage that hides an untested layer.

## 3. Notepad Parity UI Suites


**Surface:** no

Why this section exists: the clone claim is proven surface by surface, automatically, on every run.

**Groomed 2026-09-23:** Corrected: `PollThemeSide` now calls `UiCapture.PrintCapture`, which enters UiDpi and uses PrintWindow full content (MainWindowTests.cs:146, UiCapture.cs:218), so the DPI half is fixed; the vacuous dark and system pass still stands, so add a non-black guard.

**Groomed 2026-10-14:** `tests/UI/ParityGoldenTests.cs` (not `tests/UI/Parity/`) already drives the ten stable reference surfaces as focus-free goldens through `UiCapture.CaptureState` and `UiGolden`; the review register is `docs/parity-review.md`, and menus and in-window dialogs wait on §7.

**Corrected 2026-11-17:** this section said every surface is compared with its stock capture within the committed tolerance. The operator accepted the design as it stands (`docs/design-contract.md`): `tests/UI/ParityGoldenTests.cs` and the ten `parity-*` goldens are removed, the golden set is the three surface goldens, and the suites here prove Notepad behavior through UIA (labels, enabled state, flows, results), not pixels. The second item is reworded to match; §7 is moved out of the tree.

- -> XREF: D06 T01 §7 -- moved 2026-11-17: no menu or dialog goldens are wanted, so nothing joins this section from it.

- [ ] `tests/UI/Parity/` drives every Notepad surface in the coverage table (`TODO-00-INDEX.md`) through the real UI. Done when: every row maps to a passing suite.
- [ ] Each suite asserts the behavior its coverage-table row names (labels, enabled state, the flow and its result) through UIA, reading Notepad's behavior from the `D00 T02 §3` captures. Done when: a deliberate behavior deviation fails the suite.
- [ ] The suites classify into the D00 T02 §8 tiers: background-safe assertions run in the default set, placement premises in `Category=Primary`, physical-input flows in fenced `Category=Interactive` with quiet-hours collection. Done when: every suite names its tier and the default/Primary gates prove the runnable tiers. **Corrected 2026-09-19 (§8 plan review):** was "run in CI on a Windows runner"; CI is build-plus-launch-smoke only since c2c2362, UI proof is local tiers.
- [ ] Found 2026-09-14: `tests/UI/MainWindowTests.cs` `PollThemeSide` captures without `UiDpi.Enter`, so at 150 percent session DPI the reads virtualize to black; on Conclave-PC `ThemesRenderWithMica` light fails while dark and system pass vacuously. Harden the capture path (PMV2-aware captures or a non-black guard) and re-prove the matrix. Done when: `dotnet test tests/UI --filter ThemesRenderWithMica` passes on the dev box with center pixels verified non-black in all three themes. **Corrected 2026-09-17 (groom):** was "passes on Conclave-PC"; the Conclave-PC VM retired 2026-09-14, so the matrix re-proves on the dev box at 150 percent.
- [ ] Commit: `"quality: drive Notepad parity in UI suites"`

**Test checkpoint:** Suites green in their D00 T02 §8 tiers; deliberate deviations fail; coverage table fully mapped. Cheaper substitute that fails: parity checked by hand before release.

## 4. AI Surface UI Suites


**Surface:** no

Why this section exists: the AI panel, prompts, diffs, and elicitations are driven automatically against scripted agents, not clicked by hand.

- [ ] `tests/UI/AiPanel/` drives the panel, prompts, tool display, diff review, apply, and elicitation against the loopback. Done when: each flow passes.
- [ ] Consent and denial paths are driven, not just the allow path. Done when: the denial matrix passes.
- [ ] The suites classify into the D00 T02 §8 tiers: background-safe assertions run in the default set, placement premises in `Category=Primary`, physical-input flows in fenced `Category=Interactive` with quiet-hours collection. Done when: every suite names its tier and the default/Primary gates prove the runnable tiers. **Corrected 2026-09-19 (§8 plan review):** was "run in CI on a Windows runner"; CI is build-plus-launch-smoke only since c2c2362, UI proof is local tiers.
- [ ] Commit: `"quality: drive AI surfaces in UI suites"`

**Test checkpoint:** Suites green in their D00 T02 §8 tiers with denial paths proven. Cheaper substitute that fails: AI flows tested by hand because "scripting agents is hard".

## 5. Perf Budgets Enforced in CI


**Surface:** no

Why this section exists: budgets nobody measures are decorations. The perf tests from every domain run here as one enforced gate.

- [ ] `tests/Perf/` collects the latency, memory, and responsiveness budgets from all domains. Done when: every committed budget has a test.
- [ ] CI fails the run on budget breach with the offending measurement named. Done when: a probe slowdown fails the run (reverted immediately).
- [ ] Budgets are recorded with their hardware assumptions so results are comparable. Done when: the assumptions are written.
- [ ] Commit: `"quality: enforce perf budgets in CI"`

**Test checkpoint:** Budgets measured in CI; probe breach fails. Cheaper substitute that fails: perf tested on the dev machine before release.

## 6. Flake Policy and Quarantine Operation


**Surface:** no

Why this section exists: the quarantine procedure from `D00 T02 §5` needs an operator: triage cadence, fix windows, and escalation. Mass-failure runs need the same operator with a different verdict: a runner incident, not N test quarantines.

- -> XREF: D00 T02 §7 -- the incident-triage item is filed from its round-4 run; its review record carries the incident evidence.

**Groomed 2026-09-23:** Already written: docs/soak-and-quarantine.md "Fix-or-remove window" (7 days, day-3 note, auto-RED past due through D00 T02 §15); the strategy doc cites it.

- [ ] The flake policy sets triage cadence, fix window, and escalation for quarantined tests. Done when: the policy is written in the strategy doc.
- [ ] A quarantined test is retried on its schedule and either reinstated or removed with a recorded decision. Done when: the lifecycle is demonstrated once for real.
- [ ] Quarantine size is reported in CI; growth past the committed limit fails the run. Done when: the limit is tested.
- [ ] Mass-failure runs (many tests red at once on binaries proven green before and after) are triaged as runner incidents with a recorded verdict, not filed as N test quarantines. Done when: the 2026-09-17 incident series (runs 35238610077, 35241743948) is recorded as the first verdict under the policy, with its evidence (TODO-only or docs-only commits, adjacent greens, same image).
- [ ] Commit: `"quality: operate the flake policy"`

**Test checkpoint:** Lifecycle demonstrated for real; quarantine growth fails CI; one incident verdict recorded. Cheaper substitute that fails: quarantine as a trash can with no triage.

## 7. Deterministic Input Mode for Popup and Dialog Goldens

> **Moved:** 2026-11-17 to docs/design-contract.md (operator decision: the design is accepted and visual tests are cut to three surface goldens; no popup or dialog goldens are wanted, so there is no capture set left to make deterministic).

**Surface:** no

Why this section exists: the 2026-10-14 parity work (`docs/parity-review.md`) added focus-free goldens for every Notepad reference surface (`tests/UI/ParityGoldenTests.cs`, `UiCapture.CaptureState` with popup composition), and three back-to-back runs showed that menus, submenus, and in-window dialogs do not hold still: the keyboard focus ring on the first menu item or the default button appears in some runs and not others, and menu row height switches between about 33 and 41 px. Both follow WinUI's ambient input mode at the moment the flyout or dialog opens, not anything the test sets, so those twelve surfaces stay review captures under `docs/parity-review/` instead of goldens. The same review could not tell from an inactive, off-screen capture whether our light-theme menu really lacks stock's brighter background and border (ours sampled flat 249, stock 252 with a border). -> SOURCE: parity-review-2026-10-14-golden-stability.

**Fidelity:** no page of its own; the test harness that captures the menu and dialog surfaces named in `docs/parity-review.md`.

- -> XREF: D06 T01 §3 -- the parity suites these goldens extend; `tests/UI/ParityGoldenTests.cs` is their current home.

**Needs:** Windows host (build/test)

- [ ] The input mode that decides focus visuals and menu padding is pinned before each popup or dialog capture without physical input and without activating the window. Done when: the mechanism is named in `UiCapture` with the WinUI behavior it relies on, and twenty consecutive captures of the File menu and of the missing-file dialog are pixel-stable.
- [ ] The twelve review captures in `docs/parity-review/` become `ParityGoldenTests` goldens, each re-checked against its stock capture per the refresh procedure. Done when: three consecutive `Visual=Golden` runs pass with them.
- [ ] The light-theme menu background and border are checked on an active on-screen capture against `resources/baseline/stock/notepad-menu-file-light-n11.2607.14.0-win25h2.png`. Done when: the sampled values are recorded in `docs/parity-review.md` and a real difference, if any, is filed to the menu owner.
- [ ] Commit: `"quality: deterministic input mode for popup and dialog goldens"`

**Test checkpoint:** three consecutive `dotnet test tests/UI --filter "Visual=Golden|FullyQualifiedName~GoldenInventoryTests" -e SCRATCHPAD_BACKGROUND=1` runs green with the twelve new goldens. Cheaper substitute that fails: raising the golden tolerance until the focus ring and row height stop failing.

## 8. UI Tests Use a Throwaway Data Folder


**Surface:** no

Why this section exists: UI tests read and write the operator's real ScratchPad data. `AppDataDir.Root` is always `%LOCALAPPDATA%\ScratchPad` (`src/Notepad.Core/AppDataDir.cs`) with no override; `UiLaunch.SeedSettings` saves `settings.json` and deletes `session.json`, `UiCapture.CaptureInner` does the same, and some tests delete `settings.json` through a path built from `Environment.SpecialFolder.LocalApplicationData` (for example `SessionRestoreTests.cs`). Since 2026-10-14 every section gate runs the golden set (`Visual=Golden`), so every gate overwrites the operator's settings and deletes their saved session, unsaved tab content included. Operator decision 2026-10-14: the operator uses ScratchPad on the dev box for real notes, so tests must never touch that profile. -> SOURCE: operator-decision-2026-10-14-test-profile.

**Fidelity:** no page of its own; the data folder every store resolves through `AppDataDir.Root`.

**Needs:** Windows host (build/test)

- [ ] `AppDataDir.Root` resolves `SCRATCHPAD_DATA_DIR` when it is set and `%LOCALAPPDATA%\ScratchPad` otherwise, and the legacy migration runs only for the default root. Done when: unit tests prove the override, the default, and no migration under the override.
- [ ] The UI test assembly sets `SCRATCHPAD_DATA_DIR` to a fresh per-run folder under the temp directory before any test runs (a module initializer), so the test host and every app it launches through `UiLaunch` use it. Done when: a focus-free UI run leaves every file under `%LOCALAPPDATA%\ScratchPad` byte-identical, with the before and after hashes quoted.
- [ ] No test builds the data path itself: tests resolve it through `AppDataDir.Root`. Done when: a guard test fails on any `SpecialFolder.LocalApplicationData` use under `tests/UI` outside the seam.
- [ ] Tools that launch the app for tests (`tools/CaptureBaseline` stub mode, `tools/nightly.ps1`) set the same variable, or say why they do not. Done when: each is listed with its choice in `docs/testing.md`.
- [ ] Commit: `"quality: UI tests use a throwaway data folder"`

**Test checkpoint:** unit tests for the seam green; the full focus-free UI run (`dotnet test tests/UI --filter "Category!=Interactive&Category!=Primary" -e SCRATCHPAD_BACKGROUND=1`) green with the real profile's hashes unchanged before and after. Cheaper substitute that fails: backing the real profile up and restoring it after the run, which still loses data when a run is killed midway.

## Verification

- [ ] `dotnet test` green
- [ ] Every surface mapped to a suite, every suite green in CI
- [ ] `python3 scripts/todo-graph.py validate` clean
