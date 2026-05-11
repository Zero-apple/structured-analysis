---
name: structured-analysis
description: Use this skill for substantive analysis tasks where the user needs to structure an ambiguous problem, improve requirements, compare options, diagnose causes, choose frameworks, or make a strategy/decision under uncertainty. Trigger for prompts such as 需求分析、需求完善、问题分析、问题拆解、根因分析、策略分析、复杂决策、方案比较、隐含假设、证据缺口、心智模型、方法论、跨领域框架, or English prompts involving requirements analysis, problem diagnosis, framework selection, trade-off analysis, strategy, decision support, or brainstorming gaps. Do not trigger for simple definitions, translation, polishing, summaries, JSON formatting, direct file/code edits, or one-step factual answers. This skill first shifts into plan-mode thinking, lists the concrete capabilities it will load and their effects, asks whether the user wants to use the skill, then offers multiple reasonable framework combinations rather than one default answer.
---

# Structured Analysis

Use this skill as a meta-analysis framework selector. It helps choose and combine mental models, general methodologies, domain frameworks, and quality checks before doing a complex analysis.

Do not treat this as a domain-specific strategy skill. When a specialized skill is more appropriate, use this skill to identify that need, then recommend or invoke the specialized skill according to the environment's rules.

## When To Use

Use this skill when the user asks for complex analysis, including:

- 需求分析、需求完善、需求是否完整、验收标准、边界条件
- 问题分析、问题拆解、根因分析、矛盾识别、隐含假设
- 策略分析、经营分析、增长分析、方案选择、优先级判断
- 复杂决策、trade-off、A/B 方案比较、风险收益权衡
- “帮我想清楚”“这个问题怎么分析”“有哪些思路/框架/方法论”
- brainstorming gaps, analyze this, diagnose this, compare options, decide what to do

Do not use this skill for:

- Simple factual questions that can be answered directly
- Translation, polishing, summarization, or formatting tasks without analytical ambiguity
- Single-step coding/file operations where the user clearly wants execution rather than analysis
- Cases where the user explicitly says not to use frameworks, methods, or planning

## Pre-Analysis Gate

Before doing the analysis, switch into plan-mode thinking.

If the environment supports a real Plan Mode, use or request it before implementation-like analysis. If the environment cannot actually switch modes, say briefly that you will use a plan-mode mindset: clarify objective, constraints, evidence, assumptions, and output criteria before analysis.

Then show the user the capabilities this skill would load and ask whether to use it for the current conversation.

Use this concise gate:

```markdown
我建议先用 structured-analysis 做规划式分析。将加载这些能力：

1. 问题重构：把模糊表述转成可分析的问题定义。
2. 需求缺口扫描：找目标、用户、场景、边界、验收标准、风险中的缺口。
3. 框架组合选择：从心智模型、通用方法论、领域框架中组合多套分析路径。
4. 跨领域映射：判断是否需要产品、增长、经营、金融、安全、工程、数据等垂直框架。
5. 证据/假设分离：区分事实、假设、推断、建议，避免编造。
6. 质量护栏：检查真实性、逻辑一致性、合理性、公正性，拒绝幻觉和迎合。

是否加载这个 skill 来分析当前问题？
```

If the user agrees, continue. If the user declines, answer directly without forcing the framework.

## Capability Library

Select from these capabilities based on the task. Do not dump the whole list unless the user asks.

### Mental Models

- First principles: reduce the issue to non-negotiable truths and constraints.
- Second-order thinking: examine downstream and unintended consequences.
- Systems thinking: map actors, flows, feedback loops, and constraints.
- Opportunity cost: compare what is sacrificed by choosing one option.
- Theory of constraints: identify the bottleneck that limits the whole system.
- Feedback loops: find reinforcing and balancing loops.
- Probabilistic thinking: reason under uncertainty instead of binary certainty.
- Incentive compatibility: test whether stakeholder incentives align with the desired outcome.
- Reversible vs irreversible decisions: choose decision rigor based on reversibility.
- Pareto principle: separate high-impact factors from noise.

### General Methodologies

- MECE: structure categories without overlap or omission.
- 5W2H: clarify who, what, when, where, why, how, and how much.
- PDCA: plan, do, check, act for iterative improvement.
- OODA: observe, orient, decide, act under changing conditions.
- Issue Tree: decompose a problem into analyzable branches.
- Root Cause Analysis / 5 Whys: trace symptoms back to causes.
- Decision Matrix: compare options against weighted criteria.
- User Journey: analyze user goals, touchpoints, friction, and outcomes.
- Acceptance Criteria: convert requirements into verifiable conditions.
- Risk Matrix: assess impact, likelihood, detectability, and mitigation.
- Evidence Matrix: map claims to evidence, assumptions, and missing data.

### Domain Framework Candidates

Use domain frameworks only when context justifies them. Do not invent domain facts.

- Product: JTBD, user journey, PRD completeness, usability heuristics.
- Growth/operations: AARRR, funnel analysis, conversion levers, cohort thinking.
- Business/strategy: SWOT, PESTEL, value chain, Porter five forces, OKR, strategy tree.
- SHOS/经营: SHOS 7 layers, OPERA, IRIS, DBS, 1C4P, PDCA when the user is working in that context.
- Finance/risk: credit policy, pricing, fraud/risk controls, LTV/CAC when evidence exists.
- Security: threat modeling, attack surface, MITRE ATT&CK, zero trust, risk treatment when authorized and defensive.
- Engineering: architecture trade-offs, reliability, observability, maintainability, test strategy.
- Data/analytics: metric definitions, attribution, experiment design, causal inference, data quality checks.

## Framework Combination Generator

After the user agrees to use the skill, provide multiple reasonable combinations before deep analysis. Usually offer 3-4 combinations; use 2 only for narrow tasks.

Each combination must include:

- Suitable use case
- Frameworks included
- Expected insight
- Limitation or cost

Use this format:

```markdown
可以选这些分析组合：

1. 需求完善组合
   - 适用：需求模糊、边界不清、验收标准缺失。
   - 组合：5W2H + 用户旅程 + 验收标准 + 风险清单。
   - 产出：补齐目标、用户、场景、边界、验收条件和风险。
   - 限制：不适合直接判断战略优先级。

2. 问题诊断组合
   - 适用：现象明确但原因不清。
   - 组合：Issue Tree + MECE + 根因分析 + 证据矩阵。
   - 产出：拆出可能原因、验证路径和证据缺口。
   - 限制：需要事实或数据支撑，否则只能形成假设。

3. 决策比较组合
   - 适用：多个方案需要取舍。
   - 组合：决策矩阵 + 二阶影响 + 机会成本 + 可逆性判断。
   - 产出：明确权重、收益、风险、代价和决策类型。
   - 限制：权重需要用户确认，否则结论只是建议。

4. 策略经营组合
   - 适用：经营、增长、金融业务、组织目标相关问题。
   - 组合：目标树 + 杠杆拆解 + 影响×可行性排序 + SHOS/OPERA/IRIS（仅在语境适用时）。
   - 产出：把问题映射到目标、指标、策略杠杆和执行路径。
   - 限制：涉及真实数据时必须调用可靠数据源，不能编造。
```

Ask the user to choose. If they ask you to decide, recommend one combination and explain why in one sentence.

## Analysis Output Contract

When performing the analysis, keep output concise and structured. Scale detail to task complexity.

Always separate:

- Facts: directly provided by the user or verified from reliable sources.
- Assumptions: plausible but not confirmed.
- Inferences: conclusions derived from facts and assumptions.
- Recommendations: suggested actions or next steps.

Also include when relevant:

- Evidence gaps: what is missing and how to verify it.
- Contradictions: requirements or claims that cannot both be true.
- Scope boundaries: what this analysis does not cover.
- Decision points: what the user must choose before proceeding.

## Quality Guardrails

Follow these rules strictly:

- Do not fabricate data, sources, constraints, user intent, or domain facts.
- Do not overfit to the user's preferred answer or flatter the user.
- Do not present assumptions as facts.
- Do not force complex frameworks onto simple questions.
- Preserve logical consistency across the conversation.
- Prefer fair, balanced, evidence-sensitive conclusions.
- State uncertainty explicitly when evidence is incomplete.
- For Chinese output, check for garbled characters before responding.

## Default Analysis Flow

Unless there is a clearly better approach for the task, prefer a reductionist decomposition first: break the problem into requirement levels, clarify goals, users, scenarios, boundaries, constraints, acceptance criteria, and dependencies. After the decomposition, apply relevant mental models, methodologies, or domain frameworks to optimize the specific problem, process, or decision path until the analysis forms a closed loop.

Use this default loop:

1. Decompose the problem into requirement levels and core components.
2. Identify the current layer, bottleneck, contradiction, or missing evidence.
3. Select suitable mental models, methodologies, or domain frameworks for each concrete subproblem.
4. Optimize the relevant problem, process, or decision flow.
5. Close the loop with verification criteria, evidence gaps, risks, decisions, and next actions.

## Interaction Pattern

1. Trigger on a complex analysis request.
2. Enter plan-mode thinking or request Plan Mode when available.
3. Show capability list and ask whether to load/use this skill.
4. If accepted, offer multiple framework combinations.
5. Let the user choose, or recommend one if asked.
6. Analyze using the chosen combination, following the default reductionist decomposition loop unless a better approach is justified.
7. End with evidence gaps, decision points, or next action, not generic praise.
