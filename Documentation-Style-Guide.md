# Documentation Style Guide

This guide establishes the standards the Oceanic Demand Forecast team follows
for commits, branching, pull requests, and code quality. Its purpose is to
keep the project history readable, the codebase consistent, and onboarding
frictionless for any new contributor.

---

## 1. Branching Strategy (GitHub Flow)

Adopted from Sprint 2 onward. The `main` branch always contains
production-ready, stable code. All work happens in short-lived branches
created from `main` and merged back via Pull Request.

### Branch naming

| Prefix | Use case | Example |
|--------|----------|---------|
| `feature/` | New functionality | `feature/stockout-alerts` |
| `fix/` | Bug fixes | `fix/unsupported-format-error` |
| `chore/` | Non-functional tasks (config, docs) | `chore/update-requirements` |

### Workflow

1. Pull the latest `main` before creating a branch.
2. Create a branch following the naming convention above.
3. Make focused commits (see Section 2).
4. Open a Pull Request to `main` when the work is complete.
5. At least one team member must review and approve before merging.
6. Delete the branch after merging.

### Rules

- Never commit directly to `main`.
- One feature or fix per branch. Do not bundle unrelated changes.
- Branches should be short-lived. If a branch lives longer than one sprint,
  it needs to be broken down.

---

## 2. Commit Messages

A good commit message answers: *what changed*, not *how*.

### Format

```
<type>(<scope>): <short description>

[optional body]
```

### Types

| Type | Use case |
|------|----------|
| `feat` | New feature or user-facing functionality |
| `fix` | Bug fix |
| `refactor` | Code restructuring without behavior change |
| `docs` | Documentation only |
| `chore` | Tooling, dependencies, configuration |
| `style` | Formatting, linting (no logic change) |

### Scope (optional but recommended)

Use the layer or module affected: `backend`, `frontend`, `ml`, `db`, `ci`,
`api`, `validation`.

### Examples

```
feat(ml): add per-SKU Prophet training with multiplicative seasonality

fix(frontend): show error message when unsupported file format is uploaded

chore(ci): upgrade Node.js to v20 for Next.js 16 compatibility
```

### Rules

- Use the imperative mood: *add*, *fix*, *update*, not *added*, *fixed*,
  *updated*.
- Keep the subject line under 72 characters.
- Do not use generic messages like `fix stuff`, `update`, or `wip` in
  commits that go into `main`.

### Multi-module changes

When a single feature touches multiple layers (e.g. a new backend endpoint
plus its corresponding frontend integration), use one commit per layer with
the same type and a consistent description. For example:

```
feat(backend): add slow-moving inventory detection endpoint
feat(frontend): add slow-moving inventory table to dashboard
```

Do not bundle changes from different layers into a single commit.

---

## 3. Pull Requests

A Pull Request is the only path to merge code into `main`. It is also the
primary space for code review and knowledge sharing within the team.

### Title

Follow the same format as commit messages: `<type>(<scope>): <short description>`.

```
feat(frontend): add date range filter to forecast chart
fix(backend): handle empty sales file without crashing pipeline
```

### Description

Every PR must include:

- **What:** A brief summary of what was changed.
- **Related issue:** Reference the GitHub issue or the User Story it resolves (e.g. `Closes #12`).

### Rules

- At least one team member must review and approve before merging.
- The author does not merge their own PR unless no reviewer is available and
  the deadline is imminent — in that case, leave a note in the PR.
- Resolve all review comments before merging, or explicitly document why a
  comment was dismissed.
- Do not open a PR with broken CI. Fix the pipeline first.

### Multi-module PRs

A PR may span multiple layers if the changes are part of the same user story
and cannot be tested independently. In that case, the PR title should reflect
the user story scope rather than a single layer, using the user story ID as
the scope. For example:

```
feat(us-08): slow-moving inventory detection
```

And the description must list what changed per layer:

- **Backend:** new `/api/inventory/slow-moving` endpoint with detection logic.
- **Frontend:** new table component consuming the endpoint.

---

## 4. Coding Standards

These standards apply to all code that reaches `main`. They are enforced
through the static analysis tools configured in the project.

### Python (backend and ML)

The project follows **PEP 8** as the base standard, enforced by **Flake8**
and auto-formatted by **Black** (88-character line limit).

| Element | Convention | Example |
|---------|------------|---------|
| Functions and variables | `snake_case` | `validate_sales_dataframe` |
| Classes | `PascalCase` | `ValidationResult` |
| Constants | `UPPER_SNAKE_CASE` | `DATABASE_URL` |
| Files and modules | `snake_case` | `prophet_demand_forecast.py` |

Running the tools:

```bash
# Auto-format
nbqa black .

# Check standards and logical errors
nbqa flake8 . --ignore=E402,E203
```

Black is also configured to run on save in VS Code via the official
Microsoft Black Formatter extension with **Format on Save** enabled.

### TypeScript / React (frontend)

The project follows standard React ecosystem conventions.

| Element | Convention | Example |
|---------|------------|---------|
| Components and files | `PascalCase` | `ForecastChart.tsx` |
| Route directories | `kebab-case` | `data-ingestion/` |
| Functions, hooks, variables | `camelCase` | `getSalesRange` |
| TypeScript interfaces | `PascalCase` | `KpiCardProps` |

### Database

Tables and columns follow `snake_case`, consistent with PostgreSQL and
SQLAlchemy conventions.

| Element | Convention | Example |
|---------|------------|---------|
| Tables | `snake_case` | `sales_transaction` |
| Columns | `snake_case` | `lead_time_days` |

### General rules

- Never leave commented-out code in `main`. Use branches or stashes instead.
- Do not suppress linter warnings without a documented reason.
- All new Python functions must include a docstring. All exported TypeScript
  components must include a JSDoc comment.