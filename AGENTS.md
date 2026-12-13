# Agent Guidelines & Repository Conventions

## Git Commit Conventions
Follow the seven rules of [How to Write a Git Commit Message](https://cbea.ms/git-commit/):
* **Separate Subject from Body**: Always separate the subject line from the body with a single blank line.
* **50-Character Subject Target (72 Hard Limit)**: Aim for 50 characters or fewer on the subject line, and never exceed 72 characters. Never use conventional commit tags (`feat:`, `fix:`, etc.) or end the subject with a period.
* **Capitalize & Imperative Mood**: Capitalize the subject line and write it in the imperative mood so it completes *"If applied, this commit will `<subject>`"* (e.g. `Add section resolution to cache and exports`, not `Added` or `Adding`).
* **72-Character Body Wrap**: Hard wrap all body lines strictly at 72 characters. When passing commit messages via shell commands, include explicit newline breaks (`\n`) so lines are never stored as single unwrapped paragraphs.
* **Explain What & Why**: Use the body to explain *what* changed and *why* (motivation, context, and problem solved) rather than repeating *how* from the diff. Keep it concise—typically 1 to 2 focused sentences—and never reference roadmap task numbers (e.g. `Task 27`).

## Todoist API Reference & Versioning
* **Primary API Documentation**: Always reference the official **Todoist REST API v1** documentation at `https://developer.todoist.com/api/v1/`.
* **Legacy Sync v9 Deprecation**: Do not use legacy `sync/v9` endpoints (`https://api.todoist.net` or `https://api.todoist.com/sync/v9/`). They return `HTTP 410 Gone / Deprecated`.
* **Core Endpoints**:
  - Projects: `GET https://api.todoist.com/api/v1/projects` & `GET https://api.todoist.com/api/v1/projects/archived` (cursor-paginated via `next_cursor`).
  - Activities: `GET https://api.todoist.com/api/v1/activities` (supports `object_type=item`, `event_type=completed`, `date_from`, `date_to`, `cursor`).
  - Task Lookup: `GET https://api.todoist.com/api/v1/tasks/{task_id}` (resolves task content and `parent_id` for both active and completed tasks).

## Strict Read-Only & Non-Destructive Policy
* **Read-Only Operations Only**: `todoist-trace` is strictly an export, inspection, and trace tool. It must **never** mutate, create, update, close, reopen, or delete any user data.
* **HTTP Method Enforcement**: Use HTTP `GET` exclusively (`requests.get`). Never issue `POST`, `PUT`, `PATCH`, or `DELETE` requests against the Todoist API.
* **Zero Modification**: No tasks, projects, sections, comments, or labels may ever be modified, archived, unarchived, or deleted.

## Zero Real Data & Strict Anonymization Policy
* **Strictly Synthetic Test Data**: Tests, mock fixtures, documentation, docstrings, and commit messages must NEVER contain real user data. This includes personal task names, employer/work project names, real URLs, external domains, person names, and live Todoist IDs.
* **No Direct Copying from User Prompts**: When the user provides examples, bug reports, or queries citing real tasks, URLs, or project paths from their live account, **never copy those strings verbatim into code, tests, or commit messages**. Always abstract and sanitize them into synthetic equivalents (e.g. `Roadmap / Architecture`, `alpha-service`, `https://example.com/item`).
* **Reserved Example Domains**: Use only RFC 2606 reserved domains (`example.com`, `example.org`, `example.net`) for any URLs in tests.
* **Pre-Commit Anonymity Verification**: Prior to committing changes, verify that no real user, company, or task identifiers have been introduced.



