# Liferay Object SDK

## What This Is

An SDK Generator that consumes Liferay's Object Folder Definition JSON and generates fully-typed code — types, repositories with CRUD + bidirectional relationship navigation, a fluent query builder, and a central Manager entry point. Ships as a public npm package (`npx liferay-sdk generate`) and as a programmatic library. Initial target is TypeScript, with Java planned for a future milestone.

## Core Value

**One JSON in, fully-typed SDK out.** Change a field in Liferay, re-run the generator, and the compiler tells you everywhere that broke. Zero manual type maintenance, zero model drift between layers.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] Parse Object Folder Definition JSON into a normalized IR
- [ ] Parse optional picklist JSON sources from a directory or glob pattern and link them to fields via objectFieldSettings
- [ ] Validate input JSONs before parsing
- [ ] Generate TypeScript entity types (Entity, CreateInput, PutInput) per object
- [ ] Generate PicklistValue<K> with union types when picklist sources are provided (fallback to string)
- [ ] Generate common types (LiferayPage<T>, LiferayQueryParams, HttpClient interface)
- [ ] Generate Repository classes with CRUD methods (list, getById, getByERC, create, put, patch, delete, deleteByERC)
- [ ] Generate bidirectional relationship methods (parent→children via filter, child→parent via FK + getById)
- [ ] Generate repositories for system objects that appear in the Object Folder JSON (e.g., User with its specific REST path)
- [ ] Generate fluent QueryBuilder with typed methods for filter, sort, fields, page, nestedFields, nestedFieldsDepth, search, and aggregationTerms, plus a `.raw()` escape hatch for direct string/query-param injection
- [ ] Generate SDKConfig, createFetchClient() (fetch-based, universal Node 18+ / browser), LiferayAPIError
- [ ] Generate LiferayObjectManager as single entry point with typed repository properties
- [ ] Generate typesOnly mode (only types/ directory, no repositories/manager/config)
- [ ] Scope handling: siteId in global config, each repository applies or ignores based on object scope (site vs company)
- [ ] CLI: `generate` command with --input, --output, --lang, --picklists, --types-only flags, where --picklists accepts a directory or glob pattern
- [ ] CLI: `inspect` command (visualize objects, fields, relationships from JSON)
- [ ] CLI: support liferay-sdk.config.json with targets[] for multi-target generation
- [ ] CLI: objectFilter (include/exclude) per target
- [ ] Unit tests for parser (with a real object folder JSON fixture)
- [ ] Unit tests for TypeScript generator (validate output correctness)
- [ ] Integration validation: generated SDK compiles and works against real Liferay project

### Out of Scope

- Java generator — future milestone (Phase 3 in the current roadmap)
- Watch mode / live re-generation — Phase 3
- manyToMany relationships — Phase 3 (only oneToMany in current JSON)
- Batch operations — Phase 3
- Runtime validation of inputs — Phase 3
- OAuth2 built-in authentication — Phase 3
- Plugin system for custom generators — Phase 4
- Python generator — Phase 4
- Publishing documentation generation — Phase 4
- Direct Liferay API integration (fetch JSON via API instead of file) — Phase 4

## Context

- **Domain**: Liferay DXP custom Object development. Objects function as database tables exposed via Headless API. The SDK eliminates repeated boilerplate across frontend (React/Next.js) and backend (Node.js) layers.
- **Target users**: Development team building on Liferay DXP. The SDK will be published as a public npm package for the broader Liferay community.
- **Reference data**: A representative object folder export with custom and system objects, one-to-many relationships, and optional picklists available for testing.
- **Inspiration**: Prisma (DX, `prisma generate`), Supabase Client (`.from("table").select().eq()` pattern), OpenAPI Generator (multi-language).
- **FK field extraction**: From `objectFields` with businessType `Relationship`. Each field includes:
  - ID field name (e.g., `r_referrerReferral_c_referrerId`)
  - ERC field name via `objectFieldSettings` → `objectRelationshipERCObjectFieldName` (e.g., `r_referrerReferral_c_referrerERC`)
  - Parent object name via `objectFieldSettings` → `objectDefinition1ShortName`
  - nestedFields use the pure relationship name (e.g., `referrerReferral`)
- **Architecture**: 3-layer pipeline — Parser (reads JSON) → IR Schema (normalized model) → Generator (emits code). Generators never see raw JSON.
- **Runtime**: Universal — Node.js 18+ and browser. ESM pure module.
- **QueryBuilder contract**: Typed-first API for common query composition (`filter`, `sort`, `fields`, `nestedFields`, etc.) with a single `.raw()` escape hatch for direct Liferay query parameter injection when the typed surface is insufficient.

## Constraints

- **Tech stack**: TypeScript for the generator itself, compiled with tsc, ESM output
- **CLI framework**: Commander.js
- **Test framework**: Jest + ts-jest
- **Distribution**: Public npm package (`npx liferay-sdk generate`)
- **Generated code**: Zero runtime dependencies — vanilla TypeScript, fetch-based HTTP client
- **Module system**: ESM pure (no CJS dual-package)
- **Minimum Node**: 18+ (native fetch required for createFetchClient)

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| IR intermediária entre Parser e Generators | Desacopla formato Liferay dos generators, facilita novos targets | — Pending |
| System objects geram repository se aparecem no Object Folder JSON | User tem 8 relationships — precisa de navegação bidirecional funcional | — Pending |
| siteId global na config, aplicado por repo baseado no scope | Simplifica a API — dev não precisa saber scope de cada object | — Pending |
| FK extraction via objectFields (não objectRelationships) | objectFields contém o nome real do campo FK + ERC + parent name | — Pending |
| Child→parent: lê FK do entity child, chama getById no parent | 1 call quando já tem o child, 2 calls quando passa só o ID | — Pending |
| ESM puro, sem dual package | Moderno, tree-shakeable, alinhado com ecossistema 2025+ | — Pending |
| PicklistValue<K> como tipo próprio (não string) | Liferay retorna objeto {key, name, name_i18n}, não string | — Pending |
| HttpClient como interface injetável com createFetchClient default | Dev pode usar fetch, axios, undici — SDK não impõe | — Pending |
| QueryBuilder typed-first com `.raw()` centralizado | Mantém autocomplete e segurança no caminho comum sem bloquear casos avançados do OData/Liferay | — Pending |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd:transition`):
1. Requirements invalidated? → Move to Out of Scope with reason
2. Requirements validated? → Move to Validated with phase reference
3. New requirements emerged? → Add to Active
4. Decisions to log? → Add to Key Decisions
5. "What This Is" still accurate? → Update if drifted

**After each milestone** (via `/gsd:complete-milestone`):
1. Full review of all sections
2. Core Value check — still the right priority?
3. Audit Out of Scope — reasons still valid?
4. Update Context with current state

---
*Last updated: 2026-03-24 after initialization*
