---
schema_version: 1
id: CHANGEME-unique-kebab-id
domain: CHANGEME-NN-domain
status: draft
title: "TODO-NN -- CHANGEME Title"
depends_on: []
track: CHANGEME
---

# TODO-NN -- CHANGEME Title

> **Goal:** CHANGEME: one paragraph. What is true when this file is finished, in plain terms.

> [!IMPORTANT]
> **Current state:** CHANGEME: what exists RIGHT NOW, before this TODO runs. Name real files and real gaps.

## Inputs

- [CHANGEME spec or capture](CHANGEME-path) -- what this TODO consumes from it
- -> XREF: CHANGEME DNN TNN §N -- the related work and what flows each way (reciprocate in the target file)

## Outcome

- CHANGEME: observable end state, not an activity.
- CHANGEME: a second end state.

## Implementation Order

| Order | Section | Deliverable | Depends On | Status |
| :---: | :-----: | ----------- | ---------- | :----: |
|   1   |   §1    | CHANGEME deliverable | -- |  [ ]   |
|   2   |   §2    | CHANGEME deliverable | §1 |  [ ]   |

---

## 1. CHANGEME Section Title

**Surface:** no

CHANGEME: one paragraph of context: why this section exists and what it must not break.

- [ ] CHANGEME micro-step in `backtick/path`. Done when: CHANGEME observable end state. Cheaper substitute: CHANGEME the wrong thing.
- [ ] Commit: `"CHANGEME: one-line commit message"`

**Test checkpoint:** CHANGEME: the falsifiable command or drive that proves this section. It must be able to fail.

## 2. CHANGEME Section Title

**Surface:** yes
**Fidelity:** CHANGEME design spec or reference image in `docs/design-contract.md` / `resources/baseline/`
**Job:** CHANGEME what the user accomplishes on this surface
**Treatment:** CHANGEME WinUI 3 layout, theme resources, typography, and interactive states
**Chrome:** CHANGEME controls, navigation, and frame elements

CHANGEME: one paragraph of context.

(Every section carries `**Surface:** yes` or `**Surface:** no`; `Surface: yes` requires `**Fidelity:**`, `**Job:**`, `**Treatment:**`, and `**Chrome:**`. Windows-host sections carry `**Needs:** Windows host (build/test)`.)

- [ ] CHANGEME micro-step in `backtick/path`. Done when: CHANGEME observable end state.
- [ ] Commit: `"CHANGEME: one-line commit message"`

**Test checkpoint:** CHANGEME: the falsifiable proof.

## Verification

- [ ] `dotnet test` -- full suite green
- [ ] CHANGEME: file-level checks this file owes as a whole
- [ ] `python3 scripts/todo-graph.py validate` clean
