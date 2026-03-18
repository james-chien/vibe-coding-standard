Canonical development workflow for this repository.

This document defines how work progresses from a request to completion.

Repository operating rules are defined in `AGENTS.md`.  
Architecture and policy rules may later be defined in `ARCHITECTURE.md` and `policy/`.

Some referenced files (such as `TASKS.yaml`, `specs/`, or `ARCHITECTURE.md`) may not exist yet in early stages of the repository.  
They should be **created only when required by development**.

---

# 1. Default Workflow

All non-trivial work follows this sequence:

1. Interpret the request
2. Create or update the specification
3. Create or update tasks in `TASKS.yaml`
4. Select the next unblocked task
5. Implement the change
6. Add or update tests
7. Run validation checks
8. Update documentation if required
9. Mark tasks complete

Canonical flow:

```text
request
  → specification
  → tasks
  → implementation
  → testing
  → validation
  → documentation
  → completion
```

---

# 2. Specification-First Rule

Create or update a specification before implementation when a request:

-	adds or changes behavior
-	modifies a public interface
-	changes validation, persistence, authentication, or workflows
-	affects multiple modules

Specifications are stored in `specs/`.

If the `specs/` directory does not yet exist and a specification is required, create it.

Small changes that do not affect behavior may skip a spec update.

If unsure, update the specification.

---

# 3. Task Management

All non-trivial work should be tracked in `TASKS.yaml`.

If `TASKS.yaml` does not yet exist and work requires task tracking, create it.

Tasks are derived from specifications and typically include:

-	implementation work
-	testing work
-	documentation updates
-	integration or migration work if required

Allowed task states:

-	pending
-	in_progress
-	blocked
-	completed

Task selection priority:

1. dependency tasks
2. highest-priority unblocked task
3. smallest task advancing the feature
4. core implementation before peripheral work

If additional work is discovered during implementation, add a new task.

---

# 4. Validation Gate

Before completing a task:

-	run relevant tests
-	run repository checks (lint, type, build, etc.)
-	ensure all checks pass
-	verify behavior matches the specification

If validation fails:

-	fix implementation if code is incorrect
-	fix tests if tests are incorrect
-	update the specification if intent is incorrect
-	add tasks if additional work is required

After fixing issues, repeat validation until all checks pass.

Tasks must not be marked completed until validation succeeds.

---

# 5. Documentation Updates

Update documentation when behavior or structure changes:

-	`README.md` for user-facing behavior or setup changes
-	`ARCHITECTURE.md` for architectural changes
-	`specs/` when intended behavior changes
-	`REPO_MAP.yaml` when repository structure changes

Only update:

-	`AGENTS.md` when repository operating rules change
-	`WORKFLOW.md` when the development process changes

Documentation updates are required only when relevant changes occur.

---

# 6. Completion Rules

A task may be marked `completed` only when:

-	implementation is finished
-	relevant tests exist and pass
-	validation checks pass
-	required documentation updates are complete
-	`TASKS.yaml` reflects the final state

A feature is complete only when all child tasks are completed.

---

# 7. Fast Path

A simplified workflow may be used for trivial non-behavioral changes:

-	typos
-	formatting
-	comment cleanup
-	internal refactors with no behavior change

Fast path:

1. confirm no specification change is required
2. make the minimal change
3. run affected checks
4. update `TASKS.yaml` if the work was tracked

Do not use the fast path for behavior changes.

---

# 8. Traceability Rule

All non-trivial work must remain traceable:

```text
request
  → specification
  → tasks
  → implementation
  → tests
  → validation
```

---

# 9. Execution Order

Default execution order:

**specification → tasks → implementation → testing → validation → documentation → completion**