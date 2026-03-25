# Project Research Summary

**Project:** Liferay Object SDK Generator
**Domain:** TypeScript SDK / Schema-to-Code Generator CLI (JSON-to-typed-code pipeline)
**Researched:** 2026-03-24
**Confidence:** HIGH

## Executive Summary

The Liferay Object SDK Generator is a schema-driven code generation tool that follows a well-established architecture used by Prisma, OpenAPI Generator, Morphir, and Fern: parse a schema into a normalized Intermediate Representation (IR), then feed that IR to language-specific generators that emit typed client code. Research across all four areas confirms this is a domain with strong prior art and clear best practices. The recommended approach is a 3-layer pipeline — Validator (Zod) -> Parser -> IR -> Generator(s) -> File Writer — implemented in TypeScript 5.8, using Commander.js for the CLI, a CodeWriter utility with string template literals for code emission, and Prettier for post-generation formatting. The stack is entirely ESM-first, targeting Node 20+ (develop against Node 22 LTS). TypeScript 6.0 released one day before research was conducted (2026-03-23) and should not be adopted yet — the ecosystem has not caught up.

The product's core value proposition is "One JSON in, fully-typed SDK out" with Prisma-quality DX: a single `LiferayObjectManager` entry point, a fluent QueryBuilder, bidirectional relationship navigation, and PicklistValue<K> union types unique to this generator. Every meaningful SDK in this space — Prisma, Supabase, Speakeasy, Stainless — ships all table-stakes features (typed CRUD, query builder, relationship navigation, structured errors, injectable HTTP client). Missing any of them makes the tool feel incomplete. The one clear differentiator beyond table stakes is the PicklistValue<K> typed union for Liferay's `{key, name}` picklist shape, which no existing generator handles correctly.

The primary risks are all architectural and must be resolved in Phase 1: a leaky IR that bleeds Liferay JSON conventions into generators; non-deterministic output that produces noisy git diffs; generated TypeScript that fails to compile due to missing `.js` ESM extensions or circular imports; and the single-type anti-pattern (Entity only) instead of the required three-type pattern (Entity / CreateInput / PutInput). All 8 identified critical pitfalls are Phase 1 concerns — there are no "defer and fix later" escape hatches for foundational architecture. Getting the IR boundary right is the single highest-leverage decision in the project.

## Key Findings

### Recommended Stack

The stack is ESM-first TypeScript 5.8 on Node 22 LTS. Node 20 reaches EOL in April 2026 — develop and test against Node 22. Every technology choice is well-validated and high-confidence, with one medium-confidence item (tsdown 0.x) that has a documented fallback.

**Core technologies:**
- **TypeScript ~5.8.3**: Language for the generator — battle-tested, full ESM, all tooling compatible. Do NOT upgrade to TS 6.0 until the ecosystem validates.
- **Commander.js ^14.0.3**: CLI framework — 122K+ dependents, de facto standard, Node 20+ required, dual CJS/ESM. v15 (ESM-only) ships May 2026, too soon to adopt.
- **Zod ^4.3.6**: Input validation — 14x faster than v3, 2.3x smaller, native `.toJSONSchema()`. Validates Object Folder Definition JSON and Picklists JSON before IR construction. Do NOT use Zod in generated code (violates zero-dependency constraint).
- **Vitest ^4.1.1**: Testing — native ESM, native TypeScript, zero config. Overrides the PROJECT.md Jest preference; Jest ESM support remains experimental in 2026 and requires `--experimental-vm-modules` plus ts-jest. Vitest wins on every axis for a greenfield ESM project.
- **String templates + CodeWriter utility**: Code emission — zero dependencies, debuggable, the Prisma pattern. Do NOT use ts-morph (15MB, overkill for new-file generation, TS 5.9 max, no confirmed TS 6 support) or Handlebars/EJS (loses type safety, adds non-TypeScript DSL).
- **Prettier ^3.6.2**: Post-generation formatting — programmatic `prettier.format()` in the File Writer, not per-emitter. Eliminates whitespace management from CodeWriter entirely.
- **tsdown ^0.20.3**: Build/bundle — Rolldown-powered successor to unmaintained tsup. Pin exact version due to 0.x status. Fallback: `tsc` with `"module": "NodeNext"`.
- **Biome**: Source code linting — single replacement for ESLint + Prettier on the generator's own source (distinct from Prettier's role formatting generated output).
- **picocolors ^1.1.x, ora ^9, cli-table3 ^0.6.5**: CLI UX — terminal colors, spinners, and table output. All lightweight, all ESM-compatible.

### Expected Features

Research against Prisma, Supabase, Speakeasy, Stainless, OpenAPI Generator, Fern, and liblab surfaces three clear tiers. Full feature matrix with dependency graph in `.planning/research/FEATURES.md`.

**Must have (table stakes) — all P1:**
- Full type safety: Entity, CreateInput, PutInput per object (three distinct types, not one)
- CRUD methods: list, getById, getByERC, create, put, patch, delete, deleteByERC
- Fluent QueryBuilder: filter(), sort(), fields(), page(), search(), nestedFields(), .raw()
- Bidirectional relationship navigation (parent->children, child->parent)
- LiferayObjectManager single entry point (Prisma-style `manager.tickets.list()`)
- PicklistValue<K> union types — unique to this generator; no other tool handles Liferay's `{key, name}` picklist shape correctly
- HttpClient interface + createFetchClient() — injectable; zero runtime dependencies in generated code
- LiferayAPIError with status, message, and request context
- Scope handling: site-scoped vs company-scoped URL construction, automatic and invisible to users
- Input validation with structured error messages (fail clearly, never silently)
- CLI generate command: `--input`, `--output`, `--lang`, `--picklists`, `--types-only`
- System object repositories (User alongside custom objects)
- Unit tests with a real object folder fixture; `tsc --noEmit --strict` on generated output in CI

**Should have (competitive advantage) — P2 after core validation:**
- CLI inspect command (schema visualization using parser + IR only, no generators needed)
- Config file (`liferay-sdk.config.json`) with `targets[]` for monorepo/multi-service workflows
- Object filtering per target (include/exclude list)
- Dry-run mode (`--dry-run` flag — lists files without writing)
- Generated code that reads like handwritten TypeScript (JSDoc on every public method)

**Defer (v2+) — P3/P4, driven by user feedback:**
- Java generator (P3 — IR is language-agnostic; adding Java = new `src/generators/java/` directory, no architectural change)
- Batch operations (P3 — different API semantics, partial failure handling, needs design)
- Watch mode (P3 — regeneration is fast enough for manual re-runs)
- OAuth2 convenience helpers (P3 — use HttpClient interface instead)
- Plugin system (P4 — premature without knowing what users actually want to customize)
- Direct Liferay API introspection (P4 — breaks offline/CI workflows; file-based input is correct for v1)

**Anti-features to explicitly avoid:**
- Runtime Zod validation in generated code (violates zero-dependency constraint)
- Automatic retry with backoff (interacts with auth refresh in application-specific ways)
- React hooks / framework-specific bindings (separate package concern)
- CJS dual-package (maintenance burden; all consumers can use ESM on Node 20+)
- Interactive CLI prompts (breaks CI/CD and `npx` workflows)

### Architecture Approach

The project follows the standard code generator pipeline, identical in shape to Prisma's DMMF pipeline, Morphir's Distribution->FileMap pipeline, and OpenAPI Generator's CodegenConfig hierarchy. Full component diagram and code examples in `.planning/research/ARCHITECTURE.md`.

**Major components:**
1. **CLI** (`src/cli/`) — thin orchestration shell; no business logic; Commander.js dispatching to core pipeline; same pipeline callable programmatically via `import`
2. **Validator + Parser** (`src/parser/`) — the ONLY module that ever touches raw Liferay JSON; fully resolves FK patterns, ERC references, picklist links, and relationship bidirectionality before producing IR; explicit module boundary enforced by integration test
3. **IR Schema** (`src/schema/types.ts`) — pure TypeScript interfaces/enums; no functions; no logic; the contract between parser and all generators; uses normalized FieldType enum (TEXT, INTEGER, BOOLEAN, DATE), not language-specific type strings
4. **Generator Registry** (`src/generators/`) — Strategy pattern mapping language string to generator implementation; adding Java in Phase 3 means adding a directory, not modifying existing code
5. **TypeScript Generator** (`src/generators/typescript/`) — emitter-per-concern modules (type-emitter, repository-emitter, query-builder-emitter, config-emitter, manager-emitter, barrel-emitter); each emitter is a pure function returning FileMap entries; typesOnly mode implemented by skipping non-type emitters
6. **FileMap** — `Record<string, string>` (path -> content); all output accumulated in memory before any disk write; enables dry-run, diff detection, and atomic writes; generators never write to disk
7. **File Writer** (`src/writer/`) — creates directories, writes files, runs Prettier, handles stale file cleanup; the ONLY module with filesystem side effects

**Key patterns to follow:**
- **Emitter-per-concern**: Each kind of generated file has its own module. Adding `typesOnly` mode = skipping non-type emitters, not scattered conditionals throughout.
- **CodeWriter utility**: Structured string builder managing indentation and block scoping. Use for anything with conditionals or nested blocks; prevents template spaghetti.
- **FileMap pattern**: Generators are pure functions. No disk I/O during generation. Atomic: if generation fails, no partial output on disk.
- **Parse-once, generate-many**: IR is constructed once and passed read-only to all generators. Config file `targets[]` runs multiple language generators from one parse.

### Critical Pitfalls

All 8 identified pitfalls must be addressed in Phase 1. The recovery costs for getting these wrong range from MEDIUM to HIGH (see `.planning/research/PITFALLS.md` recovery table).

1. **Leaky IR abstraction** — Generators start parsing Liferay JSON conventions themselves. Prevention: parser fully resolves FK patterns (`r_referrerReferral_c_referrerId` -> `{ fieldName, ercFieldName, parentObjectName, relationshipName }`), ERC references, and relationship bidirectionality before IR handoff. Test: no generator file imports from the parser module.

2. **Non-deterministic output** — Same input produces different output order across runs, causing noisy git diffs and flaky snapshots. (OpenAPI Generator shipped `SORT_MODEL_PROPERTIES` in v7.20.0 after years of complaints.) Prevention: sort all collections explicitly in IR construction (fields alphabetically, relationships by name, objects by name). CI: generate twice, diff output, fail on any difference.

3. **Generated code fails to compile** — Missing `.js` ESM extensions, circular imports between entity types and repositories, reserved word collisions in generated identifiers. Prevention: CI runs `tsc --noEmit --strict` on generated output from the object folder fixture from day one. Use `import type` for all entity cross-references. Generate `.js` extensions unconditionally. Maintain a reserved word blocklist.

4. **Single type instead of three-type pattern** — Reusing one Entity type for create/put/patch; `Partial<Entity>` for patch breaks create validation. Prevention: generate Entity (full response, system fields included), CreateInput (required fields mandatory, system fields omitted), PutInput (full replacement payload, system fields omitted), and derive patch payloads as `Partial<PutInput>`.

5. **System vs custom object asymmetry** — System objects (User) have different REST paths than custom objects. Prevention: IR stores `kind: 'custom' | 'system'` and `restContextPath` as-is from JSON. Never derive URLs from naming conventions. Test the system object path explicitly in the fixture data.

6. **Scope-unaware URL construction** — Site-scoped objects need `siteId` in URL; company-scoped do not. Uniform treatment causes runtime 404s. Prevention: IR stores `scope: 'site' | 'company'` per object. Repository internally decides URL pattern — invisible to SDK users.

7. **Picklist type matching fragility** — Picklist JSON and Object Folder JSON are independently exported, linked only by string ERC. Silent mismatch means all picklist fields fall back to `PicklistValue<string>`. Prevention: emit warnings for unmatched ERCs; provide `--strict-picklists` to promote to errors; IR stores `resolved: boolean` on picklist fields.

8. **String template spaghetti** — Template literals work for simple cases but become unmaintainable as conditionals accumulate. (GDS Singapore documented this progression.) Prevention: CodeWriter + small builder functions from the first generated file. Each builder function under 30 lines, independently testable. Prettier handles all whitespace.

## Implications for Roadmap

The architecture creates a natural phase structure with clear dependency ordering. All 8 pitfalls are Phase 1 concerns, making Phase 1 the most architecturally critical phase. The IR schema must be designed before writing a single line of parser or generator code.

### Phase 1: Foundation, Core Pipeline, and Full TypeScript Generation

**Rationale:** The IR schema is the highest-leverage architectural decision — both parser and all generators depend on it. All 8 critical pitfalls must be prevented here. The emitter-per-concern pattern and FileMap architecture must be established before the first generator function. Getting this right means Phase 2, 3, and 4 are incremental additions; getting it wrong means rewriting generators.

**Delivers:** A complete end-to-end generation pipeline for TypeScript. Running `npx liferay-sdk generate` produces Entity/CreateInput/PutInput types, CRUD repositories with relationship methods, QueryBuilder, HttpClient config, and LiferayObjectManager. The object folder fixture generates code that compiles with `tsc --noEmit --strict`.

**Addresses (all P1 features from FEATURES.md):**
- Parser + IR + Input Validation
- TypeScript Type Generation (Entity, CreateInput, PutInput per object)
- PicklistValue<K> Union Types with picklist JSON linking and warning on mismatch
- Repository CRUD Generation (all 8 methods: list, getById, getByERC, create, put, patch, delete, deleteByERC)
- Relationship Methods (bidirectional: parent->children and child->parent)
- QueryBuilder Generation (filter, sort, fields, page, search, nestedFields, .raw())
- HttpClient interface + createFetchClient()
- LiferayObjectManager single entry point
- Scope handling (site/company automatic URL construction)
- Structured Error Handling (LiferayAPIError)
- CLI generate command with all flags
- System Object repositories
- Unit tests (parser + generator) with an object folder fixture; CI compiles generated output

**Must prevent (from PITFALLS.md):**
- Leaky IR: parser resolves all Liferay conventions; no generator imports from parser
- Non-deterministic output: sort all collections in IR construction; CI diffing check
- Compile failures: `tsc --noEmit --strict` on generated output in CI from day one
- Single-type pattern: three types per entity from the first generated entity
- Scope-unaware URLs: `scope: 'site' | 'company'` in IR, repository decides
- System/custom asymmetry: `kind` discriminator and `restContextPath` in IR

**Build order within Phase 1 (from ARCHITECTURE.md — respects dependencies):**
1. `src/schema/types.ts` — IR interfaces and FieldType enum (design this first, everything depends on it)
2. `src/generators/base.ts`, `naming.ts`, `code-writer.ts` — generator foundation
3. `src/parser/validator.ts`, `parser/index.ts`, `parser/picklist-parser.ts` — parser
4. TypeScript emitters incrementally: type-emitter -> common-emitter -> picklist-emitter -> repository-emitter -> query-builder-emitter -> config-emitter -> manager-emitter -> barrel-emitter
5. `src/writer/index.ts` — FileMap to disk
6. `src/cli/` — thin CLI shell wiring everything together

### Phase 2: Developer Experience and Workflow Features

**Rationale:** Once the core pipeline is validated against real Liferay projects, add the workflow features that make the tool adoptable in monorepo and multi-service setups. These all depend on a stable core pipeline — building them before validation means iterating on top of potentially wrong output.

**Delivers:** Schema exploration without generation, monorepo support via config file with multiple targets, object filtering per target, and dry-run preview for re-generation confidence.

**Addresses (P2 features from FEATURES.md):**
- CLI inspect command (parser + IR only; no generators needed; validates the parsing pipeline as a standalone artifact)
- Config file (`liferay-sdk.config.json`) with `targets[]` — parse once, generate per target
- Object filtering per target (include/exclude by object name)
- Dry-run mode (`--dry-run` flag)
- Types-only mode polish (already gated by emitter selection in Phase 1; Phase 2 adds UX around it)

**Uses from STACK.md:**
- cli-table3 for inspect command table output
- ora for spinners during multi-target generation
- Generator Registry Strategy pattern exercised by multi-target config

### Phase 3: Java Generator

**Rationale:** The IR uses a FieldType enum (not TypeScript type strings), making it language-agnostic by design. Adding Java = adding `src/generators/java/` with parallel emitter structure. No changes to parser, IR, or TypeScript generator. This phase validates the Strategy pattern and multi-language IR design. Timing should be driven by user demand signals from Phase 1/2 deployments.

**Delivers:** Java typed client generation from the same Object Folder Definition JSON. Same CLI, new `--lang java` flag, same config file targets.

**Addresses (P3 features from FEATURES.md):**
- Java generator with typed CRUD, repository pattern, builder-style QueryBuilder equivalent

**Implements from ARCHITECTURE.md:**
- `src/generators/java/` directory with Java-specific emitters
- Generator Registry entry for `"java"` language target
- Java type mappings: FieldType.TEXT -> String, FieldType.INTEGER -> Integer, etc.

### Phase 4: Advanced Features

**Rationale:** These require real user feedback to design correctly. Plugin systems built before knowing what needs customization are wrong by definition. Direct API introspection, batch operations, and documentation generation are distinct enough product concerns that premature investment risks building the wrong thing.

**Delivers:** Extensibility and advanced integration for production-scale Liferay deployments.

**Addresses (P4 features from FEATURES.md):**
- Batch operations (separate `.batch` namespace, different error semantics for partial failures)
- Direct Liferay API introspection (fetch schema from a running instance — explicitly out of scope for v1 and deferred to a future milestone)
- Plugin system for custom generators (after real users reveal actual extension needs)
- Python generator (third language target)

### Phase Ordering Rationale

- **IR schema before everything:** Both parser and all generators depend on it. This is the critical path that the build order within Phase 1 reflects explicitly.
- **Parser before generators:** Generators consume IR; they cannot be written without knowing the IR shape. Emitter-per-concern allows incremental delivery within Phase 1 (type emitter working first, then repository, etc.) — types-only mode can be demonstrated early.
- **TypeScript before Java:** Java generator validates the IR language-agnosticism. If the IR contains TypeScript-isms, they surface when implementing the Java generator. Phase 3 is the architectural bet validation.
- **Inspect before config file:** Inspect validates the parser pipeline in isolation. It is a natural Phase 2 checkpoint before config file adds orchestration complexity.
- **Config file before object filtering:** Object filtering per target is only meaningful when a config file defines multiple targets.
- **Advanced features last:** Batch operations and plugin systems need real usage data to design correctly. Building them first means guessing at extension points that are extremely hard to change once published.

### Research Flags

**Phases needing deeper research during planning (`/gsd:research-phase` recommended):**
- **Phase 3 (Java generator):** Java SDK conventions for typed HTTP clients (OkHttp vs Java HttpClient vs Retrofit), Java builder pattern specifics for QueryBuilder equivalent, Maven vs Gradle packaging for generated output. Standard in Java ecosystem but requires language-specific research not covered here.
- **Phase 4 (Batch operations):** Liferay's batch API has different endpoints, different error semantics (partial failures), and different pagination from individual CRUD. Needs Liferay API documentation research before design.

**Phases with standard patterns (skip research-phase):**
- **Phase 1 (Core pipeline):** Architecture is well-documented across Prisma, Morphir, and OpenAPI Generator. All 8 pitfalls are enumerated with prevention strategies. Established patterns apply directly.
- **Phase 2 (DX features):** CLI inspect, config file, dry-run — all standard CLI tool patterns. No novel design needed.

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | HIGH | All primary technologies verified against official npm registries and official docs. Version choices are specific and justified. The one medium-confidence item (tsdown 0.x) has a documented tsc fallback. |
| Features | HIGH | Benchmarked against 8+ SDK generators with published feature matrices. Table stakes are consistent across all comparisons. Differentiators are specific to Liferay's data model (PicklistValue<K>, scope handling, system objects). |
| Architecture | HIGH | Pipeline pattern verified in Prisma source (DMMF), Morphir documentation, OpenAPI Generator codebase, and Fern. IR design principles cross-referenced with LLVM documentation. Pattern is industry standard. |
| Pitfalls | HIGH | All 8 pitfalls sourced from documented real-world failures: OpenAPI Generator GitHub issues (non-deterministic output, required vs optional confusion), Mux post-mortem (validation gaps), GDS Singapore case study (template spaghetti), Prisma blog (output location). Not theoretical. |

**Overall confidence:** HIGH

### Gaps to Address

- **tsdown 0.x stability:** Monitor tsdown releases. If a breaking change occurs during development, fall back to `tsc` with `"module": "NodeNext"`. This is a known risk with a documented mitigation.
- **Liferay OData filter syntax deviations:** Liferay's OData subset differs from the full spec (e.g., `contains` instead of `substringof`). The QueryBuilder's filter DSL must be validated against a real Liferay DXP instance during Phase 1, not just the OData spec.
- **ManyToMany relationships:** Not present in the current object folder fixture JSON. The architecture assumes bidirectional one-to-many. If ManyToMany relationships exist in real Object Folder exports, the IR relationship model may need extension. Validate during Phase 1 by checking broader export samples.
- **TypeScript 6.0 ecosystem readiness:** TS 6.0 released 2026-03-23. Monitor Vitest, tsdown, and Zod compatibility over the next 1-2 months. Plan an upgrade milestone after the ecosystem validates.
- **Liferay DXP version compatibility:** The Object Folder Definition JSON format may differ between DXP 7.4, 2024.Q1, and 2025.Q1. The parser's Zod schemas should be validated against exports from multiple DXP versions. Document supported versions explicitly in v1.

## Sources

### Primary (HIGH confidence — verified against official sources)
- [Commander.js npm](https://www.npmjs.com/package/commander) — version 14.0.3, Node >=20 requirement verified
- [Zod v4 release notes](https://zod.dev/v4) — performance improvements, `.toJSONSchema()`, TS 5.5+ requirement
- [Vitest npm](https://www.npmjs.com/package/vitest) — version 4.1.1 confirmed, native ESM
- [TypeScript 6.0 announcement](https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/) — released 2026-03-23, ecosystem migration in progress
- [Node.js release schedule](https://nodejs.org/en/about/previous-releases) — Node 20 EOL April 2026, Node 22 LTS until April 2027
- [tsdown documentation](https://tsdown.dev/guide/) — migration from tsup, Rolldown-powered, v0.20.3
- [Prisma Client Generation Pipeline - DeepWiki](https://deepwiki.com/prisma/prisma/2.1-client-generation-pipeline) — DMMF design, FileMap pattern, emitter architecture
- [Prisma ARCHITECTURE.md](https://github.com/prisma/prisma/blob/main/ARCHITECTURE.md) — pipeline structure, generator registry
- [Morphir TypeScript API](https://morphir.finos.org/docs/typescript-api/) — IR type system, Distribution -> FileMap pipeline
- [OpenAPI Generator Customization](https://openapi-generator.tech/docs/customization/) — CodegenConfig interface, per-language hierarchy
- [Speakeasy TypeScript SDK Methodology](https://www.speakeasy.com/docs/sdks/languages/typescript/methodology-ts) — feature matrix, runtime validation tradeoffs
- [Building Great SDKs (Pragmatic Engineer)](https://newsletter.pragmaticengineer.com/p/building-great-sdks) — table stakes, DX expectations, anti-patterns
- [Using nestedFields to Query Related Entries - Liferay Learn](https://learn.liferay.com/w/dxp/integration/headless-apis/object-apis/custom-object-apis/using-nestedfields-to-query-related-entries) — system object limitations, depth performance

### Secondary (MEDIUM confidence — community consensus, multiple sources agree)
- [Speakeasy vs Stainless vs Fern Comparison](https://www.speakeasy.com/blog/choosing-an-sdk-vendor) — SDK vendor feature comparison
- [8 SDK Generators Review (Nordic APIs)](https://nordicapis.com/review-of-8-sdk-generators-for-apis-in-2025/) — cross-tool feature comparison
- [Writing a TypeScript Code Generator: Templates vs AST - GDS Singapore](https://medium.com/singapore-gds/writing-a-typescript-code-generator-templates-vs-ast-ab391e5d1f5e) — template literal vs AST tradeoffs, template spaghetti case study
- [An adventure in OpenAPI V3 code generation - Mux](https://www.mux.com/blog/an-adventure-in-openapi-v3-api-code-generation) — real-world pitfalls post-mortem
- [OpenAPI Generator - Issue #7490](https://github.com/OpenAPITools/openapi-generator/issues/7490) — community frustrations with generated code quality, non-deterministic output evidence
- [Prisma GitHub Discussion #2590](https://github.com/prisma/prisma/discussions/2590) — types-only mode community demand evidence

### Tertiary (LOW confidence — single source or inference, needs validation)
- Liferay DXP JSON export format stability across DXP versions — assumed consistent; needs multi-version validation during Phase 1
- ManyToMany relationship handling in Object Folder JSON — inferred from architecture; no fixture data to validate against
- tsdown 0.x stability for production builds — reported as actively developed by Vite team but no long-term track record; documented fallback to tsc

---
*Research completed: 2026-03-24*
*Ready for roadmap: yes*
