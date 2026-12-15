# Contributing to LanMirror

Thank you for your interest in LanMirror.

LanMirror is a personal engineering project focused on Android screen mirroring over a local network.

This document describes the development workflow, coding conventions, issue management, and contribution guidelines.

## 1. Project Scope

The initial development scope is limited to:

- Samsung Galaxy A06 — Android sender.
- Samsung Galaxy A07 — Android sender.
- Samsung T5300 40-inch Smart TV — Tizen browser receiver.

The primary objective is to establish reliable screen mirroring between these devices.

Additional device and platform support will only be considered after the initial implementation is stable.

## 2. Development Principles

All development should follow these principles:

- **KISS:** Keep implementations simple and understandable.
- **DRY:** Avoid unnecessary duplication.
- **Separation of Concerns:** Keep responsibilities clearly separated.
- **Maintainability:** Prefer readable and maintainable solutions.
- **Privacy First:** Protect captured screen content and user data.
- **Local Network First:** Prioritize direct local communication.
- **Minimal Dependencies:** Introduce external dependencies only when justified.
- **Documented Decisions:** Record important architectural and technical decisions.

## 3. Repository Structure

The repository follows this organization:

```text
lan-mirror/
│
├── src/
├── tests/
├── docs/
│
├── .editorconfig
├── .gitignore
├── CHANGELOG.md
├── CONTRIBUTING.md
└── README.md
```

Additional projects and folders may be introduced as development progresses.

## 4. Issue Management

All planned development work should be tracked through GitHub Issues.

Issues should include:

- Clear title.
- Background or problem description.
- Scope of work.
- Expected outcome.
- Acceptance criteria.
- Definition of Done.

### Issue Naming Convention

Use the project issue prefix:

`LMR`

Examples:

- LMR-001 — Initialize repository and documentation.
- LMR-002 — Validate development environment.
- LMR-003 — Test Samsung T5300 browser compatibility.
- LMR-004 — Validate Android screen capture.

Each implementation branch and pull request should reference its corresponding issue.

## 5. Branching Strategy

The repository uses the following branches:

| Branch | Purpose |
|---|---|
| `main` | Stable releases |
| `develop` | Integration and ongoing development |
| `feature/*` | New functionality |
| `fix/*` | Bug fixes |
| `docs/*` | Documentation changes |

### Branch Rules

- `develop` is the default development branch.
- `main` is reserved for stable releases.
- Do not commit directly to `main` or `develop`.
- Create working branches from the latest `develop`.
- Merge completed work into `develop` through pull requests.
- Delete feature branches after successful merging when appropriate.

### Branch Naming Convention

Use the following formats:

```text
feature/LMR-XXX-short-description
fix/LMR-XXX-short-description
docs/LMR-XXX-short-description
```

Example:

```text
docs/LMR-001-repository-documentation-baseline
```

## 6. Development Workflow

All development work should follow this process:

### Step 1 — Select an Issue

Select an existing issue or create a new one.

Understand the scope and acceptance criteria before implementation.

### Step 2 — Create a Working Branch

Update the local `develop` branch and create the appropriate feature, fix, or documentation branch.

### Step 3 — Implement Changes

Complete only the work defined in the issue.

Avoid introducing unrelated changes or unnecessary scope.

### Step 4 — Build and Test

Before creating a pull request:

- Build affected projects.
- Run relevant automated tests.
- Perform appropriate manual testing.
- Review error handling.
- Check for unintended changes.
- Update relevant documentation.

### Step 5 — Review Changes

Review the implementation for:

- Correctness.
- Readability.
- Maintainability.
- DRY and KISS compliance.
- Security implications.
- Performance considerations.
- Documentation accuracy.

### Step 6 — Create a Pull Request

Create a pull request targeting `develop`.

The pull request must:

- Reference the associated GitHub issue.
- Describe the changes.
- Explain the implementation approach.
- Include testing results.
- Identify any known limitations.
- Satisfy the issue's acceptance criteria.

### Step 7 — Merge

Merge only