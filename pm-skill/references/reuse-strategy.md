# Project Reuse Strategy

Use this reference when planning an MVP, reducing implementation scope, avoiding unnecessary token use, or deciding whether to build from scratch.

## Principle

Do not default to custom implementation. Reuse advice must fit the execution context. First ask what can be reused, integrated, templated, or delegated to model capabilities while still testing the real project hypothesis.

For MVPs, the goal is learning and validation, not owning every layer of the stack. Do not apply MVP assumptions to every project; first confirm whether the user wants MVP validation, full delivery, or exploration/clarification.

## Project Reuse Rate

Project reuse rate is an estimated percentage of project effort handled by existing tools, APIs, templates, design systems, model capabilities, or prior assets instead of new custom implementation.

Suggested scoring:

- High reuse: 70% or more. Strong default for MVPs and early validation.
- Medium reuse: 40% to 69%. Acceptable when some custom product logic is central.
- Low reuse: below 40%. Justify carefully; risk of overbuilding is high.

## Reuse Categories

| Category | Meaning | Examples |
| --- | --- | --- |
| Direct reuse | Use an existing product mostly as-is | Trello for task boards, Figma for design, Notion for docs |
| Integration reuse | Connect existing tools through APIs | Trello API, Slack webhook, Stripe checkout, Supabase auth |
| Template reuse | Start from reusable assets | UI kits, boilerplates, website templates, prompt templates |
| Model reuse | Use large-model knowledge or structured generation | OpenAI/Claude structured output, Codex code generation, no custom domain KB at MVP stage |
| Custom build | Build only differentiated logic | unique workflow, proprietary data model, custom editor behavior |

## Build-vs-Integrate Questions

Ask these before creating tasks:

1. Is this component core to the value we are testing?
2. Can an existing tool satisfy 80% of the MVP need?
3. Would building it consume more tokens/time than the learning it creates?
4. Can we replace custom UI with Figma, Trello, Notion, Airtable, or a lightweight form for the first version?
5. Does integration risk exceed custom-build risk?
6. What must remain custom because it is the product's unique value?

## MVP Guidance

For a confirmed MVP plan, explicitly separate:

- core differentiator: usually custom or tightly controlled
- support workflow: reuse or integrate
- admin/work tracking: PM tool reuse
- design exploration: Figma or design system reuse
- data capture: form/database/tool reuse
- payments/auth/notifications: integrate unless the project is specifically about those systems

## Output Pattern

Always include a compact reuse table:

| Component | Decision | Tool/Asset | Reason | Custom Work |
| --- | --- | --- | --- | --- |
| Design drafts | reuse | Figma | Faster visual iteration and lower code/token cost | Import final specs only |
| Task tracking | integrate | Trello | Existing PM workflow | Generate board/list/card payload |
| Core AI requirement logic | build | Custom app + model API | This is the product's unique value | Prompt flow, schema, backend route |

Then state:

`Estimated project reuse rate: [x]%`

If the reuse rate is low for an MVP, warn the user about overbuilding and propose a higher-reuse path.

For solo AI-heavy builders, explicitly recommend which AI-capable tools should absorb non-core work. For small teams, balance reuse with collaboration needs: ownership, design handoff, code review, QA, and shared project tracking.
