# Atomic Intelligence System (AIS)

> A layered architecture for building agentic systems from small, deterministic, reusable capabilities.

## What is an Atomic Intelligence System?

An **Atomic Intelligence System (AIS)** is an architectural approach to agentic software inspired by **Atomic Design**.

Just as a design system composes interfaces from atoms, molecules and larger structures, an AIS composes intelligence and automation from progressively higher-level building blocks:

```text
Agent
  └── Workflow(s)
        └── Skill(s)
              └── Atom(s)
                    ├── Structured data & rules
                    ├── CLI commands
                    └── MCP tools / resources
```

Each layer has a clear responsibility and a defined level of abstraction. The goal is to keep low-level capabilities predictable and reusable, while allowing higher layers to express increasingly complex behavior.

## The four layers

### 1. Atoms — deterministic capabilities

**Atoms are the smallest executable or consumable units of the system.**

They expose a narrow, explicit capability. An atom should be independently understandable, reusable and testable, with a well-defined input/output contract.

Atoms can take several forms:

| Type | Responsibility | Examples |
| --- | --- | --- |
| Structured data | Store facts, configuration, schemas or declarative rules | JSON, YAML, TOML, CSV |
| Data sources | Provide access to persisted or external information | SQL database, API, files |
| CLI commands | Expose deterministic operations through a command-line interface | `git status`, project-specific CLI |
| MCP tools and resources | Expose capabilities or context through the Model Context Protocol | Tool calls, resource reads |

An atom does not need to use AI. Prefer deterministic logic whenever the expected behavior can be explicitly described.

**Design principles**
- One clear responsibility per atom.
- Explicit inputs, outputs and side effects.
- Stable contracts and predictable failure modes.
- No hidden orchestration or unnecessary agent reasoning.
- Reusable across multiple skills and workflows.

> A database is generally a data source, not a rule by itself. Rules and policies can be represented as structured data or implemented by deterministic operations that read that data.

### 2. Molecules — skills

**A molecule is a skill: a reusable unit of know-how that composes atoms to accomplish a specific capability.**

A skill describes how and when to use one or more atoms. It provides the instructions and context needed to turn low-level capabilities into a meaningful operation.

A skill can define:
- Its purpose and scope.
- The conditions under which it should be used.
- The atoms it depends on.
- The execution steps and decision rules.
- Expected inputs, outputs and error handling.
- Constraints, safety requirements and examples.

A skill should encapsulate a coherent capability, not an entire end-to-end business process.

**Example**

A `repository-analysis` skill could combine atoms that read repository metadata, inspect files and retrieve Git history, then produce a structured analysis.

### 3. Workflows — composed processes

**A workflow composes multiple skills into an ordered process that achieves a broader outcome.**

It describes the orchestration between capabilities: what happens first, what depends on previous results, and what happens when a step succeeds or fails.

A workflow can define:
- A sequence or graph of skills.
- Inputs, outputs and shared state between steps.
- Conditional branches and parallel execution.
- Retry, timeout and failure strategies.
- Checkpoints, approval gates and completion criteria.

A workflow owns process orchestration. It should reuse skills instead of reimplementing their capabilities.

**Example**

A `prepare-release` workflow could run skills for repository checks, changelog generation, test execution and release preparation.

### 4. Agents — autonomous workflow owners

**An agent is the autonomous actor responsible for selecting, initiating and supervising workflows.**

It interprets a goal, determines which workflow is appropriate, supplies the required context, and monitors execution. Depending on the system, it can also ask for clarification, request approval or escalate an exception.

An agent can define:
- Its role, goals and boundaries.
- The workflows it is allowed to execute.
- Its operating context and available memory.
- Policies for planning, delegation and escalation.
- Human approval requirements.

An agent should not duplicate the deterministic logic of atoms or the reusable know-how of skills. Its responsibility is to decide **what should happen**, and to supervise **how the selected workflow progresses**.

## How the layers work together

Consider a release preparation use case:

1. **Atoms** expose repository data, Git operations, test commands and structured release configuration.
2. **Skills** turn those capabilities into reusable operations such as checking repository health or generating a changelog.
3. **Workflow** composes those skills into a release preparation process, including dependencies and approval steps.
4. **Agent** receives the goal, selects the workflow, provides context and supervises its execution.

The dependency direction is intentionally one-way:

```text
Agent → Workflow → Skill → Atom
```

Higher layers may compose or invoke lower layers. Lower layers should not depend on higher layers.

## Architectural principles

- **Composition over duplication:** build complex behavior by composing existing capabilities.
- **Determinism at the foundation:** keep rules, data access and executable operations explicit wherever possible.
- **Separation of concerns:** each layer owns one kind of responsibility.
- **Explicit contracts:** define inputs, outputs, dependencies and side effects.
- **Reusability:** atoms and skills should be usable in multiple contexts.
- **Traceability:** make executions, decisions and failures observable.
- **Human control:** make permissions and approval boundaries explicit for sensitive operations.
- **Progressive autonomy:** keep autonomy at the agent/orchestration layer, not hidden inside foundational capabilities.

## Cross-cutting concerns

Some concerns apply to every layer and should not be treated as an additional composition level:

- **Contracts:** schemas, validation and versioning.
- **Security:** identity, permissions, secrets and least-privilege access.
- **Observability:** logs, traces, execution history and metrics.
- **Evaluation:** tests for atoms, skill-level scenarios and end-to-end workflow evaluations.
- **Governance:** ownership, documentation, lifecycle and deprecation.

## A practical mental model

| Layer | Atomic Design analogy | Core question |
| --- | --- | --- |
| Atom | Atom | What is the smallest reliable capability? |
| Skill / Molecule | Molecule | How do I use capabilities to perform a meaningful task? |
| Workflow | Organism / composed structure | How do several tasks work together to reach an outcome? |
| Agent | Page / user-facing composition (conceptual analogy) | Who decides which process to run and supervises it? |

The analogy is a guide, not a strict equivalence. In particular, an agent is an execution and decision-making entity, not simply a visual composition.

## Status

AIS is currently a conceptual architecture. The purpose of this repository is to define its principles, vocabulary, boundaries and implementation patterns before prescribing a specific runtime or technology stack.
