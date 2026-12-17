---
name: bootstrap-multiplatform-ai-docs
description: >-
  Bootstrap or extend a project's shared AI development standards, knowledge
  graph, product documentation, module testing, multi-agent acceptance, and
  tool-specific instruction adapters. Use for AI project docs, repository
  instructions, knowledge maps, or adaptation to a named AI tool. Keeps shared
  standards platform-neutral and existing tool configurations compatible.
metadata:
  short-description: Shared AI project standards and adapters
---

# Bootstrap Multiplatform AI Project Docs

Create a maintainable AI collaboration system for a repository: one platform-neutral source of project standards and knowledge, with small adapters that let each coding assistant discover and apply it using its own supported mechanisms.

Do not modify or replace another installed project-docs skill as part of this workflow. For each target repository, preserve existing rules and integrations unless the user asks to change them.

## Modes

- **Initialize** when the project needs AI-friendly instructions, a knowledge map, or domain documentation. Include the product documentation, module testing, and multi-agent acceptance workflows by default.
- **Add an adapter** when the user says to adapt the existing project for a named AI tool. Treat this as an extension of the current registry and shared standard; do not restart discovery or ask the user to restate the project context.
- **Update** when the user asks to revise existing standards, docs, or an adapter.

For adapter work, read the project's `docs/ai/ADAPTER_REGISTRY.md` (or the location linked from its root instructions) first. Follow [the adapter protocol](references/adapter-protocol.md) for recognition, research, implementation, and registry updates.

For initialization or a substantial knowledge refresh, read [the bootstrap workflow](references/bootstrap-workflow.md) and use the [acceptance guide](references/acceptance-template-guide.md) and [testing guide](references/testing-workflow-guide.md) to establish missing workflows and assets. Reuse equivalent project paths, processes, and templates. Honor explicit opt-outs. For a targeted Update or Add an adapter, work incrementally within the requested scope and reuse the project's existing workflows.

## Language

- Write generated project AI documentation and tool-specific instruction files in Chinese by default, including AGENTS.md, shared standards, knowledge maps, registries, and adapter rules. Preserve filenames, code identifiers, paths, commands, and established technical terms where appropriate.
- Follow an explicit project language preference when one exists; otherwise use Chinese for human-readable documentation in this workflow.

## Core design

1. Keep cross-tool requirements in one canonical project document, normally `docs/ai/AI_DEVELOPMENT_STANDARD.md`. It owns behavioral expectations, documentation-sync requirements, verification policy, and links to project knowledge. Avoid maintaining complete competing copies in tool-specific files.
2. Keep `AGENTS.md` as the Codex/repository instruction entrypoint: include concise mandatory rules and links to the canonical standard and relevant knowledge docs. Do not assume every other tool reads `AGENTS.md`.
3. Treat each tool configuration as an adapter. It should teach that tool where the shared standard is, how to select relevant docs, and which tool-specific features apply. Keep platform-only syntax and automation in the adapter.
4. Maintain `docs/ai/ADAPTER_REGISTRY.md` as the project-local extension record. It must let a future user request another adapter by product name or alias without re-explaining this architecture. Record exact identity, aliases, entrypoint, generated files, context/loading behavior, capabilities, limitations, and verification state. See [the adapter protocol](references/adapter-protocol.md).
5. Preserve existing `.cursor/rules`, hooks, MCP settings, and other useful configurations. Migrate or consolidate only when needed for the requested outcome; document one canonical source and make adapters refer to it where supported.

## Workflow

### 1. Inspect before asking

Scan the workspace and infer its root, services, languages, existing `AGENTS.md`, AI rule/config folders, docs, hooks, MCP configuration, API entrypoints, and DB configuration. Read repository guidance before editing. Ask only for information that cannot be inferred and materially affects the result, such as an ambiguous workspace boundary or a requested adapter whose product identity cannot be determined safely.

When the user asks to add an adapter to an existing initialized project, reuse its existing canonical standard, knowledge docs, and registry. Do not regenerate unrelated docs.

### 2. Establish the shared source

If no cross-tool standard exists, create `docs/ai/AI_DEVELOPMENT_STANDARD.md` with concise, project-specific rules. If an equivalent source already exists, preserve its name and use it as canonical rather than introducing a duplicate. Cover only rules that change project work, such as:

- how to discover service boundaries and domain docs;
- when code changes require API, schema, or other documentation updates;
- expected assumptions, scope control, and verification/reporting;
- database and external-tool constraints that apply across assistants.

Keep detailed architecture and domain facts in linked references, not in a giant rules file. Create or update root `AGENTS.md` as the Codex adapter and navigation entrypoint. Ensure its concise mandatory instructions point to the canonical standard and the relevant knowledge-map entry.

Where enabled, make the shared standard require Role Resolution, Dev Task Intake, independent acceptance, the Hard Stop Gate, and the testing rules in [the workflow integration steps](references/bootstrap-workflow.md#workflow-integration). Include concise mandatory rules and workflow links in `AGENTS.md` and generated tool entrypoints. Keep the complete procedures in the shared workflows and respect the entrypoint's instruction budget.

### 3. Build or extend project knowledge

Use the repository's existing doc conventions where possible. A typical `docs/ai/` set is:

- `KNOWLEDGE_MAP.md`: topology and links to deeper docs;
- `SERVICE_MAP.md`: service roles, ownership, and connections;
- `API_LINKAGE.md`: business domain to frontend/API/backend mapping;
- `DATABASE_INDEX.md`: business grouping and schema discovery pointers;
- `DOC_REGISTRY.md`: source-file patterns and docs to synchronize;
- `ACCEPTANCE_WORKFLOW.md`: role resolution, development intake, independent acceptance, and the stop condition;
- `TESTING_WORKFLOW.md`: test intake, module scope, environment probes, tool roles, and test evidence;
- `{service}/DOMAIN_MAP.md`: service-specific architecture and domain boundaries.

Include navigation to the enabled workflows, their ledgers, and the prototype, PRD, and test roots in the shared standard and knowledge map. Add the [default and custom doc-sync exclusions](references/bootstrap-workflow.md#workflow-integration) when creating or refreshing the doc registry. Generate architecture and domain maps where supported by repository evidence. Prefer compact tables, Mermaid diagrams, and links. Label uncertain mappings as drafts.

### 4. Add requested tool adapters

Where testing or acceptance is enabled, apply the corresponding concise rules and links in [the workflow integration steps](references/bootstrap-workflow.md#workflow-integration) to new tool entrypoints. Update existing entrypoints when the request covers their workflow rules.

For every requested tool, identify its exact product and current supported instruction and hook mechanisms. Use official, current documentation for capabilities likely to change. Do not infer behavior from a similar product name. Follow the adapter protocol. If the same name maps to multiple products, ask a concise clarification after completing independent work.

An adapter can be a tracked repository file, an out-of-repository project instruction snippet, a tool-specific rule file, or a combination. It should point to the shared standard, explain how to select relevant knowledge docs, and carry only tool-specific syntax or setup steps. For instructions that users must paste or upload manually, generate a clearly named copy-ready artifact and tell the user where it belongs. Never claim a platform automatically loads a file unless that behavior is verified for the exact product.

**Documentation-sync hooks are the default for each requested adapter when that exact tool supports project-scoped hooks.** Research its current official hook events, file format, matchers, response contract, activation/trust requirements, and execution environment, then create a project-scoped hook and companion script that connects code edits to DOC_REGISTRY.md. Do not stop at documenting that hooks are possible. Preserve and merge existing hook configuration; never overwrite it. If hooks are unsupported or cannot reliably trigger an agent follow-up/check, record that limitation and provide the strongest supported fallback (such as rules-only), clearly stating that it is not automatic. See [the hook protocol](references/adapter-protocol.md#documentation-sync-hook-requirements).

### 5. Handle documentation-sync hooks and MCP per platform

For each requested adapter, apply the documentation-sync hook default in step 4. Hooks are platform-specific: create a separate project-scoped configuration/script for each supported tool, after verifying its exact current behavior. Do not assume .cursor/hooks.json, .codex/hooks.json, or one tool's event names, payloads, trust flow, or commands apply to another assistant. Do not modify user-global hook configuration.

For generated or updated hooks, apply registry exclusions before source matching in both edit reminders and end-of-turn checks. Use synthetic create/edit events for product docs, acceptance records, test assets, and Playwright output to verify exclusion alongside a source event that should still match.

For database-backed services, derive connection identity from the relevant project configuration when appropriate, keep credentials out of tracked files, provide a safe example/template, and state which database a tool is expected to use. Never index or describe a different database as a fallback. Obtain user authorization before connecting to or changing external systems when required by the available tools. MCP remains independent from documentation-sync hooks; never create or rewrite MCP configuration as a side effect of adding a hook unless the user requests it.

### 6. Verify and report

Check that:

- the canonical standard is identified in root instructions;
- links in the knowledge map and registry resolve;
- every adapter points to the same shared source and has its platform-specific files recorded;
- when acceptance is in scope, its workflow, ledger, and template links resolve;
- when in scope, the three product and test roots or their existing equivalents, `TESTING_WORKFLOW.md`, both test templates, and the test ledger are available and reachable from the standard and knowledge map;
- generated test commands reflect verified shared or project environments, with generic guidance for unavailable tools;
- acceptance and testing entrypoint rules stay concise, and published paired records resolve their version/module links, evidence, and defect IDs;
- report templates and entrypoints require fail-only screenshots for the latest unresolved issues and immediate cleanup on verified fixes. Check that closed defects retain textual evidence and that both reports drop expired links;
- the doc registry has the default and applicable custom exclusions, and generated or updated hooks exclude these paths from source-change triggers;
- preserved existing rules are not silently contradicted by new instructions;
- examples do not contain real secrets;
- requested validations that can be run succeed, or limitations are stated plainly.

Do not run project tests or build commands unless the user asks for testing or verification. Structural checks of generated skill/project docs are allowed when relevant. Report what was created or changed, how to activate any manual adapter, and any unverified capability.

## Typical request

After initialization, users can extend the same project by saying, for example:

> 给这个项目增加 Cloud Code 适配器

Resolve the requested product against the registry and current official docs, implement only that adapter, and add its name/aliases and behavior to `ADAPTER_REGISTRY.md`. The user should not need to explain the shared-standard architecture again. If the product name is ambiguous, ask which product they mean rather than registering a guessed identity.


