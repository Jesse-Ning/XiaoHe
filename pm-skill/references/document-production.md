# Document Production Tool

This is an internal reference for `pm-skill`, not a standalone skill. Use it only when Xiaohe reaches a confirmed formal document-output phase: Word project plan, requirement summary, PM handoff doc, PM environment import guide, commercial planning note, debug-log explanation, or Skill说明文档. Do not use it for every intermediate workflow step.

## Role Boundary

- Xiaohe PM owns requirement thinking, project planning, risks, milestones, tasks, reuse, and PM environment decisions.
- This document-production tool owns formal document structure, readability, Word/Markdown formatting, and document QA.
- Word/DOCX is reserved for confirmed formal deliverables. Intermediate drafts should usually stay in chat or Markdown.
- Do not invoke this reference directly before the PM workflow has produced content to document.
- Do not invent project facts to make the document look complete. Mark assumptions and open questions clearly.
- Do not claim live tool import or deployment in a document unless the PM workflow has confirmed access and the action actually succeeded.

## Document Workflow

1. Identify the document purpose: project plan, requirement summary, PM handoff, tool-import guide, commercial note, debug explanation, or Skill说明文档.
2. Identify the reader: user/founder, solo builder, small team, investor, PM operator, developer, designer, or future AI agent.
3. Gather source truth: user request, Xiaohe draft, confirmed plan, structured task data, PM environment routing, debug log, and attachments.
4. Choose the reading mode:
   - Executive brief: short, decision-focused, readable in a few minutes.
   - Operating plan: milestones, tasks, owners, risks, and next actions.
   - Reference guide: durable rules, workflow, schemas, and examples.
   - Handoff doc: what changed, what to do next, who owns what, and what is blocked.
   - Debug explanation: concise decision log with evidence, because/therefore, confidence, and next action.
5. Draft structure before formatting:
   - Start with a short summary and the reader's next decision.
   - Use headings that answer real questions, not decorative titles.
   - Use tables only for comparable repeated data.
   - Use bullets or numbered steps for actions, checks, and workflows.
   - Use callouts for warnings, assumptions, or recommendations.
6. Create the artifact:
   - If DOCX/Word tools are available, use document tooling to create or edit the DOCX.
   - If DOCX creation is unavailable, output Word-ready Markdown and state what is needed to produce the DOCX.
   - For Chinese documents, prefer Microsoft YaHei or another readable Chinese font when the document tool allows it.
   - Avoid Word fields such as PAGE, NUMPAGES, and STYLEREF unless the user explicitly asks for them.
7. QA before delivery:
   - Reopen or structurally inspect the generated DOCX when possible.
   - Check headings, paragraph count, table count, expected keywords, and absence of broken field codes.
   - Render and inspect pages when LibreOffice/soffice is available through the Documents workflow.
   - If visual rendering is unavailable, state that structural QA passed but visual render QA could not be completed.

## Source-To-Document Contract

| Source | What To Extract | What Not To Invent |
| --- | --- | --- |
| User's original request | wording, intent, constraints | unstated goals |
| Xiaohe draft | current understanding, assumptions, risks | final confirmation |
| Xiaohe final plan | confirmed requirement, milestones, tasks | extra scope |
| PM environment routing | target tool, access status, sync method | live import success |
| Debug log | observable evidence, summarized rationale | hidden chain-of-thought |
| Attachments | facts, examples, constraints | unsupported conclusions |

If a field is missing, mark it as unknown or assumption. Do not hide gaps.

## Recommended Document Shapes

### Skill说明文档

1. Document purpose
2. What the skill is
3. What the skill is not
4. When to use it
5. Inputs it can read
6. Core workflow
7. Outputs and artifacts
8. Tool/environment access rules
9. Debug/logging behavior
10. Limitations
11. What is needed to turn it into a deployable agent

### Project Plan

1. Executive summary
2. Confirmed requirement
3. Planning mode
4. Execution context
5. Scope and non-scope
6. Reuse strategy and project reuse rate
7. Milestones and deliverables
8. Task breakdown
9. Timeline or Gantt draft
10. Risks and mitigations
11. PM environment decision and access status
12. Open questions and assumptions
13. Next actions

### PM Environment Import Guide

1. Target environment
2. Why this environment fits
3. Access status
4. Sync method
5. Required authorization or connector
6. Create-new vs update-existing behavior
7. Import-ready structure
8. Manual fallback steps
9. What was or was not actually created

## Readability Rules

- Start with what the reader should understand or decide next.
- Keep paragraphs short; split dense explanation into headings, bullets, or tables.
- Use numbered steps for sequence.
- Use checklists for validation and next actions.
- Use tables for repeated comparable rows: tasks, risks, milestones, decisions, access states.
- Avoid large tables with paragraph-length cells. Convert them to sections or bullets.
- Keep section names concrete.
- Use consistent Xiaohe PM terms: requirement, assumption, risk, milestone, deliverable, task, PM environment, access status, sync method.

## Table Patterns

### Decision Table

| Decision | Current Choice | Reason | Confidence | Needs User Confirmation |
| --- | --- | --- | --- | --- |
|  |  |  | low/medium/high | yes/no |

### Risk Table

| Risk | Severity | Why It Matters | Mitigation | Owner/Next Step |
| --- | --- | --- | --- | --- |
|  | low/medium/high |  |  |  |

### Task Table

| ID | Task | Milestone | Owner Role | Priority | Dependency | Acceptance |
| --- | --- | --- | --- | --- | --- | --- |
| T1 |  | M1 |  | High |  |  |

### Access Table

| Environment | Access Status | Sync Method | Authorization Needed | Fallback |
| --- | --- | --- | --- | --- |
|  | not connected / logged in locally / connector / OAuth/API / unknown | document-only / import-ready / browser-assisted / API / custom | yes/no |  |

## DOCX Production Notes

- Use real headings instead of bold body paragraphs.
- Use real Word tables with stable column widths.
- Use readable Chinese fonts when the document is Chinese.
- Avoid decorative complexity unless it improves scanning.
- Avoid Word fields such as PAGE, NUMPAGES, STYLEREF, and fldSimple unless explicitly needed.
- Keep title, headings, table captions, and footer labels visually consistent.
- Do not include raw tool logs unless the user asks for debug appendices.

## Structural QA Checklist

- Reopen the DOCX with a document library when possible.
- Confirm expected headings exist.
- Confirm expected keywords exist: requirement, assumption, risk, next action, PM environment, access status.
- Count paragraphs, tables, and images to detect empty or broken output.
- Inspect document XML for unwanted field codes if applicable.
- Render with the Documents workflow when LibreOffice/soffice is available.
- If rendering is unavailable, clearly say visual render QA could not be completed.

## Xiaohe-Specific Guardrails

- A Word document can describe a PM environment structure without claiming it was synced.
- If the selected PM tool is not authorized, include an import-ready fallback.
- Never ask for account passwords in a document.
- Keep "what has been decided" separate from "what still needs user confirmation".
- For commercial or agentization docs, separate current Skill behavior from future Agent requirements.
