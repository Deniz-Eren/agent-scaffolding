## Purpose

Define the conventions of {{PROJECT_NAME}} for file names, document formatting,
and copyright headers.

## Structure

The conventions are in groups by category: file names, document formatting,
document purposes, and copyright headers.

## Formatting Rules

- You must obey all conventions. A convention with the mark "recommended" is an
  alternative.
- Record each deviation as an ADR in [DECISIONS.md](DECISIONS.md).

---

## File Names

- **Scaffolding documents in `docs/`:** UPPERCASE. One word or a hyphenated
  name. Examples: `TASKS.md`, `THIRD-PARTY-NOTICES.md`.
- **Task plan files (optional):** `docs/tasks/<TASK_ID>.md`, or
  `docs/records/tasks/<TSK_ID>.md` when a `docs/records/` traceability layout is
  active. Example: `docs/tasks/TSK_0029.md`.
- **Other documents:** A clear name. Example: `user-guide.md`.
- **Skills:** `docs/skills/<lowercase-name>/SKILL.md`. The directory name is the
  same as the frontmatter `name`. Example: `docs/skills/git/SKILL.md`.
- **Agent definitions:** `docs/agents/<lowercase-kebab>.md`. Example:
  `docs/agents/build.md`.

## Document Formatting

- All generated markdown files in `docs/` (but not in `docs/skills/`,
  `docs/agents/`, `docs/tasks/`, or `docs/records/tasks/`) start with these
  three headings, in this sequence:

  ```
  ## Purpose
  ## Structure
  ## Formatting Rules
  ```

- Keep Markdown lines to 80 columns or fewer. Do not set `max_line_length = off`
  for Markdown paths in `.editorconfig` (reserve it for `*.{yaml,yml,json}` and
  license text copied with no changes).
- Do not put markdown links in backticks.
- Procedures are only in skill files. Other documents link to them.

## Document Purposes

| File | Contains | Must NOT contain |
|---|---|---|
| `ARCHITECTURE.md` | Current structure and components | Decisions or causes |
| `DECISIONS.md` | ADRs (dated, append-only) | The current structure |
| `TASKS.md` | Short tasks (plans in `docs/tasks/`) | General information |
| `CHANGELOG.md` (root) | Important changes by version | Current architecture |
| `VISION.md` | The mission and principles | Tasks |
| `CONVENTIONS.md` | Names, formatting, copyright rules | Decisions |
| `THIRD-PARTY-NOTICES.md` | Third-party attribution | Internal architecture |

<!-- module:copyright -->
## Copyright Headers

License: **{{LICENSE_NAME}}**. Copyright line: {{COPYRIGHT_LINE}}

Each file with comments starts with the copyright line in the comment syntax of
its language.

| Files | Header |
|---|---|
| <!-- one row for each file type in this project --> | |

**Exclusions:** markdown, `.gitignore`, license files, JSON, and immutable or
append-only imported documents.
<!-- /module:copyright -->
