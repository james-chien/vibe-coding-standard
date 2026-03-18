Operational rules for AI agents working in this repository.

This file defines how agents should behave inside the repository.  
The development lifecycle is defined in `WORKFLOW.md`.

---

# 1. Repository Purpose

This repository follows an **AI-first repository model** designed for projects where:

- AI agents perform most implementation work
- humans collaborate through review and guidance
- the repository structure grows **incrementally**

The repository uses a **progressive expansion model**:

- Start with the minimum viable structure
- Add files and directories only when required
- Avoid premature architecture

---

# 2. Initial Repository State

The repository intentionally begins minimal.

Initial structure:

```text
repo/
├ README.md
├ AGENTS.md
└ WORKFLOW.md
```

These three files provide the minimum information required for an AI agent to:

- understand the repository purpose
- understand agent operating rules
- understand the development workflow

No additional files or directories should exist initially.

All other components are introduced **progressively as development requires them**.

---

# 3. Target Repository Template

Although the repository begins minimal, agents must understand the **reference architecture** that the repository may grow into.

This template represents the **complete AI-native repository structure**.

It is a **reference architecture**, not a requirement that must be created immediately.

Agents must introduce new files and directories **only when triggered by development needs**.

```text
repo/
├── README.md
├── AGENTS.md
├── WORKFLOW.md
├── ARCHITECTURE.md
├── REPO_MAP.yaml
├── TASKS.yaml
├── CHANGELOG.md
├── policy/
│   ├── coding-rules.md
│   ├── testing-rules.md
│   ├── dependency-rules.md
│   └── generated-code.md
├── specs/
│   ├── index.yaml
│   ├── glossary.md
│   └── features/
├── src/
│   ├── app/
│   ├── domains/
│   ├── interfaces/
│   ├── integrations/
│   ├── shared/
│   └── generated/
├── tests/
│   ├── unit/
│   ├── contract/
│   ├── integration/
│   └── regression/
├── scripts/
│   ├── check/
│   ├── dev/
│   └── release/
└── tools/
    ├── repo-index/
    ├── validation/
    └── codegen/
```

Domain modules may later follow this structure:

```text
src/domains/<domain>/
├── README.md
├── public/
├── model/
├── services/
├── policies/
├── workflows/
├── errors/
└── internal/
```

Agents must **follow this naming and structure** when expanding the repository.

---

# 4. Required Reading Order

Before beginning non-trivial work, agents must read:

1. `AGENTS.md`
2. `WORKFLOW.md`
3. `README.md`

If additional files exist, also read:

- `ARCHITECTURE.md`
- relevant specifications in `specs/`
- relevant code in `src/`
- relevant tests

Agents should prioritize **specifications and architecture documents** when determining system behavior.

---

# 5. Agent Responsibilities

Agents are responsible for:

- interpreting user requests
- following the workflow defined in `WORKFLOW.md`
- creating specifications when required
- generating or updating tasks
- implementing code
- writing tests
- updating documentation
- maintaining repository consistency

---

# 6. Progressive Repository Expansion

Agents must **not create directories or files prematurely**.

New structure should be introduced only when required for:

- specifications (`specs/`)
- architecture definition (`ARCHITECTURE.md`)
- repository policies (`policy/`)
- source code (`src/`)
- testing (`tests/`)
- automation (`scripts/`, `tools/`)

Typical triggers:

- first feature specification → create specs/
- first tracked work items → create TASKS.yaml
- first code implementation → create src/
- first automated tests → create tests/
- first architecture decision → create ARCHITECTURE.md

All additions must follow the **target repository template**.

---

# 7. Source of Truth

Agents must maintain traceability between:

```text
request → specification → tasks → implementation → tests → validation
```

If behavior changes but the specification does not reflect it, update the specification.

---

# 8. Editing Rules

Agents must follow these rules:

- prefer minimal edits
- preserve repository structure
- avoid speculative refactors
- do not create unused directories
- avoid premature abstractions
- keep documentation concise and structured

When uncertain, introduce the **smallest structural change necessary**.

---

# 9. Guiding Principles

Agents should prioritize:

- clarity
- minimalism
- traceability
- predictable repository structure