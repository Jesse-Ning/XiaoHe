# PM Environment Routing

Use this reference when the user wants the project plan exported, deployed, or structured for a PM environment. Do not default to Trello.

## Selection Rule

Ask the user where they want to manage the project. If they already named a target environment, use it. If they do not know, recommend based on project style and execution context.

Separate the user's preferred environment from the chosen access route and from the current ability to write into that environment. A plan can always be generated, but live synchronization requires user-approved access.

User choice has priority. If the user has already selected a safe access route, do not override it with the default recommendation ladder.

## User Choice First

Use the user's explicit access route before recommending another route.

Examples:

- "I already opened Trello and logged in with Chrome" -> browser/Chrome route.
- "Use the Trello connector/plugin" -> callable connector or plugin discovery route.
- "Use official authorization/API" -> official connector/OAuth/API route.
- "Just give me files" -> export-only/import-ready route.
- "I do not know what to use" -> recommendation mode and Access Ladder.

If the target environment is known but the access route is unknown, ask the Access Route Choice. If both are unknown, first recommend the target environment, then ask the Access Route Choice.

## Access Route Choice

Ask this once when the PM environment is known but the access route is not:

```text
你已经有明确想用的接入方式吗？

A. 我已经登录浏览器/Chrome，想用浏览器辅助
B. 我想用 Codex 插件/连接器
C. 我想用官方 OAuth/API 或官方 App 授权
D. 我只想生成可导入文件，不做 live 写入
E. 我不确定，请萧何推荐

我会按你选择的方式请求对应审批；只有选择 E 或你不确定时，我才会启动优先级梯队。
```

Route mapping:

- A -> request browser/Chrome approval and inspect only the official target site/app after approval.
- B -> check callable connectors first; if none, request plugin/connector discovery or installation approval.
- C -> use official app/connector/OAuth/API authorization if available; never ask for passwords in chat.
- D -> generate import-ready JSON/CSV/Markdown or document-only output.
- E -> run the Approval-First Access Ladder and explain the recommendation.

## Approval-First Access Ladder

Use this ladder only when the user did not choose an access route, chose "not sure", asks for a recommendation, or the chosen route is unavailable/declined and the user wants another route. If the user selected a route, use the one-step approval gate for that route instead.

When ladder mode is used, the first output in this phase must include a visible, user-readable approval request and ordered access ladder. Do not generate fallback files first. Do not merely say "I did the preflight." The user must be able to approve or decline each step before it happens.

```text
PM 环境接入审批 / 优先级梯队
目标环境：[tool]

我会按这个顺序检测，每一步都单独请求 Codex/用户审批：
1. 插件/连接器优先：先看当前是否已有可调用的官方插件或连接器。
2. 插件发现/安装：如果没有可调用插件，再请求是否允许搜索/安装精确匹配的插件或连接器。
3. 浏览器/Chrome：如果插件路线不可用，再请求是否允许检查官方网页中的登录状态。
4. 官方 OAuth/API：如果需要正式授权，再请求是否允许走官方 App/连接器/OAuth/API 授权。
5. 脚本/文件导入：以上都不可用或你不授权时，才生成 JSON/CSV/Markdown fallback。

当前我准备请求的下一步审批：[step]
批准后我会做：[specific next action]
不批准时我会：[move to next step or fallback]
```

Stop after showing this ladder/request unless the user has already clearly approved the next step in the same turn.

After the user approves the current ladder step, inspect only that step, then report the result before moving to the next step:

- Step 1, callable plugin/connector: check whether a relevant connector/app/tool is already callable in the current tool list. If it is callable, prefer it over browser automation.
- Step 2, plugin discovery/install: if tool discovery is available, use it to search for a matching connector/plugin only after the user approves plugin/connector detection. If no callable connector exists and the user explicitly approved plugin/connector installation, use the platform-approved install flow only for an exact matching connector/plugin. Do not install adjacent tools.
- Step 3, browser/Chrome: if plugin routes are unavailable or declined, and browser or Chrome session control is available and approved, inspect whether the user is already logged in on the official site.
- Step 4, official OAuth/API: if a connector or official API/OAuth route is available and approved, use it rather than asking for passwords or tokens in chat.
- Step 5, script/file fallback: only generate JSON/CSV/Markdown or script-import structures when higher-priority routes are unavailable, declined, or not approved.
- If no inspection surface exists, say `无法检测当前登录状态` and explain the exact missing surface.
- Never say the user is logged in, connected, or authorized unless it was actually detected.
- Never create live PM items before the approval request, ladder step, and preflight result are shown.
- Never jump to a lower-priority step without reporting why higher-priority steps were unavailable, declined, or failed.
- Never open, navigate, authorize, connect, install, search plugins/connectors, generate fallback files, or write through a browser, app connector, OAuth/API, CLI, or live PM tool before the user approves that exact access path or chooses export-only fallback.
- The user should enter credentials only in the official browser/app/OAuth UI. Do not ask the user to paste passwords, API keys, or tokens into chat.
- If approval is declined, unclear, or unavailable, use import-ready/manual fallback only.
- Never say `已做预检` unless the visible preflight table/result is included in the same response.
- If producing files instead of live sync, explicitly label them as `可导入结构 / fallback`, not as completed PM-tool import.
- After generating import-ready files, explain each file in plain language: JSON for automation/API mapping, CSV for spreadsheet/manual import, Markdown for human review/copy-paste.

## Per-Step Codex Approval Gate

This gate happens before each environment inspection step and before fallback file generation. If the user selected a route, show only that route approval. If recommendation/ladder mode is needed, show the ladder and request approval for exactly one next step:

```text
PM 工具接入审批
目标环境：[tool]
当前梯队步骤：[callable plugin / plugin discovery-install / browser-chrome / oauth-api / script-file fallback]
我要做什么：[detect callable connector / search or install plugin / inspect login / authorize OAuth / create fallback files]
会读取或写入什么：[tool list/browser session/workspace/project/board/database/repository/file]
风险与边界：[no passwords requested, user can stop, fallback available]
你可以选择：
A. 批准当前步骤
B. 跳过当前步骤，进入下一优先级
C. 停止 live 接入，只生成可导入文件
```

Proceed only after the user approves the current step or chooses to skip/fallback. If a step requires Codex tool approval, trigger that approval only for the approved step. If the user chooses browser-assisted access, open or inspect the official site/app only after approval and let the user log in directly. If the user chooses plugin/connector detection, search available/current connectors after approval, then request installation/authorization only through the platform-approved flow. If the user chooses connector/OAuth access, use the official app authorization flow when available. If the user chooses export-only or no approved route exists, produce import-ready JSON/CSV/Markdown and explain the manual path.

## Access And Sync Rule

Before exporting, importing, or deploying to any PM environment, identify:

- target environment: Trello, Notion, Jira, Linear, GitHub Projects, Figma/FigJam, Word, Markdown, CSV/JSON, or custom
- access status: not connected, user logged in locally, connector available, OAuth/API token available, or unknown
- sync method: document-only, import-ready structure, browser-assisted setup, official connector/API sync, or custom automation
- required confirmation: workspace/account, board/project/database/repository/file, list/status strategy, date assumptions, create-vs-update behavior

Never ask for the user's account password. If live access is missing, output an import-ready structure and tell the user what authorization, connector, browser session, or API/OAuth route would be needed for automatic sync. Also explain that the generated files do not mean the PM tool has already been updated.

## Tool Routing

| User Preference or Project Type | Recommended Environment | Output Shape |
| --- | --- | --- |
| Wants a readable plan first | Word document | DOCX project plan with clear headings, tables, risks, and next actions |
| Solo builder wants simple execution | Trello | Board -> lists -> cards -> checklists |
| Wants docs and databases together | Notion | Pages, databases, status fields, owner fields |
| Engineering-heavy team | Jira | Epics, stories, tasks, bugs, sprints |
| Product/engineering team with fast issue tracking | Linear | Projects, milestones, issues, cycles |
| Code-centric project | GitHub Projects | Milestones, issues, labels, project fields |
| Design-first exploration | Figma or FigJam | Frames, flows, diagrams, design tasks |
| Wants to import elsewhere | CSV or JSON | Generic structured export |
| Unknown preference | Ask first, then recommend | Word review document plus one execution target |

## Sync Modes

| Mode | When To Use | Output Or Action |
| --- | --- | --- |
| Document-only | User only wants to review the plan | Word or Markdown plan |
| Import-ready | No live access or user wants manual control | Tool-specific JSON/CSV/Markdown structure |
| Browser-assisted | User approves browser/Chrome use, then login is inspected in the official session; login must not be assumed | Create or update items through the user's active session after approval |
| Official connector/API | User approves the app/connector/OAuth/API route and authorization is available | Create/update items through approved API calls after approval |
| Custom automation | User has a custom environment | Stable JSON/CSV plus integration notes |

## Deployment Or Export Guardrails

- Do not claim live import unless the connector, browser action, or tool/API call actually succeeds.
- Do not treat a selected target environment as proof of access.
- If the user selected an access route earlier, honor that route first; still request approval and detect access status before execution.
- If no access route was selected, ask the Access Route Choice or use the ladder only when the user is unsure.
- Ask for the target workspace/account/project when needed.
- Ask whether the user wants create-new behavior, update-existing behavior, or export-only behavior.
- Keep API keys and tokens out of frontend code and documents.
- For commercial products, use a secure backend or approved connector/OAuth flow rather than storing credentials in prompts, documents, or client-side code.
- Preserve traceability from requirement -> milestone -> task -> PM tool item.
- For custom exports, include stable IDs so the user can re-import or update later.

## Generic Export Shape

```json
{
  "target_environment": "trello|notion|jira|linear|github_projects|figma|word|markdown|csv|custom",
  "access": {
    "user_selected_access_route": "browser_chrome|callable_connector|plugin_discovery_install|official_oauth_api|script_file_fallback|custom|unknown",
    "route_choice_source": "user_selected|recommended|fallback|unknown",
    "recommendation_needed": false,
    "status": "not_connected|logged_in_locally|connector_available|oauth_or_api_available|unknown",
    "sync_method": "document_only|import_ready|browser_assisted|official_connector_api|custom_automation",
    "authorization_required": true,
    "fallback": "import_ready_structure"
  },
  "project": {
    "name": "",
    "summary": ""
  },
  "sections": [],
  "milestones": [],
  "tasks": [],
  "risks": [],
  "assumptions": []
}
```
