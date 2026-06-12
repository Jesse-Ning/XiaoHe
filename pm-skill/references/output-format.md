# PM Skill Output Format

Use this reference when producing a requirement draft, guided analysis update, final Word project plan, Gantt draft, or import-ready PM environment data.

## Output Weight Policy

Default to the lightest output that can move the workflow forward:

| Stage | Default Output | Use Word/DOCX Only When |
| --- | --- | --- |
| Conversation and clarification | Chat text | Never by default |
| Requirement draft | Markdown | User asks for a formal review doc |
| PM structure and task breakdown | Markdown table, JSON, CSV | User confirms a formal project plan is needed |
| PM environment handoff | JSON/CSV/Markdown import-ready structure | User needs a readable handoff document |
| Final confirmed plan | Markdown first, Word/DOCX if requested or confirmed | Formal delivery, sharing, archive, team handoff, or external review |

Do not generate Word/DOCX for every step. Word is a formal deliverable, not the default working format.

## Access Route Choice

Use this before the ladder when the user has selected a PM environment but has not selected how to access it.

```markdown
## PM 环境接入方式选择
目标环境:
[tool]

你想用哪种接入方式？

A. 浏览器/Chrome 辅助：你已经登录，我请求审批后检查并操作官方页面
B. Codex 插件/连接器：我先检测可调用连接器，必要时再请求搜索/安装审批
C. 官方 OAuth/API 或官方 App 授权：通过官方授权流程接入
D. 只生成可导入文件：JSON/CSV/Markdown，不做 live 写入
E. 不确定：请萧何推荐

选择后我只会请求对应路线的审批；只有 E 或不确定时，才使用优先级梯队。
```

## Approval-First Access Ladder

Use this only when no explicit access route was selected, the user chose "not sure", or a selected route is unavailable/declined and the user wants a recommendation.

```markdown
## PM 环境接入审批 / 优先级梯队

目标环境:
[tool]

优先级顺序:
1. 已安装/可调用插件或连接器
2. 插件/连接器发现与安装审批
3. 浏览器/Chrome 登录状态检查
4. 官方 App/连接器/OAuth/API 授权
5. 脚本/JSON/CSV/Markdown fallback

当前请求审批的步骤:
[callable plugin / plugin discovery-install / browser-chrome / oauth-api / script-file fallback]

批准后我会做:
- [specific action]

请选择:
A. 批准当前步骤
B. 跳过当前步骤，进入下一优先级
C. 停止 live 接入，只生成可导入文件

审批状态:
[not requested / requested / approved / skipped / declined / unavailable]

Fallback:
[import-ready structure / document-only / manual steps]

这一步是什么意思:
[plain-language explanation of whether this is live sync, browser-assisted setup, or fallback export]

生成文件说明:
- JSON: [automation/API structure, not a completed import]
- CSV: [spreadsheet/manual import helper]
- Markdown: [human-readable review/copy-paste version]
```


## Import-Ready File Explanation

Only produce JSON/CSV/Markdown fallback after the user chooses export-only, declines authorization, or no approved route exists. When producing these files, include this explanation after the file list:

```markdown
## 这些文件在做什么

这不是已经同步到 [PM tool]，而是生成了一套可导入/可复制的任务结构。

- JSON: 给自动化脚本、API 或以后正式接入用，保留 Board/List/Card/Checklist 的结构。
- CSV: 给表格查看或手动导入用，适合检查任务名称、状态、优先级和验收标准。
- Markdown: 给人阅读和复制粘贴用，适合先确认任务拆解是否正确。

下一步如果要真正写入 [PM tool]，需要先确认登录/授权/连接器/浏览器辅助方式。
```

## Requirement And Project Draft

```markdown
Pre-plan interview progress:
[answered_count]/5 questions answered


## Requirement And Project Draft v0.x

Original expression:
[user's words]

Current understanding:
[plain-language restatement]

Planning mode:
[MVP validation / full project delivery / exploration-clarification / unknown]

Execution context:
- Team size: [solo / pair / small team / larger team / unknown]
- Maker skill level: [beginner / AI-assisted beginner / intermediate / senior / no-code / designer / PM / mixed / unknown]
- AI usage mode: [AI-only / AI-assisted coding / human coding plus AI review / design-led plus engineering / unknown]
- Available or preferred tools: [known or unknown]
- Budget/funding constraints: [known or unknown]
- Timeline/events: [known or unknown]

Target PM environment:
[Word / Trello / Notion / Jira / Linear / GitHub Projects / Figma / Markdown / custom / unknown]

Access and sync mode:
[document-only / import-ready / browser-assisted / official connector/API / custom automation / unknown]

Access route choice source:
[user-selected / recommendation-needed / recommended / fallback / unknown]

Problem to solve:
[known or inferred]

Desired outcome:
[known or inferred]

Known constraints:
- [constraint]

Assumptions:
- [assumption, marked as unconfirmed]

Missing information:
- [question or missing field]

Deferred production questions:
- [detailed question to ask later, not before draft]

Recommended next decision:
[one decision or confirmation]

Confidence:
[low / medium / high]
```

## Final Word Project Plan

When document tools are available, create a DOCX with this structure. Use clear headings, short paragraphs, compact tables, and high readability.

```markdown
# Project Plan: [project name]

## 1. Executive Summary
[short readable summary]

## 2. Confirmed Requirement
[final requirement version]

## 3. Planning Mode
[MVP validation / full project delivery / exploration-clarification]

## 4. Execution Context
| Field | Value | Planning Impact |
| --- | --- | --- |
| Team size |  |  |
| Maker skill level |  |  |
| AI usage mode |  |  |
| Available/preferred tools |  |  |
| Budget/funding |  |  |
| Timeline/events |  |  |

## 5. PM Environment Decision
| Target | Why | Access Status | Sync/Import Method | Export/Deployment Shape |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |

## 6. Scope
In scope:
- [item]

Out of scope:
- [item]

## 7. Reuse Strategy
| Component | Decision | Reused Tool or Asset | Reason | Custom Work Needed | Reuse Confidence |
| --- | --- | --- | --- | --- | --- |
|  | reuse / integrate / template / model / build |  |  |  | low / medium / high |

Estimated project reuse rate: [0-100%]

## 8. Milestones
| Milestone | Goal | Deliverable | Start | Due | Acceptance |
| --- | --- | --- | --- | --- | --- |
| M1 |  |  |  |  |  |

## 9. Tasks
| ID | Task | Milestone | Owner Role | Priority | Dependency | Acceptance |
| --- | --- | --- | --- | --- | --- | --- |
| T1 |  | M1 |  | High |  |  |

## 10. Timeline Or Gantt Draft
[Mermaid Gantt or readable timeline]

## 11. Risks And Mitigations
| Risk | Severity | Why It Matters | Mitigation |
| --- | --- | --- | --- |
|  |  |  |  |

## 12. Open Questions And Assumptions
- [item]

## 13. Next Actions
- [next action]
```

## Structured Data Shape

```json
{
  "project": {
    "name": "",
    "summary": "",
    "status": "draft|confirmed",
    "planning_mode": "mvp_validation|full_delivery|exploration_clarification|unknown",
    "confidence": "low|medium|high"
  },
  "pre_plan_interview": {
    "max_questions": 5,
    "answered_count": 0,
    "progress_label": "预方案访谈 0/5",
    "answered_questions": [],
    "next_question": "",
    "deferred_production_questions": [],
    "unknown_concepts_explained": []
  },
  "requirements": {
    "original_expression": "",
    "confirmed_version": "",
    "target_users": [],
    "problem": "",
    "desired_outcome": "",
    "constraints": [],
    "assumptions": [],
    "open_questions": []
  },
  "execution_context": {
    "team_size": "solo|pair|small_team|larger_team|unknown",
    "maker_skill_level": "beginner|ai_assisted_beginner|intermediate|senior|no_code|designer|pm|mixed|unknown",
    "ai_usage_mode": "ai_only|ai_assisted_coding|human_code_ai_review|design_led_engineering|unknown",
    "available_tools": [],
    "preferred_tools": [],
    "budget_or_funding": "",
    "timeline_or_events": "",
    "planning_implications": []
  },
  "pm_environment": {
    "target": "word|trello|notion|jira|linear|github_projects|figma|markdown|csv|json|custom|unknown",
    "reason": "",
    "user_selected_access_route": "browser_chrome|callable_connector|plugin_discovery_install|official_oauth_api|script_file_fallback|custom|unknown",
    "route_choice_source": "user_selected|recommended|fallback|unknown",
    "recommendation_needed": false,
    "preflight_completed": false,
    "access_priority_ladder": ["callable_plugin_or_connector", "plugin_discovery_install", "browser_or_chrome_login", "official_oauth_api", "script_or_file_import_fallback"],
    "current_ladder_step": "",
    "step_approval_status": "not_requested|requested|approved|skipped|declined|unavailable",
    "available_surfaces": [],
    "login_or_authorization_status": "detected|not_detected|cannot_inspect|needs_user_approval|unknown",
    "access_status": "not_connected|logged_in_locally|connector_available|oauth_or_api_available|unknown",
    "sync_method": "document_only|import_ready|browser_assisted|official_connector_api|custom_automation|unknown",
    "authorization_required": false,
    "target_workspace_or_project": "",
    "create_or_update_mode": "create_new|update_existing|export_only|unknown",
    "import_ready_fallback": "",
    "export_shape": ""
  },
  "reuse_strategy": {
    "estimated_reuse_rate": 0,
    "summary": "",
    "decisions": []
  },
  "milestones": [],
  "tasks": [],
  "risks": [],
  "debug_log": []
}
```
