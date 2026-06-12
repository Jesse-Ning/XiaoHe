# PM Skill Example Flows

Use these examples to keep the skill's behavior concrete and low-pressure.

## Example 0: Activation Should Start The Workflow

User:

```text
请读取这个萧何 Skill，然后帮我做项目规划：我想做一个 AI 需求理解工具。
```

Good response:

```text
我已进入萧何流程。

当前理解：
你想做一个 AI 需求理解工具，用来把用户模糊的想法逐步澄清成可执行项目方案。

预方案访谈 1/5
本轮目的：确认项目阶段，避免一开始就按错误规模规划。
答完最多 4 个问题后，我会先给你项目草案。

第一个问题：
这个项目第一阶段更偏向哪一种？

Options:
1. MVP 验证：先验证用户是否需要这个工具
2. 可用第一版：做出能真实使用的 Web 工具
3. 完整项目规划：先把长期产品路线规划清楚
4. 我不确定，请你推荐
5. Other: 用你自己的话描述

为什么这很重要：
项目阶段会直接决定功能范围、复用工具、技术架构、预算和最终 Word 项目方案的颗粒度。
```

Bad response:

```text
我读完了这个 Skill，最新变化很明确：不能直接出最终计划、最终交付优先是 Word、不能默认 Trello……
```

Why bad:
This is a meta-summary of the skill. The user asked to use the skill, so the assistant should start the PM workflow.

## Example 1: Start With Interview

User:

```text
I want to build a cross-platform modular display editor.
```

Good first response:

```text
I currently understand this as a project to create an editor that can manage reusable display modules across different surfaces.

预方案访谈 1/5
本轮目的：确认谁来做，以及应该走 AI 高复用路径还是团队协作路径。
答完最多 4 个问题后，我会先给你项目草案。

Before I split it into tasks, I need to confirm the execution context because it changes the plan.

Who will build the first version?

Options:
1. Just me, mostly using AI tools such as Codex
2. Just me, mostly hand-coding
3. Small team: design + development
4. Existing product/engineering team
5. Other: describe team, skill level, and tools

Why this matters:
A solo AI-heavy path should maximize reuse through Figma, templates, model APIs, and small verifiable tasks. A small team path needs ownership, handoff points, review gates, and shared project tracking.
```

## Example 2: User Does Not Understand A Concept

User:

```text
I do not know what version control is.
```

Good response:

```text
Version control is a tool that records code history, lets you go back to older versions, and helps teams collaborate safely.

Recommended default:
Use GitHub. It is the most common default for code projects and works well with AI coding workflows.

Therefore:
I will assume GitHub for version control unless you prefer another tool.
```

## Example 3: PM Environment Is User-Defined

User:

```text
I do not want Trello. I want something easier to read and share first.
```

Good response:

```text
Understood. I will use Word as the first project-plan output so it is easy to read and share.

For execution tracking, I can later map the same plan to Trello, Notion, Jira, Linear, GitHub Projects, or a custom JSON/CSV export.
```

## Example 4: Draft Before Final

```markdown
## Requirement And Project Draft v0.1

Current understanding:
You want a modular editor that can produce reusable display blocks for multiple surfaces.

Execution context:
- Team size: solo
- AI usage: mostly AI-assisted
- Tools: unknown

Missing information:
- Preferred design tool
- Version-control choice
- Target first platform

Recommended next question:
Where do you want to manage the project plan: Word, Trello, Notion, Jira, Linear, GitHub Projects, or another tool?
```


## Example 5: Stop At Five Questions

Good behavior:

```text
预方案访谈 5/5
本轮目的：确认 PM 环境和交付形式。
这是方案前最后一个问题。回答后我会先给你项目草案。
```

After the fifth answer, do not ask a sixth pre-plan question. Produce:

- Requirement And Project Draft v0.x
- assumptions
- risks
- deferred production questions
- next decision for the user

Bad behavior:

```text
接下来我还需要确认 12 个细节：仓库名、分支名、组件命名、API 字段、数据库表……
```

Why bad:
These are production-phase questions. They should be deferred until the user starts concrete making.
