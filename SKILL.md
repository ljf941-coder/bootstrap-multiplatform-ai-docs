---
name: bootstrap-multiplatform-ai-docs
description: >-
  Bootstrap or extend a project's shared AI development standards, knowledge
  graph, multi-agent acceptance workflow, and tool-specific instruction adapters.
  Use for AI project docs, repository instructions, knowledge maps, or requests
  to adapt a project for a named AI tool. Keeps shared standards platform-neutral
  and existing tool configurations compatible.
metadata:
  short-description: Shared AI project standards and adapters
---

# Bootstrap Multiplatform AI Project Docs

Create a maintainable AI collaboration system for a repository: one platform-neutral source of project standards and knowledge, with small adapters that let each coding assistant discover and apply it using its own supported mechanisms.

Do not modify or replace another installed project-docs skill as part of this workflow. For each target repository, preserve existing rules and integrations unless the user asks to change them.

## Modes

- **Initialize** when the project needs AI-friendly instructions, a knowledge map, or domain documentation. Include the multi-agent acceptance workflow by default.
- **Add an adapter** when the user says to adapt the existing project for a named AI tool. Treat this as an extension of the current registry and shared standard; do not restart discovery or ask the user to restate the project context.
- **Update** when the user asks to revise existing standards, docs, or an adapter.

For adapter work, read the project's `docs/ai/ADAPTER_REGISTRY.md` (or the location linked from its root instructions) first. Follow [the adapter protocol](references/adapter-protocol.md) for recognition, research, implementation, and registry updates.

For initialization or a substantial knowledge refresh, read [the bootstrap workflow](references/bootstrap-workflow.md) and use [the acceptance workflow and template guide](references/acceptance-template-guide.md) to establish missing acceptance artifacts. Reuse an existing acceptance directory, process, and templates, and honor an explicit opt-out. For a targeted Update or Add an adapter, work incrementally within the requested scope. Where acceptance is already enabled, link to its current workflow from new entrypoints and from existing entrypoints when the update covers their acceptance rules.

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

Where acceptance is enabled, make the shared standard require Role Resolution before work, Dev Task Intake for development, evidence-based acceptance by the testing role, and the Hard Stop Gate before result-driven fixes. Give `AGENTS.md` and each generated tool entrypoint a short mandatory rule and a workflow link or supported path reference. Keep the complete decision rules and templates in their linked documents and respect the entrypoint's instruction budget.

### 3. Build or extend project knowledge

Use the repository's existing doc conventions where possible. A typical `docs/ai/` set is:

- `KNOWLEDGE_MAP.md`: topology and links to deeper docs;
- `SERVICE_MAP.md`: service roles, ownership, and connections;
- `API_LINKAGE.md`: business domain to frontend/API/backend mapping;
- `DATABASE_INDEX.md`: business grouping and schema discovery pointers;
- `DOC_REGISTRY.md`: source-file patterns and docs to synchronize;
- `ACCEPTANCE_WORKFLOW.md`: role resolution, development intake, independent acceptance, and the stop condition;
- `{service}/DOMAIN_MAP.md`: service-specific architecture and domain boundaries.

When acceptance is enabled, link the workflow and acceptance ledger from the knowledge map. When generating the doc registry, include `docs/acceptance/**` in the anti-recursion ignore paths and include the project's custom acceptance location when applicable. Generate architecture and domain maps only where the workspace supports them. Prefer compact tables and Mermaid diagrams with links over copied source code or full DDL. Sample representative controllers, API modules, entities, and migrations to establish links; label uncertain mappings as drafts instead of inventing them.

### 4. Add requested tool adapters

For every requested tool, identify its exact product and current supported instruction and hook mechanisms. Use official, current documentation for capabilities likely to change. Do not infer behavior from a similar product name. Follow the adapter protocol. If the same name maps to multiple products, ask a concise clarification after completing independent work.

An adapter can be a tracked repository file, an out-of-repository project instruction snippet, a tool-specific rule file, or a combination. It should point to the shared standard, explain how to select relevant knowledge docs, and carry only tool-specific syntax or setup steps. For instructions that users must paste or upload manually, generate a clearly named copy-ready artifact and tell the user where it belongs. Never claim a platform automatically loads a file unless that behavior is verified for the exact product.

**Documentation-sync hooks are the default for each requested adapter when that exact tool supports project-scoped hooks.** Research its current official hook events, file format, matchers, response contract, activation/trust requirements, and execution environment, then create a project-scoped hook and companion script that connects code edits to DOC_REGISTRY.md. Do not stop at documenting that hooks are possible. Preserve and merge existing hook configuration; never overwrite it. If hooks are unsupported or cannot reliably trigger an agent follow-up/check, record that limitation and provide the strongest supported fallback (such as rules-only), clearly stating that it is not automatic. See [the hook protocol](references/adapter-protocol.md#documentation-sync-hook-requirements).

### 5. Handle documentation-sync hooks and MCP per platform

For each requested adapter, apply the documentation-sync hook default in step 4. Hooks are platform-specific: create a separate project-scoped configuration/script for each supported tool, after verifying its exact current behavior. Do not assume .cursor/hooks.json, .codex/hooks.json, or one tool's event names, payloads, trust flow, or commands apply to another assistant. Do not modify user-global hook configuration.

For database-backed services, derive connection identity from the relevant project configuration when appropriate, keep credentials out of tracked files, provide a safe example/template, and state which database a tool is expected to use. Never index or describe a different database as a fallback. Obtain user authorization before connecting to or changing external systems when required by the available tools. MCP remains independent from documentation-sync hooks; never create or rewrite MCP configuration as a side effect of adding a hook unless the user requests it.
### 6. Verify and report

Check that:

- the canonical standard is identified in root instructions;
- links in the knowledge map and registry resolve;
- every adapter points to the same shared source and has its platform-specific files recorded;
- when acceptance is in scope, workflow and template links resolve, the entrypoints carry the mandatory acceptance rules, and doc-sync treats acceptance artifacts as documentation;
- preserved existing rules are not silently contradicted by new instructions;
- examples do not contain real secrets;
- requested validations that can be run succeed, or limitations are stated plainly.

Do not run project tests or build commands unless the user asks for testing or verification. Structural checks of generated skill/project docs are allowed when relevant. Report what was created or changed, how to activate any manual adapter, and any unverified capability.

## Typical request

After initialization, users can extend the same project by saying, for example:

> 给这个项目增加 Cloud Code 适配器

Resolve the requested product against the registry and current official docs, implement only that adapter, and add its name/aliases and behavior to `ADAPTER_REGISTRY.md`. The user should not need to explain the shared-standard architecture again. If the product name is ambiguous, ask which product they mean rather than registering a guessed identity.


