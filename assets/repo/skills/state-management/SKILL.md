---
name: state-management
description: >
  Procedures to update the state documents of the project: TASKS.md,
  DECISIONS.md, and THIRD-PARTY-NOTICES.md, plus optional task plan files. Use
  this skill before each commit. Use it also when you complete a task or make a
  decision. Use it also when you add a third-party file or dependency.
---

# State Management

All state documents are in `docs/`. Do not erase entries. Write dates in ISO
format (`YYYY-MM-DD`).

## TASKS.md

- **Add a task** in its `<!-- [CAT] ... -->` group: `- [ ] <type>:
  <description>`
- **Complete a task:** `- [x] COMPLETE YYYY-MM-DD <type>: <description>`

### Task plan files

Keep task entries in `docs/TASKS.md` short. When a task has a detailed plan,
external feedback, investigation notes, or a checklist, make an optional task
plan file:

- **Location and name:** Put the file at `docs/tasks/<TASK_ID>.md` (for example
  `docs/tasks/TSK_0029.md`). When the project uses a `docs/records/`
  traceability layout (with `docs/records/TASKS.md` and archived
  `docs/records/HISTORY.md`), put the file at `docs/records/tasks/<TSK_ID>.md`
  with the assigned `TSK_` identifier style (`id.style` / `id.digits`).
- **YAML frontmatter:** Start each task plan file with a frontmatter block:

  ```yaml
  ---
  id: TSK_0029
  status: open
  created: 2026-12-18
  updated: 2026-12-18
  ---
  ```

  - Allowed `status` values: `open`, `in_progress`, `done`, `cancelled`.
  - Dates (`created`, `updated`) use ISO format (`YYYY-MM-DD`).
- **Single source of truth:** `docs/TASKS.md` (or `docs/records/TASKS.md` and
  archived `docs/records/HISTORY.md`) stays the primary task record. When a task
  changes status or moves to `HISTORY.md`, update `status` and `updated` in the
  related task plan file.
- **Format and checks:** Write task plan files in standard Markdown with 80
  columns or fewer and obey project prose rules. Keep them subject to the usual
  documentation and STE checks by default (put raw external feedback or logs in
  fenced code blocks, or use narrow `ste: ignore` comments when necessary). The
  three scaffolding headings (`Purpose`, `Structure`, `Formatting Rules`) are
  not necessary. In Sphinx builds, keep task plan files out of the toctree.

## CHANGELOG.md

The [keepachangelog skill](../keepachangelog/SKILL.md) gives the procedure for
`CHANGELOG.md`. Put each important change into its `## [Unreleased]` section.

## DECISIONS.md

Add an ADR when you make an important decision, when you change a decision, or
when you cancel a decision. This includes decisions about tools, deviations from
defaults, and missing tools.

1. Find the highest ADR number and add 1.
2. Put the new ADR at the top of the file, below the `<!-- [CAT] Category -->`
   comment of its category. The ADRs are newest first (git log order):

   ```markdown
   ## ADR-N (YYYY-MM-DD): Title

   ### Context
   ### Decision
   ### Alternatives
   ### Consequences
   ```

3. To cancel a decision, add a new ADR with the words "Supersedes ADR-M". Do not
   edit that ADR.

## THIRD-PARTY-NOTICES.md

- Do not copy full license text blocks into `docs/THIRD-PARTY-NOTICES.md`. Write
  a short summary of the license type. Give the license name or SPDX identifier,
  the copyright holder, and a link to the license text or upstream repository.
- For a **copied file or snippet**, add a short summary (`Component(s) Used`,
  `Source`, and `Source License`) to Section 1.
- For a **package dependency or build tool**, add a short summary (`Function`,
  `Source`, and `License`) to Section 2.
- Keep source URLs accurate, and do not erase entries.

## Before each commit

1. Update TASKS.md, and update `status` and `updated` in a related task plan
   file if one is there.
2. Add a CHANGELOG.md entry in `## [Unreleased]` for an important change (see
   the [keepachangelog skill](../keepachangelog/SKILL.md)).
3. Add an ADR if you made a decision.
4. Add a notice if you added a third-party component.
<!-- module:copyright -->
5. Make sure that all new and changed source files have the copyright header
   (see [CONVENTIONS.md](../../CONVENTIONS.md)).
<!-- /module:copyright -->
