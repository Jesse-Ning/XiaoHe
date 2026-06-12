# Execution Context

Use this reference when the project plan depends on who will execute, skill level, AI usage mode, tools, collaboration model, or available time.

## Why It Matters

The same requirement needs different project plans depending on the execution context.

A solo AI-heavy builder needs tool reuse, small verifiable tasks, and clear checkpoints.
A small team needs ownership, handoffs, review gates, shared artifacts, and coordination.
A hand-coded project needs stronger specs, interfaces, QA, and delivery discipline.

## Required Fields

Capture these fields before detailed tasking when they are unknown:

| Field | Options | Planning Impact |
| --- | --- | --- |
| Team size | solo, pair, small team, larger team, unknown | Determines ownership, handoff, and communication overhead. |
| Maker skill level | beginner, AI-assisted beginner, intermediate, senior, no-code, designer, PM, mixed, unknown | Determines task granularity, technical assumptions, and review needs. |
| AI usage mode | AI-only, AI-assisted coding, human coding plus AI review, design-led plus engineering, unknown | Determines token strategy, tool reuse, verification, and custom-build risk. |
| Available tools | Codex, Claude, Cursor, Figma, Trello, Notion, GitHub, Supabase, Airtable, Stripe, other | Determines reuse path and integration plan. |
| Time capacity | hours per week, deadline, cadence, unknown | Determines milestone size and schedule realism. |

## Planning Patterns

### Solo Builder, Mostly AI

Optimize for:

- high reuse rate
- AI-capable tools for non-core work
- small tasks that can be completed and verified quickly
- explicit prompts, schemas, and acceptance checks
- low setup burden

Recommend tools when appropriate:

- Figma for design exploration and editable prototypes
- Trello for task tracking
- Notion or Markdown for requirements
- Supabase or Firebase for backend primitives
- Stripe Checkout for payments
- OpenAI/Claude APIs for model reasoning
- Codex/Cursor for code generation and refactoring

Avoid:

- building internal versions of mature tools
- large custom admin systems
- complex team ceremonies
- vague tasks without verification steps

### Small Team With Design And Code

Optimize for:

- clear role ownership
- design-to-dev handoff
- API/interface contracts
- sprint or milestone planning
- review and QA gates
- shared PM board

Include:

- owner role per task
- dependencies between design, engineering, and QA
- acceptance criteria
- review points
- risks around coordination and integration

### Hand-Coded Or Production-Grade Team

Optimize for:

- architecture decisions
- code review
- testing strategy
- deployment workflow
- documentation
- operational risk

Do not over-compress into MVP mode unless the user asks for validation.

## Question Pattern

Ask one compact question:

```text
Who will build this first version, and what tools do you expect to use?

Options:
1. Just me, mostly using AI tools
2. Just me, mostly hand-coding
3. Small team: design + development
4. Existing product/engineering team
5. Other: describe team, skill level, and tools
```

Then adapt the plan accordingly.
