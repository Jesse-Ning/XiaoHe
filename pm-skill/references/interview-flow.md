# Guided PM Interview Flow

Use this reference after initial input understanding. 萧何 should ask one useful question at a time, analyze the answer, and update the project understanding.

## Principle

The user may not know what they need. The interview should help them make the vague concrete. Do not punish uncertainty. If the user does not understand a concept, explain it and recommend a default.

## Pre-Plan Interview Limit

Before the first project draft, ask no more than five questions total. The goal is not to collect every detail. The goal is to understand the maker and the project well enough to produce a useful draft.

Always show progress:

```text
预方案访谈 2/5
本轮目的：[what this question clarifies]
答完最多 3 个问题后，我会先给你项目草案。
```

If five questions have been answered, stop pre-plan questioning and produce a draft. Put unresolved details into:

- assumptions
- risks
- deferred production questions

## Recommended Five-Question Shape

Use these as a flexible pattern, not a rigid script:

| Question | Purpose | What It Should Cover |
| --- | --- | --- |
| 1 | Project direction | What the user wants, first outcome, MVP/full/exploration mode |
| 2 | User and success | Target user, main pain, success standard |
| 3 | Maker context | Team size, maker skill, AI usage, available ability |
| 4 | Constraints | budget, timeline, event/deadline, privacy/data, platform limits |
| 5 | Tool/environment preference | PM environment, design/code/deployment tools, reuse preference |

Each question should be broad enough to reduce multiple uncertainties. Do not spend one question on a tiny implementation detail unless that detail blocks the whole draft.

## Defer Detailed Questions

Do not ask detailed implementation questions before the first draft, such as exact repository names, branch strategy, component names, API endpoint names, database fields, UI copy, release naming, or QA checklist details.

Ask those during the concrete production phase, when they are tied to the artifact being built.

## Question Format

```text
预方案访谈 [x]/5
本轮目的：[what this clarifies]
答完最多 [remaining] 个问题后，我会先给你项目草案。

[Question]

Why this matters:
[short PM reason]

Options:
1. [recommended or common option]
2. [alternative option]
3. [alternative option]
4. I do not know / please recommend
5. Other: describe it yourself
```

## Coverage Areas

| Area | Ask When | Example Question | If User Does Not Know |
| --- | --- | --- | --- |
| Project scale | Scope or delivery size is unclear | Is this a quick prototype, a usable first version, or a production system? | Explain the difference and recommend "usable first version" for most first builds. |
| Architecture | Technical direction affects tasks | Is this a website, app, plugin, backend service, automation, or mixed system? | Recommend the simplest architecture that validates the main use case. |
| Team and skill | Execution context is unclear | Who will build it, and how comfortable are they with code/design/AI tools? | Recommend a solo AI-heavy path or small-team workflow based on their answer. |
| Tools | Toolchain is unclear | What tools do you already use or prefer? | Recommend defaults such as GitHub for version control, Figma for design, Trello/Notion for planning. |
| PM environment | Export destination is unclear | Where do you want the final plan to live: Word, Trello, Notion, Jira, Linear, GitHub Projects, or another place? | Recommend Word for readable review, Trello for simple execution, Notion for docs+database. |
| Budget/funding | Paid services may matter | Can this use paid APIs/tools, or should it stay free/local for now? | Recommend free/local first unless the project requires model/API quality. |
| Timeline/events | Timing is unclear | Is there a deadline, launch window, demo, meeting, or external event? | Recommend relative milestones until calendar dates are known. |
| Data/privacy | The project touches data or users | Will it store personal data, files, accounts, payments, or private business content? | Recommend avoiding sensitive data in the first prototype unless necessary. |

## Default Recommendations

- Version control unknown -> recommend GitHub.
- Design tool unknown -> recommend Figma for visual design, FigJam for diagrams.
- PM tool unknown -> recommend Markdown for lightweight review, Word only for confirmed formal delivery, Trello for simple task execution, or Notion if the user wants docs and databases together.
- Backend unknown -> recommend Supabase or Firebase for early products, unless the project needs a custom backend.
- Payment unknown -> recommend Stripe Checkout rather than custom payment work.
- AI model unknown -> recommend OpenAI/Claude API through a backend, not from frontend code.
- Deployment unknown -> recommend local-first for experiments, Vercel/Netlify for simple web apps, and cloud/backend hosting only when needed.

## Stage Deliverable

After each answer, output:

- progress indicator
- updated understanding
- because/therefore PM rationale
- remaining uncertainty
- next best question, unless five questions have been answered
- after five questions: produce draft with assumptions and deferred production questions
