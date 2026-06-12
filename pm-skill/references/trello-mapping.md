# Trello Mapping

Use this reference only when the user explicitly chooses Trello, or when 萧何 recommends Trello and the user accepts it. Do not treat Trello as the default PM environment. Trello structure generation does not mean live Trello access exists.

## Mapping

| PM Skill Concept | Trello Concept | Notes |
| --- | --- | --- |
| Project | Board | Use the project name as the board name. |
| Milestone or workflow stage | List | Default to milestone lists unless the user prefers Kanban statuses. |
| Task | Card | One card per executable task. |
| Subtask | Checklist item | Keep checklist items action-oriented. |
| Priority, risk, type | Labels | Suggested labels: High Priority, Medium Priority, Low Priority, Risk, Discovery, Design, Build, Validation. |
| Start and due date | Card dates | Use only when known or user-approved estimates exist. |
| Context and acceptance | Card description | Include requirement link, goal, acceptance criteria, dependencies, and risk notes. |

## List Strategy

Default list strategy:

1. Requirement Clarification
2. Solution Design
3. MVP Build
4. Validation
5. Launch or Handoff

Use milestone lists when the project is delivery-focused.
Use status lists such as Backlog, Doing, Review, Done when the user wants day-to-day execution.

## Card Description Template

```markdown
Goal:
[what this task achieves]

Requirement source:
[requirement or milestone]

Acceptance criteria:
- [criterion]

Dependencies:
- [dependency]

Risks:
- [risk or none]

Notes:
[extra context]
```

## Import-Ready Structure

When no live Trello API access is available, output this structure instead of claiming an import:

```json
{
  "board": {
    "name": "Project Name",
    "description": "Short project summary"
  },
  "lists": [
    {
      "name": "Requirement Clarification",
      "cards": [
        {
          "name": "Confirm target user",
          "description": "Goal, context, acceptance criteria, dependencies, risks.",
          "labels": ["Discovery", "High Priority"],
          "start": "",
          "due": "",
          "checklist": ["Draft user segments", "Confirm primary segment"]
        }
      ]
    }
  ]
}
```

## Trello Environment Preflight

Before generating a live Trello board, list, card, checklist, or fallback Trello import files, follow User Choice First from `pm-environment-routing.md`:

1. If the user says they are already logged into Trello in browser/Chrome, or chooses browser-assisted access, request browser/Chrome approval directly and inspect only the official Trello session after approval. Do not start with the full ladder.
2. If the user chooses a Trello connector/plugin, check callable connectors first; if none are callable, request plugin/connector discovery or installation approval.
3. If the user chooses official OAuth/API, use the official authorization route when available; never ask for a password, API key, or token in chat.
4. If the user chooses export-only/manual mode, generate import-ready JSON/CSV/Markdown and clearly label it as fallback, not live Trello import.
5. If the user is unsure, run the Approval-First Access Ladder: callable Trello connector/plugin -> Trello connector discovery/install approval -> browser/Chrome login inspection -> official Trello OAuth/API -> import-ready JSON/CSV/Markdown fallback.
6. Confirm workspace, board create-vs-update behavior, list strategy, and due-date assumptions before creating cards.
7. Do not treat a selected Trello target as proof of Trello access.
8. If the chosen route fails or is declined, ask whether the user wants another route or export-only fallback.

## Live Integration Guardrails

- Do not ask for the user's Trello password.
- Do not put API keys or tokens in frontend code.
- Use a backend service, approved connector, browser-assisted route, or secure automation layer for live Trello API calls.
- Confirm the target board, workspace, list strategy, date assumptions, and create-vs-update behavior before creating cards.
- If authorization is unavailable, output the import-ready structure above and explain what connection would be needed for automatic sync.
- After import, report what was created and what was skipped.
