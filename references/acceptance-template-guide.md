# Multi-Agent Acceptance Workflow and Template Guide

Use this guide for initialization, substantial knowledge refreshes, or an explicit request to establish or extend acceptance. Adapt the following rules and templates to the project's existing conventions. The examples use the default paths and documentation language. Preserve existing acceptance IDs, ownership rules, records, and equivalent status fields when integrating a custom setup. Use its real paths in generated links.

## Acceptance workflow

Put these rules in the project's canonical `docs/ai/ACCEPTANCE_WORKFLOW.md` or its existing equivalent. Link to the acceptance ledger and the two templates.

### Role Resolution（角色判定）

Any agent can act in the 开发角色 (development role) or 测试验收角色 (testing and acceptance role). Before starting, resolve the role for the current task from the user's instruction and context. If the instruction is ambiguous, includes both implementation and acceptance, or otherwise leaves the role uncertain, ask the user which role to take before starting work. Resolve the role again on each handoff. Development checks can supply evidence for testers. Formal acceptance belongs to the independently assigned testing and acceptance role.

### Dev Task Intake（开发任务前置确认）

For implementation, iteration, optimization, or bug fixes, check prior instructions, the project rules, and the ledger. For result-driven fixes, apply the Hard Stop Gate after resolving the role and before asking about a potential fix. Ask once in a single message for only the following decisions that are still missing. Wait for the missing decisions before implementing.

1. **Requirement or version ID** — Confirm whether to register a new ID or use an existing one. For another change under the same ID, reuse its directory and documents. Append new `AC-xx` IDs after the highest existing ID, retain previous IDs and history, and record the change in the specification's same-version change log.
2. **Plan** — Confirm whether to deliver a plan for approval before implementing or proceed directly. If approval is requested, wait for it before implementing.
3. **Independent acceptance** — Confirm whether to create or incrementally update the acceptance specification and hand it off for testing. A small change or localized fix may skip the specification and testing handoff when the user confirms the exemption.

When acceptance is in scope, use one linked pair of records per ID, normally `docs/acceptance/<requirement-or-version-id>/ACCEPTANCE.md` and `VERIFICATION_RESULT.md`. Register or update the entry in the acceptance ledger. Development writes the specification and communicates which items are new or affected. The testing and acceptance role initializes or updates the formal verification report when it takes the handoff. A previous PASS only applies to the scope and revision its evidence covers.

### Independent testing and progress（独立测试验收与进度）

- Test the current `ACCEPTANCE.md` item by item against the reviewable revision and environment. Record each result and its evidence in `VERIFICATION_RESULT.md`. Use `PENDING` for untested items, `PASS` for criteria met with evidence, `FAIL` for criteria unmet, and `BLOCKED` when a missing prerequisite prevents verification.
- Calculate 验证进度 as `已通过必填项数 / 总必填验收项数 × 100%`. Count required items from the current specification, including new or untested items. Show the counts alongside the percentage. With zero required items, report 0% and request measurable required criteria. Round only for display and reserve 100% for exact completion.
- Set 验证结论 to `验证中` during verification or while evidence is pending, or `验证未通过` when a required item fails or any `BLOCKED` item remains unresolved at the end of a round. Set `验证通过` only when all required items in the current scope are `PASS`, progress is exactly 100%, and no `BLOCKED` item remains unresolved. Record optional failures in the details and defect list. Before publishing a pass, account for newly added optional items by verifying them or recording an agreed exclusion from the current scope in the specification.
- Record actionable findings as `DEF-xx`, link each to its `AC-xx`, and record reproduction, evidence, and retest. Indicate whether developer intervention is needed and record the round outcome. On handoff, add new rows as `PENDING` and return affected rows with stale evidence to `PENDING` until reverified. Preserve prior evidence and round history. Synchronize the current summary and the ledger with the item results.
- The testing and acceptance role owns formal results, including the verdict, progress, item states, and defect closure. The development role may append repair notes, changed revisions, and retest pointers to the report. It must leave the formal results and PASS states to the testing and acceptance role.

### Hard Stop Gate（排查修复前置中断）

When asked to investigate or fix based on `VERIFICATION_RESULT.md`, first compare its top-level 验证摘要 with the item table and current `ACCEPTANCE.md` scope. Do this before code diagnosis or edits, including when a previous round was handed back for fixes.

1. If the verdict is `验证通过`, progress is 100%, every required item has supporting PASS evidence, and there are no unresolved blockers, new untested items, or contradictions, stop the development and repair cycle immediately. Make no business-code changes. Tell the user that verification passed at 100% and further development is unnecessary for this acceptance scope.
2. If the summary conflicts with the detail or claims completion for a scope with new untested items, stop and report the inconsistency. If the report or the evidence needed to reconcile it is missing, stop and report what the testing role needs to supply. The development role does not correct formal results.
3. If the report consistently shows an unfinished or unsuccessful round, use the failed items and actionable defects or blockers to scope fixes. Make code changes only for items requiring development, append repair notes, and return the affected items to the testing role for retest. If the remaining work is testing or an external prerequisite, hand it back to the appropriate owner. Apply this gate again at every developer handoff until the current scope reaches a consistent `验证通过` at 100%.

## Acceptance ledger

Use the following structure for `docs/acceptance/README.md`. Describe the directory as the shared home for acceptance specifications and verification results. Link to the workflow and both templates. Add one row per requirement/version when it enters acceptance. Link each file once it exists and use 待验证 for a pending report. Keep individual item and round histories in the linked records.

```markdown
# 需求验收总台账

每个需求或版本使用一个子目录，集中保存验收文档与验证结果。同版本后续迭代复用该子目录。

- [多 Agent 验收流程](../ai/ACCEPTANCE_WORKFLOW.md)
- [验收文档模板](templates/ACCEPTANCE_SPEC_TEMPLATE.md)
- [验证结果模板](templates/VERIFICATION_REPORT_TEMPLATE.md)

| 需求／版本 ID | 标题 | 验收文档 | 验证结果 | 当前结论 | 最后更新时间 |
| --- | --- | --- | --- | --- | --- |
```

## Acceptance specification template

Use this structure for `docs/acceptance/templates/ACCEPTANCE_SPEC_TEMPLATE.md`. Copy it into the enrolled directory as `ACCEPTANCE.md` and replace placeholders with task-specific information. Use observable, measurable criteria and indicate the conditions, test data, and evidence needed to reproduce each item.

```markdown
# 需求验收文档

## 基本信息

- 需求／版本 ID
- 标题
- 负责人
- 创建／更新日期
- 待验证版本或提交

## 变更范围与非目标

- 变更范围
- 非目标与边界

## 验收标准

说明本次通过标准、适用环境和可观察的完成条件。

## 逐项验收明细

| 验收 ID | 必填 | 验收内容 | 前置条件／验证步骤 | 预期结果与证据 |
| --- | --- | --- | --- | --- |
| AC-01 | 是／否 |  |  |  |

## 验收事项与测试注意事项

列出环境、依赖、测试数据、边界条件和回归范围。

## 关联源码与同步文档

| 类型 | 文件或链接 | 关联验收 ID／同步要求 |
| --- | --- | --- |

## 同版本迭代与变更记录

| 日期 | 变更说明 | 新增／受影响的验收 ID | 关联提交或文档 |
| --- | --- | --- | --- |
```

## Verification report template

Use this structure for `docs/acceptance/templates/VERIFICATION_REPORT_TEMPLATE.md`. When testing begins, copy it to the enrolled directory as `VERIFICATION_RESULT.md`, add a link to the matching `ACCEPTANCE.md`, initialize the summary and include a row for every current `AC-xx`. Keep the summary and gate prompt at the top. For 是否需要开发介入, use `是`, `否`, or `待判定`. Use the role, progress, and gate rules above to update the report every round.

```markdown
# 验证结果

## 验证摘要

- 验证进度：0%（已通过必填项数／总必填验收项数）
- 验证结论：验证中
- 是否需要开发介入：待判定
- 当前验证轮次：1
- 最后验证时间：待记录

<!-- 验证结论取值：验证中 / 验证未通过 / 验证通过 -->

## Hard Stop Gate 前置判定提示

开发角色排查或修复前先核对验证摘要、逐项结果和当前验收范围。
结论为验证通过、进度为 100%、明细一致且没有新增未测项或未闭环阻塞时，立即停止本轮开发并向用户汇报通过。
发现状态矛盾时停止并上报，由测试验收角色复核。

## 逐项结果明细

| 验收 ID | 必填 | 状态 | 实际结果／证据 | 验证版本与环境 | 缺陷 ID |
| --- | --- | --- | --- | --- | --- |
| AC-01 | 是／否 | PENDING |  |  |  |

## 缺陷修复清单

| 缺陷 ID | 验收 ID | 问题、复现步骤与证据 | 负责人 | 修复说明／提交 | 复验与关闭状态 |
| --- | --- | --- | --- | --- | --- |
| DEF-xx | AC-xx |  |  |  |  |

## 轮次历史

| 轮次 | 验证时间 | 验证版本与范围 | 验证进度 | 验证结论 | 待交接事项 |
| --- | --- | --- | --- | --- | --- |
```

## Bootstrap verification

- Check that the canonical workflow, ledger, templates, standard, knowledge map, and generated entrypoints refer to the same project paths. In a custom layout, check links and ignore patterns against the preserved directory.
- Walk through a same-version change, a new running round, a failed round handed to development, a consistent 100% pass, and a contradictory or stale pass. Confirm that IDs remain stable, formal results stay under testing ownership, fixes are scoped, and the gate stops development when appropriate.
- Check that editing either acceptance record does not trigger a source-change reminder or follow-up. Review an opt-out or adapter-only run for unintended file creation.
