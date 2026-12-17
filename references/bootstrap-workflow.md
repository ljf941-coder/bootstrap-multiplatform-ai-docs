# Project Documentation Bootstrap Workflow

Use this reference for first-time setup or when the user requests a substantial refresh of a project's AI documentation. Keep existing naming/layout when practical; the paths below are defaults, not a migration mandate.

## Read-only discovery

1. Determine workspace root and direct subprojects (for example, directories with `pom.xml`, `package.json`, `go.mod`, or solution/project files).
2. Find existing `AGENTS.md`, AI instructions, tool-specific rule folders, hooks, MCP configs, knowledge maps, API docs, SQL/migration docs, and ignore files.
3. Identify frontend API roots and proxies and connect them to backend context paths/controllers. Sample representative APIs/controllers; mark incomplete mappings as drafts.
4. For Java/Spring services, inspect applicable `application*.yml`/`yaml` files for datasource URL and credentials only as needed to document the DB binding or prepare a local MCP adapter. Respect active/local profile conventions and dynamic datasource master configuration.
5. Identify documentation dependencies, such as controllers to API linkage, API modules to frontend maps, and entities/mappers/migrations to database indexes.
6. Locate existing prototype and PRD directories, acceptance and test workflows, ledgers, templates, version/module records, test commands, and doc-sync exclusions. Resolve each logical root to the project's existing path where possible. For PRDs, inspect indexes and headings for discovery and open only in-scope module content.

Prefer `rg`/`rg --files` or equivalent targeted file discovery. Do not call a global DB MCP before establishing which project DB is authoritative.

## Typical docs layout

```text
project/
├── AGENTS.md                         # Codex/repository entrypoint
├── docs/ai/
│   ├── AI_DEVELOPMENT_STANDARD.md    # canonical cross-tool rules
│   ├── ADAPTER_REGISTRY.md           # extension record and known aliases
│   ├── ACCEPTANCE_WORKFLOW.md        # multi-agent acceptance and hard stop
│   ├── TESTING_WORKFLOW.md           # module testing, tooling, evidence
│   ├── KNOWLEDGE_MAP.md              # topology and links
│   ├── SERVICE_MAP.md                # service responsibilities
│   ├── API_LINKAGE.md                # business/frontend/API/backend links
│   ├── DATABASE_INDEX.md             # business grouping and schema source
│   ├── DOC_REGISTRY.md               # code patterns → docs to synchronize
│   └── <service>/DOMAIN_MAP.md
├── docs/acceptance/
│   ├── README.md                     # directory guide and acceptance ledger
│   ├── templates/
│   │   ├── ACCEPTANCE_SPEC_TEMPLATE.md
│   │   └── VERIFICATION_REPORT_TEMPLATE.md
│   └── v<major>/v<major.minor>/<ID>/
│       ├── ACCEPTANCE.md            # created when work is enrolled
│       └── VERIFICATION_RESULT.md
├── 产品原型/
│   ├── README.md                     # prototype archive conventions
│   └── v<major.minor>/               # prototype files by version
├── 产品PRD/
│   ├── README.md                     # module index and reading scope
│   └── v<major.minor>/<module>.md    # module PRD
├── 测试/
│   ├── README.md                     # tools, commands, test asset ledger
│   ├── templates/
│   │   ├── TEST_CASES_TEMPLATE.md
│   │   └── TEST_REPORT_TEMPLATE.md
│   └── v<major>/v<major.minor>/
│       ├── <ID>/
│       │   ├── TEST_CASES.md
│       │   ├── TEST_REPORT.md
│       │   ├── evidence/
│       │   └── scripts/
│       └── v<major.minor>-e2e-<flow-id>/  # separate cross-module test assets
└── <tool-specific files>             # e.g. .cursor/rules/, optional adapters
```

During Initialize and a substantial knowledge refresh, create the three roots, both workflows, ledgers, and templates by default. On first creating `产品原型/`, add a short README explaining version folders and the prototype archive. On first creating `产品PRD/`, add a README that indexes PRD versions and module subdocuments. Require developers and testers to read only the module(s) in scope. Prohibit opening an entire large PRD. Use its index or bounded section reads for a legacy monolithic PRD.

When a project already has an equivalent root or asset, reuse it and preserve existing contents. Add missing items in place within scope, using an equivalent existing file when available. Preserve current version directories, identifiers, and custom workflows. Create version/module directories when actual records or assets are needed. Honor explicit opt-outs and link to existing artifacts only. Create architecture and domain maps where supported by repository evidence.

## Workflow integration

### Acceptance integration

Apply [the acceptance guide](acceptance-template-guide.md). In the shared standard, require role resolution, development intake, testing ownership of formal results, and the Hard Stop Gate. In `AGENTS.md` and tool entrypoints, include those mandatory rules in brief and link or point to the actual acceptance workflow. Also apply [the testing entrypoint and hook requirements](#product-and-testing-integration) when applicable. Record pairing with test assets using the existing project paths and version/module identifiers. Surface conflicts with existing project policy before changing it.

### Product and testing integration

1. Generate `TESTING_WORKFLOW.md`, the test ledger and two templates using [the testing guide](testing-workflow-guide.md). Probe shared local tools and project environments, then reflect verified commands and paths in the workflow, ledger, and template command fields. Use generic guidance for unavailable tools. Link the workflows to each other when both are enabled. In the shared standard and knowledge map, include navigation to `产品原型/`, `产品PRD/`, `测试/`, `TESTING_WORKFLOW.md`, `测试/README.md`, and the acceptance workflow and ledger. Use actual paths or existing indexes. Include the module-only PRD rule in the shared standard.
2. Add a short mandatory rule to `AGENTS.md` and tool entrypoints (for example an applicable Cursor `.cursor/rules/00-*.mdc`). An example in the default language:

   > 测试前按流程一次确认缺项，只测当前模块或独立 E2E。先探活，再探测并分配走查与回归。FAIL/BLOCKED 记录复现步骤，只保留最新一轮未解决问题的截图。PASS 不存图，修复即清截图和 Trace，同时更新报告链接。

   Point to the actual workflows. If acceptance is enabled, retain the requirement to link test assets and the verdict in both directions. Keep the full procedure in the shared docs.
3. When creating or refreshing `DOC_REGISTRY.md`, include `docs/acceptance/**`, `测试/**`, `产品PRD/**`, `产品原型/**`, and `.playwright/**` under anti-recursion ignore paths. Keep existing exclusions and include the project's actual custom acceptance, testing, product, and tool-output paths where used. For generated or updated hooks, normalize paths relative to the project root, support Unicode and spaces, and use exclusions before source matching for edit reminders and end-of-turn checks. Check create/edit events for each excluded root and a registered source file.
4. For Add an adapter or a targeted Update, reuse enabled workflows and existing paths. Apply navigation and mandatory rules to new entrypoints and to existing entrypoints when the update covers those rules. Use the current registry for adapter hooks and limit shared document changes to the requested scope.

## Document responsibilities

- `AGENTS.md` is a concise repository instruction hub. State mandatory behavior there and link to the canonical standard and knowledge map. Avoid duplicating the full domain docs.
- `AI_DEVELOPMENT_STANDARD.md` contains cross-tool rules: project scope, relevant-doc discovery, behavior expectations, documentation-sync triggers, verification guidance, and data/tool boundaries.
- `KNOWLEDGE_MAP.md` uses a Mermaid topology if it clarifies service relationships and links to detailed docs.
- `ACCEPTANCE_WORKFLOW.md` defines role resolution, intake, acceptance states and ownership, and when the fix/retest cycle must stop.
- `TESTING_WORKFLOW.md` defines module and E2E test scope, tool selection, environment probes, data isolation, and evidence requirements.
- The acceptance and testing ledgers index the corresponding contracts, decisions, test assets, and round histories by version and module.
- `SERVICE_MAP.md` records each service's role and key dependencies.
- `API_LINKAGE.md` maps business domain, frontend views/pages, API modules, backend routes/controllers, and notes. Example columns: `业务域 | Admin views | Admin API | H5 pages | H5 API | Backend Controller | 备注`.
- `DATABASE_INDEX.md` groups tables by business domain, identifies the configured database, and points to a suitable live schema source. Do not embed full DDL; do not invent columns or build an index from a different DB.
- `DOC_REGISTRY.md` maps code patterns to docs to update. Adapt patterns to actual repository structure. Typical relationships include `*Controller.java` → API linkage/domain map, frontend `src/api/**` → API linkage, entities/Mapper XML/SQL migrations → database index or migration docs.
- `{service}/DOMAIN_MAP.md` holds deeper service architecture/domain facts; link rather than copying its content into the global map.
- `ADAPTER_REGISTRY.md` is project-local durable context. Follow the [adapter protocol](adapter-protocol.md).

## Rule and automation migration

Keep existing tool rules that still apply. Extract only genuinely shared requirements into the canonical standard, then make tool-specific entrypoints point to it. Avoid conflicting duplicate baselines. Preserve scoped domain rules and globs in the tool adapter that understands them.

Documentation synchronization can be enforced by instructions, hooks, or both. When an adapter is requested, follow the adapter protocol: generate project-scoped doc-sync hooks by default if the exact tool supports them; otherwise use rules-only and record that synchronization is not automatically triggered. During initialization, apply this behavior to every requested adapter. A hook should remind about relevant docs based on changed paths and check for missing doc updates; it must not trigger unrelated refactors or claim semantic correctness from a file-change check alone. Do not assume one tool's hook format or lifecycle works in another tool.

## Database/MCP notes

MCP is a tool-specific adapter, not a shared standard. For each backend-owned database, record the expected host/profile/database without exposing passwords. If the target MCP server needs project configuration:

- put real credentials only in a local ignored file or approved secret store;
- include a tracked example with placeholders when useful;
- follow the target client's actual config discovery rules;
- keep distinct backends bound to their own datasource;
- after edits, state whether a reload/restart is needed and verify only after the target client has loaded the intended server.

Do not include credentials in `AGENTS.md`, the shared standard, registry, or committed examples. If DB access fails or appears to point at the wrong schema, stop and correct the binding instead of silently using another DB.
