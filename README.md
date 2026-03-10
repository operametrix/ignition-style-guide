# Style Guide

Based on the [Ignition Exchange Style Guide](https://files.inductiveautomation.com/ia_exchange/docs/Exchange+Resources+Style+Guide.pdf)

Consistent naming helps projects feel cohesive and makes it easier to identify what type of object is being used just by looking at its name. These best practices should be followed unless it is not possible for the resource in question. **Consistent naming conventions are critical, regardless of what naming conventions you ultimately use.**

## Quick Reference

| Category | Item | Naming Convention |
|----|----|----|
| Resource Structure |    | `ResourceName/Item` |
| Project | Project Names | `project-name` |
|  | Project Titles | `Project Title` |
| Perspective | Views | `ViewName` |
|  | Properties | `propertyName` |
|  | View Properties (public) | `params.propertyName` |
|  | View Properties (internal) | `custom.propertyName` |
|  | Component Names | `ComponentName` |
|  | Page Names | `page-name` |
|  | Style Classes | `style-class` |
| Vision | Window Names | `WindowName` |
|  | Template Names | `TemplateName` |
|  | Properties | `propertyName` |
|  | Component Names | `ComponentName` |
| Message Handlers |    | `resourceName.handlerName` |
| Tags / UDTs | Folders and Tag Names | `Resource/TagFolder/TagName` |
| Named Queries | Query Names | `QueryName` |
|  | Parameter Names | `parameterName` |
| Python | Tabs vs Spaces | Tabs |
|  | Project Library | `folderName.scriptName` |
|  | Variable Names | `variableName` |
|  | Function Names | `functionName` |
|  | Class Names | `ClassName` |
|  | Single-Line Comments | `# Single-Line Comment` |
|  | Multi-Line Comments | `# Multi-Line` / `# Comments` |
|  | Single-Line Doc Strings | `"""Single-Line Documentation String."""` |
|  | Multi-Line Doc Strings | `"""Multi-Line` / `Documentation String."""` |
|  | Other code style choices | [PEP-8](https://www.python.org/dev/peps/pep-0008/) |
|  | Loggers | `resourceName.LoggerName` |
| Database | Schema Names | `project_abbreviation_schema_name` |
|  | Table Names | `abbreviation_table_name` |
|  | ID Column | `id` |
|  | Foreign Key Column Name | `foreign_table_name_id` |
|  | Column Names | `column_name` |
| Alarm Notification Pipelines | Names and Folders | `ResourceName/AlarmPipeline` |
|  | Custom Properties | `propertyName` |
| SFCs | Names and Folders | `ResourceName/SFCName` |
|  | Chart Parameters | `parameterName` |
|  | Block Names | `BlockName` |
| SQL Bridge | Names and Folders | `ResourceName/GroupName` |
|  | Item Names | `ItemName` |
| Reports | Names and Folders | `ResourceName/ReportName` |
|  | Parameter Names | `ItemName` |
|  | Component Names | `ComponentName` |
| WebDev | Names and Folders | `resource-name/example-resource` |
| Image Management |    | `resource-name/image-name.jpg` |
| Translations |    | `word` (single-word) / `_translation_phrase` (multi-word) |

---

## General Guidance

### Resource Structure

Views, Styles, Scripts, etc. must all be contained within an appropriately named folder. This allows easy imports into existing projects without overlapping, interfering with, or overwriting existing resources.

### Variable / Data Storage

**Temporary Client / Session Variables:**
- View / Window Properties
- `system.util.getGlobals()['resourceName']['clientId']`

**Temporary Gateway Variables (persists until gateway restart):**
- `system.util.getGlobals()['resourceName']`

**Long-Term Storage:**
- Database Tables

**Avoid:**
- Perspective Session Properties
- Vision Client Tags

Using session properties or client tags limits the ability to import resources into other projects. View/window properties or `system.util.getGlobals()` are preferred for portability.

---

## Naming Conventions

### Project

- **Project Names** — `project-name` — Lowercase with dashes for multi-word names, ensuring URL-friendliness (Ignition 8.1.11+). Only use letters, numbers, and hyphens. Do not include version numbers in the name.
- **Project Titles** — `Project Title` — Human-friendly, with capitals and spaces as appropriate.

### Perspective

- **View Names** — `ViewName` — PascalCase for an easy-to-read format.
- **Properties** — `propertyName` — camelCase to match the style of built-in properties on Perspective components.
- **View Properties** — Use `params.propertyName` for properties intended to configure the view (public), and `custom.propertyName` for properties used internally. This separation makes it clear which properties are settings and which are internal.
- **Component Names** — `ComponentName` — PascalCase for consistency with default component names.
- **Page Names** — `page-name` — Lowercase with dashes for URL-friendliness.
- **Style Classes** — `style-class` — Lowercase with dashes. Hierarchy should match the hierarchy of the Perspective views they belong to.
- **Fonts** — Use font defaults. Matching defaults makes the resource fit stylistically inside projects using Ignition's defaults.
- **Theming** — When supporting theming, set colors to appropriate theme colors so Ignition's theming can change colors when different themes are selected.

### Vision

- **Window Names** — `WindowName` — PascalCase.
- **Template Names** — `TemplateName` — PascalCase.
- **Properties** — `propertyName` — camelCase to match built-in properties.
- **Component Names** — `ComponentName` — PascalCase for consistency with View Names and default component names.

### Message Handlers

`resourceName.handlerName` — Unique message handler names prevent collision with existing handlers. Using the resource name as a prefix helps identify the resource in console logs and facilitates unique naming.

### Tags / UDTs

`Resource/TagFolder/TagName` — PascalCase is preferred for tag names. Ignition supports spaces in tag names, but spaces may lead to non-standard warnings in UDT bindings in Perspective. This structure also applies to UDT definitions.

### Named Queries

- **Query Names** — `QueryName` — PascalCase.
- **Parameter Names** — `parameterName` — camelCase, since these are often used in scripts and component properties.

### Python

- **Tabs vs Spaces** — Use **Tabs**. Ignition's editor uses tabs when the tab key is pressed, so tabs should be used for consistency and compatibility with code from other Ignition users.
- **Project Library** — `folderName.scriptName` — Folders and scripts should be all lowercase and single words where possible.
- **Variable Names** — `variableName` — camelCase to match Ignition's user manual and property names. This differs from PEP-8. Variable names passed to Ignition API functions should match the argument names where it makes sense.
- **Function Names** — `functionName` — camelCase to match Ignition's user manual and Java method name conventions. This differs from PEP-8.
- **Class Names** — `ClassName` — PascalCase starting with an uppercase letter.
- **Single-Line Comments** — `# Single-Line Comment` — Start with `#` followed by a space. Place one line above the code being explained.
- **Multi-Line Comments** — Each line starts with `#` followed by a space to line up the starting word of each line.
- **Single-Line Doc Strings** — `"""Single-Line Documentation String."""` — Appears after the `def` line, indented one level, wrapped in triple double-quotes on the same line. Terminate with a period, question mark, or exclamation point.
- **Multi-Line Doc Strings** — Follows the [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html#38-comments-and-docstrings) format with Args, Returns, and Raises sections. Since Ignition 8.1.32, docstrings defined this way are displayed via Ignition's autocomplete.
- **Other code style choices** — Refer to [PEP-8](https://www.python.org/dev/peps/pep-0008/) as a fallback reference. Several Ignition conventions differ from PEP-8 (notably variable and function names).

### Loggers

`resourceName.LoggerName` or `resourceName.script.scriptName.LoggerName`

Logger names use dot separation to create a logging hierarchy. Elements preceding the final period should be camelCase, and the logger name at the end should be PascalCase. It is recommended that loggers are called via scripts in the Project Library instead of directly on views, as they can be difficult to find otherwise.

### Database

Use snake_case for all database objects (all lowercase with underscores). Some database systems are case-sensitive and some do not allow uppercase in table or column names by default. Avoid numbers, SQL keywords, and special characters in names. Hyphens and dashes are not accepted by all database platforms.

- **Schema Names** — `project_abbreviation_schema_name` — Prefix with a project abbreviation to avoid conflicts with pre-existing schemas on import.
- **Table Names** — `abbreviation_table_name` — Prefix with the project's abbreviated name to avoid conflicts on import (e.g., `cm_contacts`).
- **ID Column** — `id` — First auto-increment primary key column in all tables. A consistent primary key name aids in creating reusable components and supports Ignition's database query browser.
- **Foreign Key Column Name** — `foreign_table_name_id` — Prefixed with the referenced table name followed by `_id`, making it easy to understand which table the foreign key references.
- **Column Names** — `column_name` — Lowercase with underscores. Stay consistent across tables (e.g., do not use `order_no` in one table and `order_number` in another).

### Alarm Notification Pipelines

- **Names and Folders** — `ResourceName/AlarmPipeline` — PascalCase.
- **Custom Properties** — `propertyName` — camelCase to match the convention used in built-in properties when accessed through expressions or script blocks.

### SFCs

- **Names and Folders** — `ResourceName/SFCName` — PascalCase.
- **Chart Parameters** — `parameterName` — camelCase, since these are often used in scripts and component properties.
- **Block Names** — `BlockName` — PascalCase. Keep block names short and concise; avoid multi-word names when possible.

### SQL Bridge (Transaction Groups)

- **Names and Folders** — `ResourceName/GroupName` — PascalCase.
- **Item Names** — `ItemName` — PascalCase.

### Reports

- **Names and Folders** — `ResourceName/ReportName` — PascalCase.
- **Parameter Names** — `ItemName` — PascalCase with no spaces, matching the default naming convention when adding new parameters.
- **Component Names** — `ComponentName` — PascalCase.

### WebDev

- **Names and Folders** — `resource-name/example-resource` — Lowercase with dashes, ensuring the resource is web-friendly.

### Image Management

`resource-name/image-name.jpg` — Folders and image names should be lowercase with dashes. Image names should be meaningful and accurately represent the image.

### Translations

- **Single-word translations** — `word` — The key should match the word being translated.
- **Multi-word translations** — `_translation_phrase` — Start with an underscore and replace spaces with underscores.
