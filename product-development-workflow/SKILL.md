---
name: product-development-workflow
description: Plan and build software products by separating product, UI/UX, frontend, backend, database, security, cloud, cost, and usability concerns, with a mandatory Archify architecture diagram before implementation. Use for new apps, features, and substantial refactors; do not use for trivial one-file fixes.
metadata:
  short-description: Full product planning and implementation workflow
---

# Product Development Workflow

Use this skill when a user wants to design or build a software product. The goal is a decision-ready plan and an implementation sequence that another agent can execute without rediscovering the product intent.

Automatic invocation: apply this skill when the request asks to create, build, develop, implement, prototype, or substantially redesign an app, web app, desktop app, service, or feature. Do not wait for the user to name the skill.

## Operating contract

- Start with a concise product brief: user, problem, desired outcome, constraints, non-goals, and open questions.
- Split the plan into these nine lenses: product, UI/UX, frontend, backend, database, security, cloud/operations, cost, and usability/accessibility.
- Always create an architecture diagram with `archify` before implementation. Choose architecture for components/boundaries, workflow for user or deployment flow, sequence for request lifecycles, dataflow for pipelines, and lifecycle for state transitions. Validate it and report the artifact path and truthful validation status.
- Keep the first release small. Label every capability as `MVP`, `later`, or `explicitly excluded`.
- Do not invent providers, integrations, data retention rules, pricing, or security guarantees. Mark assumptions and verify drift-prone facts before presenting them as current.
- Pause at the plan boundary when a meaningful product, architecture, data, or external-service decision is still unresolved. Ask only the smallest set of questions that changes the plan.
- Once the plan is approved, implement in vertical slices. Each slice must have acceptance criteria, tests, and a short verification result.
- Keep agent-specific details behind adapters. If the product uses a controller such as T3 Code, model it as an integration boundary rather than coupling the entire app to it.

## Required planning output

Read [references/plan-template.md](references/plan-template.md) and fill it in. The result must include:

1. Product brief and user journeys
2. MVP, later, and excluded scope
3. The nine-lens plan
4. Architecture diagram reference and key data flows
5. Milestones, dependencies, risks, and verification strategy
6. Open decisions and the exact approval point before coding

## Architecture rule

Use the installed `archify` skill rather than drawing an informal text-only diagram. Keep the diagram readable, use a clear main path, show trust boundaries and external systems when relevant, and never claim visual review unless it was actually performed. Follow [references/architecture-checklist.md](references/architecture-checklist.md).

## Implementation handoff

When coding begins, convert the approved plan into small tasks ordered by dependency. Prefer a thin end-to-end slice over completing one technical layer in isolation. For every task, state:

- change and user-visible outcome
- files or modules likely affected
- test/acceptance criteria
- security and failure cases
- verification command or observation

Review the result against all nine lenses before handoff. Revisit the architecture diagram whenever a boundary, data store, integration, or deployment assumption changes.
