## Purpose

Record all the tasks of {{PROJECT_NAME}}. Give the status and the date for each
task.

## Structure

Each task is a checkbox. The checkbox can have a date. The tasks are in groups
by category.

## Formatting Rules

- Keep summary entries short. Put optional detailed task plan files in
  `docs/tasks/<TASK_ID>.md` (see the [state-management
  skill](skills/state-management/SKILL.md)).
- Use `- [ ] <type>: <description>` for the other tasks.
- Use `- [x] COMPLETE YYYY-MM-DD <type>: <description>` for complete tasks.
- Put the tasks below `<!-- [CAT] Category -->` comments.
- Do not remove completed tasks.

<!-- [CAT] Scaffolding -->

- [ ] scaffold: apply agent-scaffolding {{SKILL_VERSION}}

<!-- [CAT] Development -->
