# Module Testing Workflow and Templates

Use this guide to create `docs/ai/TESTING_WORKFLOW.md`, the test ledger, and both test templates. Use the project's actual paths, tools, and conventions. Link the testing workflow to the test ledger, both templates, and the PRD index when present. If acceptance is enabled, link the project's acceptance workflow. See [the acceptance guide](acceptance-template-guide.md#acceptance-workflow) for its rules.

## Test workflow

### Scope and Test Task Intake（测试前置确认）

The testing and acceptance role tests one module or requirement per task. Use the PRD index and read only the relevant module PRD or bounded section of an existing large PRD. Never read the entire large PRD. Use the module's prototype and `ACCEPTANCE.md` when available. For a cross-module end-to-end flow, scope the modules that the flow crosses and use a dedicated integration directory such as `测试/v1/v1.1/v1.1-e2e-<flow-id>/`. Keep its cases separate from module cases.

Before testing, consult the user request, project conventions, and ledgers. Ask once in a single message for only the decisions still missing:

1. Whether to create or update formal `TEST_CASES.md` and `TEST_REPORT.md`. With user confirmation, small changes can use lightweight quick verification (轻量快速验证). Report the result and supporting evidence in chat without creating case or report documents. Apply the same screenshot retention rules.
2. The requirement, version, and module ID when formal test assets or an acceptance record are needed. Reuse the existing version/module path when a match exists. Create a directory only for a new scope.

Use `测试/v<major>/v<major.minor>/<ID>/` for a new module scope unless the project has an existing convention. Reuse `TEST_CASES.md` for later changes within that scope. Append new cases at the end with `TC-xx` IDs after the highest existing number. Record affected IDs and coverage changes in the same-version history, retaining prior IDs and textual evidence. Use the same logical version and ID for paired acceptance, resolving existing physical paths through the ledgers. Standalone tests and cross-module E2E tests can close in the testing ledger without an acceptance record.

### Environment probes（Fail-Fast）

Before executing cases, probe the configured frontend and backend ports or established health endpoints relevant to the selected scope. Probe the configured read-only DB tool where available and record whether the test cases require it. Use bounded checks against the identified test environment. If a required service, browser runtime, account, or read-only data dependency is unavailable, stop the affected run immediately. Report the dependency, probe, observed error, and prerequisite for retry. Record blocked and unexecuted cases without claiming a pass. Document optional dependency limits against the affected cases.

### Tool detection and assignment（工具探测与分工）

Detect executable tools in the current project and session. Inspect existing test commands, package manifests, and available native browser capabilities. Probe the environments below and reuse an established project command when it is verified.

- **Python + Playwright + `pytest`.** First probe `pytest` and `playwright` on PATH and any known shared local environment, such as `~/.venvs/playwright/bin/pytest`. Then check project environments such as `测试/.venv/bin/pytest` and `.venv/bin/pytest`, or their equivalents on the current platform. Confirm `pytest` runs and Playwright is importable under the same Python interpreter. Reuse a compatible environment as-is and honor project-specific isolation requirements.
- **Playwright Agent CLI (`@playwright/cli`) and Skill.** Probe the global `playwright-cli` on PATH and any existing project-local CLI. Check for the companion Skill in supported locations, such as `~/.agents/skills/playwright-cli` and `.agents/skills/playwright-cli`. Verify the CLI is runnable separately from discovering the Skill. Reuse the global CLI and Skill where available. A usable global Skill needs no project copy.

- Start with the agent's built-in Browser subagent when available. Assign it initial navigation, main-flow exploration, and visual review of layouts, spacing, and styles. Keep exploratory observations in its own context and return concise findings. If the browser is exposed as a native tool, use it directly. If the host has no built-in Browser, use detected `@playwright/cli` for exploration and failure screenshots. With only a Playwright library or runner, use it for scoped browser checks and record visual coverage limits. Apply fail-only screenshot rules to browser tools and scripts.
- Use reusable Playwright scripts as the primary repeatable regression path when a runner is available. Use the verified Python runner or detect the project's `@playwright/test` setup. Save confirmed scenarios under the module's `scripts/` (or link its established equivalent) and run the selected module or integration suite from the terminal. Cover applicable core flows, form validation, boundaries, and API assertions. Assert zero unexpected console errors and the expected backend HTTP 403 for denied actions using approved test roles and known application routes. Record the tools actually used in the report.
- If third-party tools are unavailable, use the agent's available native browser, terminal, or read-only tools for supported checks. Record untested coverage and why it could not be exercised.

During initialization, record the verified invocation, executable location, and required working directory in `TESTING_WORKFLOW.md`, `测试/README.md`, and the relevant template command fields. Use the project's actual paths. Prefer a home-relative path for a shared environment where applicable and a repository-relative path for a project environment. Quote paths for the user's shell. Adapt `pytest "<module-test-path>"`, `"$HOME/.venvs/playwright/bin/pytest" "<module-test-path>"`, or `"./测试/.venv/bin/pytest" "<module-test-path>"` only when the corresponding executable is verified. Use a generic placeholder or describe the fallback when no tool is verified.

Use the available versions' official documentation for command and runtime details. [Playwright CLI](https://github.com/microsoft/playwright-cli), [Playwright for Python](https://playwright.dev/python/docs/intro), [Playwright Test](https://playwright.dev/docs/intro)

### Case design and data isolation（用例与数据）

Derive executable cases from the module PRD, relevant prototype flows, and any acceptance criteria. Include positive, boundary, negative, and authorization cases as applicable to the confirmed scope. Map each case to its `AC-xx` when applicable. Record requirement sources, expected outcomes, test data, and the tool suited to each case.

Prefix created business data with a recognizable marker (default `[AUTO_TEST]`) and use a run-specific identifier for concurrent or repeated runs. Track records created by the current run, clean them up through the project's approved procedure, and verify cleanup in the report. Preserve pre-existing data. Use a placeholder-only `.env.example`, local ignored configuration, and reusable role-specific `storage_state` where supported. Keep real credentials, tokens, keys, and authentication state out of scripts, cases, reports, screenshots, and tracked files. [Playwright authentication](https://playwright.dev/docs/auth)

### Report and evidence（报告与取证）

For formal tests, update one `TEST_REPORT.md` in place per version and module. Use it for the latest results and keep prior rounds as text in section 6, 轮次历史. Archive other versions in their own version directories. Never create retest-round subdirectories to retain reports or screenshots. Record the tested revision, environment, tool execution matrix, per-case outcomes, and cleanup checks. Link the matching cases and, when paired, the acceptance specification and verdict using relative paths. Use `PENDING` for untested cases, `PASS` for confirmed results, `FAIL` for unmet expectations, and `BLOCKED` for impediments to execution.

- **Fail-only screenshots.** Use command output, API response summaries, or read-only database results to support `PASS`. Never retain `PASS` screenshots. Configure automation such as Playwright or pytest to save screenshots only on `FAIL` or `BLOCKED`, and avoid automatic image output on successful paths. Retain only screenshots and any diagnostic traces for unresolved issues observed in the latest round.
- **Capture open issues.** Give each `FAIL` or `BLOCKED` issue a stable `DEF-xx`. Include the exact entry path, non-secret role and data setup, steps or command, and expected and observed results. Save the screenshot under the module's `evidence/` and embed it with a relative Markdown link. For a service or tool blocker, capture a sanitized screenshot of the failed probe. If safe capture is unavailable, report the blocker and evidence gap immediately and leave the evidence requirement open. Use screenshots in lightweight chat reports only for unresolved `FAIL` or `BLOCKED` issues from that verification.
- **Clean up on each retest.** After confirming a fix, immediately delete the defect's superseded screenshots and old `trace.zip` in `evidence/`. In the same update, replace expired image and trace links in `TEST_REPORT.md` and any paired `VERIFICATION_RESULT.md` with a brief note such as “复验已通过，旧截图已清理”. For issues still open, replace prior-round screenshots and traces with current evidence. If an issue was not rerun, drop prior-round attachments and note that fresh evidence is pending, retaining the issue's status and textual history. Restrict cleanup to evidence owned by the current version and module. Retain shared evidence still used by another unresolved issue from the latest round.
- **Verify cleanup.** When all module cases pass and no defects remain, leave `evidence/` empty, including removal of any generated README placeholder. Record “过期证据截图 / Trace 清理核对” in the report's cleanup table. When an empty evidence directory is absent from a checkout, describe its cleared status in the reports so links still resolve.

Keep `scripts/` linkable, with a short tracked README if automation is pending. Reuse equivalent directories in existing projects. Where both layers are enabled, follow [the dual-layer handoff](acceptance-template-guide.md#dual-layer-handoff) for paired version/module directories, defect IDs, and final adjudication.

## Test asset ledger

Use this structure for `测试/README.md`. Adapt links and list only verified tools and commands. Record the required working directory and environment in the tool table. Add one row for each module or independent integration flow when it has test assets.

```markdown
# 测试目录与资产

模块测试按 `v<大版本>/v<大版本.小版本>/<需求或模块ID>/` 归档。同一版本和模块复用原目录。
跨模块主链路使用独立的 `v<大版本.小版本>-e2e-<链路名>/` 子目录。
各测试目录存放用例、报告、证据截图 `evidence/` 和回归脚本 `scripts/`。

- [测试流程](../docs/ai/TESTING_WORKFLOW.md)
- [测试用例模板](templates/TEST_CASES_TEMPLATE.md)
- [测试报告模板](templates/TEST_REPORT_TEMPLATE.md)

## 可用工具与常用命令

| 工具 | 用途 | 已验证命令 | 运行条件 |
| --- | --- | --- | --- |

## 测试资产总台账

| 大版本／小版本 | 需求／模块／链路 ID | 用例 | 报告 | 证据／脚本 | 对应验收 | 最近轮次 |
| --- | --- | --- | --- | --- | --- | --- |
```

## Test cases template

Use this structure for `测试/templates/TEST_CASES_TEMPLATE.md`. Instantiate it as `TEST_CASES.md` for the selected scope and reference its module PRD and any associated acceptance items.

```markdown
# 测试用例

## 范围与依据

- 大版本／小版本及需求、模块或链路 ID
- PRD 模块、相关原型与验收文档链接
- 测试环境、版本、测试数据与排除范围
- 回归命令与工作目录（按实际探测结果填写）

## 逐项测试用例

| 用例 ID | 关联验收 ID | 优先级 | 测试类型 | 推荐工具 | 前置条件／数据 | 操作步骤 | 预期结果 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TC-01 | AC-01（独立测试可留空） |  |  |  |  |  |  |

## 同版本增量维护记录

| 日期 | 新增或受影响用例 ID | 变更与依据 | 关联版本或提交 |
| --- | --- | --- | --- |
```

## Test report template

Use this structure for `测试/templates/TEST_REPORT_TEMPLATE.md`. Instantiate it as `TEST_REPORT.md`. Add the case and acceptance links when the referenced files exist. Create a stable heading anchor for each defect in the real report. Link existing screenshots only for unresolved `FAIL` or `BLOCKED` issues from the latest round.

```markdown
# 测试报告

## 测试摘要

- 大版本／小版本及需求、模块或链路 ID
- 本轮范围与用例链接
- 验证版本或提交、环境、轮次、时间
- 通过、失败、受阻、未测数量及覆盖限制
- 关联验收（如适用）

## 工具执行矩阵

记录实际使用的命令、工作目录和环境。

| 工具与版本 | 用途 | 执行命令或操作入口 | 覆盖用例 | 结果／受限说明 |
| --- | --- | --- | --- | --- |

## 逐项结果

PASS 填写命令输出、接口响应摘要或只读查库结果。

| 用例 ID | 关联验收 ID | 状态 | 实际结果与证据 | 缺陷 ID |
| --- | --- | --- | --- | --- |
| TC-01 | AC-01（如适用） | PENDING |  |  |

## 问题详情

### DEF-xx

- 关联用例、验收项（如适用）及状态（FAIL／BLOCKED）
- 前置环境、角色和测试数据标识
- 复现路径（起始页或命令，按顺序列出每一步）
- 预期结果及实际结果
- 当前轮次未解决问题截图（使用实际文件名，如 `![脱敏证据](evidence/DEF-xx.png)`）。复验通过后填写清理说明。
- 修复或解除阻塞所需条件、复验记录

## 测试数据与证据清理核对

| 核对项／本轮标识 | 核对对象 | 清理方式及结果 | 核对结果或待处理原因 |
| --- | --- | --- | --- |
| 过期证据截图 / Trace 清理核对 | 过期截图与 `trace.zip` | 记录删除结果 | 记录留存范围或证据目录清空结果 |

## 轮次历史

按轮次保留文字结论、复验与清理记录。

| 轮次与时间 | 测试范围及版本 | 通过／失败／受阻／未测 | 变更与待办 |
| --- | --- | --- | --- |
```
