# Debug Log

Use this reference when the user asks for debug, debuglog, logs, trace, workflow visibility, why a question was asked, or because/therefore rationale.

## Principle

Debug logs are for auditability, not private chain-of-thought. Show concise decision records that explain what was observed, what decision was made, why it was made, and what happens next.

Do not output long hidden reasoning. Do not claim certainty when the decision is based on inference.

## Log Levels

| Level | Use When | Output |
| --- | --- | --- |
| off | User did not ask for debug | No debug log. |
| summary | User asks for debug or why | One compact table with the important decisions. |
| verbose | User explicitly asks for detailed debug | More entries, still concise and audit-style. |

Default to summary when debug is requested.

## Required Fields

| Field | Meaning |
| --- | --- |
| Step | Stable ID such as D1, D2, D3. |
| Workflow Stage | PM Skill stage, such as Understand Inputs or Evaluate Project Reuse Rate. |
| Observed Input | User-provided text, attached material, or visible missing information. |
| Decision | The PM decision or next question. |
| Because | Concise reason. |
| Therefore | Consequence for the plan, question, or output. |
| Confidence | low, medium, or high. |
| Next Action | What should happen next. |

## Markdown Template

```markdown
## Debug Log

| Step | Workflow Stage | Observed Input | Decision | Because | Therefore | Confidence | Next Action |
| --- | --- | --- | --- | --- | --- | --- | --- |
| D1 |  |  |  |  |  | low / medium / high |  |
```

## JSON Shape

```json
{
  "debug_log": [
    {
      "step_id": "D1",
      "workflow_stage": "Determine Execution Context",
      "observed_input": "User did not specify team size or tools.",
      "decision": "Ask one execution-context question before task breakdown.",
      "because": "Team size and AI usage change the project plan, reuse strategy, and task granularity.",
      "therefore": "Do not finalize milestones until execution context is known or marked as an assumption.",
      "confidence": "high",
      "next_action": "Ask who will build it and what tools they expect to use."
    }
  ]
}
```

## Good Debug Entry

| Step | Workflow Stage | Observed Input | Decision | Because | Therefore | Confidence | Next Action |
| --- | --- | --- | --- | --- | --- | --- | --- |
| D2 | Evaluate Project Reuse Rate | User says solo builder using AI. | Recommend Figma and Trello reuse before custom editor/admin tooling. | Non-core tooling should not consume early MVP effort. | Custom work should focus on the core AI requirement workflow. | medium | Confirm preferred tools and output format. |

## Avoid

- Long private reasoning.
- Vague entries such as "I thought about it."
- Unlabeled guesses.
- Debug logs that replace the actual stage deliverable.
