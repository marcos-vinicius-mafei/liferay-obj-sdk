# Feature Research

**Domain:** SDK Generator / Typed Client Code Generation from Schema
**Researched:** 2026-03-24
**Confidence:** HIGH

Research based on analysis of: Prisma Client, Supabase Client (postgrest-js), tRPC, OpenAPI Generator, Speakeasy, Fern, Stainless, liblab, APIMatic. Cross-referenced with Pragmatic Engineer's "Building Great SDKs" analysis and Speakeasy's TypeScript SDK generator comparison matrix.

## Feature Landscape

### Table Stakes (Users Expect These)

Features users assume exist. Missing these = product feels incomplete or broken.

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| **Full type safety on all operations** | Every SDK generator (Prisma, Supabase, Speakeasy, Stainless) ships typed CRUD. Users expect autocomplete and compile-time errors for every method call, argument, and return value. Without this the generator has no reason to exist. | HIGH | Core value proposition. Entity types, CreateInput, PutInput, response wrappers. Already planned in PROJECT.md. |
| **CRUD operations (list, get, create, update, delete)** | Universal across Prisma (.findMany, .create, .update(), .delete()), Supabase (.from().select(), .insert(), .update(), .delete()), and every OpenAPI-generated client. This is the bare minimum for a data SDK. | MEDIUM | Already planned. Include getById, getByERC, create, put, patch, delete, deleteByERC. |
| **Fluent query builder (filter, sort, pagination)** | Supabase's .eq().gt().order().range() and Prisma's where/orderBy/skip/take set the expectation. Developers refuse to hand-craft query strings. The builder must produce type-safe filter/sort expressions. | HIGH | Already planned. filter(), sort(), fields(), page(), search(), aggregationTerms(). Map to Liferay's headless API query params. |
| **Relationship navigation** | Prisma's include/select for relations and Supabase's nested select with foreign table joins are expected. Users who model data with relationships need to traverse them without manual ID lookups. | HIGH | Already planned. Bidirectional: parent->children via filter, child->parent via FK + getById. nestedFields support. |
| **Schema-driven generation (single source of truth)** | Every tool in this category (Prisma schema, OpenAPI spec, Supabase database introspection) starts from a single schema definition. "One schema in, typed SDK out" is the fundamental contract. | MEDIUM | Parser reads Object Folder Definition JSON. IR layer ensures generators never see raw Liferay JSON. |
| **CLI with generate command** | `prisma generate`, `openapi-generator-cli generate`, `supabase gen types`. Every code generator is CLI-first. Users expect npx-friendly execution with clear flags. | LOW | Already planned. `npx liferay-sdk generate --input --output --lang`. |
| **Configurable output directory** | Every generator lets you choose where output goes. Prisma uses the `output` field in generator block, OpenAPI Generator uses `-o` flag. Non-negotiable for monorepo and multi-project setups. | LOW | Already planned via --output flag. |
| **Structured error handling** | Speakeasy generates typed errors, Stainless maps HTTP status codes to specific exception classes, Prisma has PrismaClientKnownRequestError. Users expect to catch errors with meaningful types, not raw HTTP status codes. | MEDIUM | LiferayAPIError is planned. Should include status code, error message, and request context. Distinguish between network errors, validation errors, and API errors. |
| **Injectable/configurable HTTP client** | Speakeasy and Stainless both default to fetch but allow custom HTTP implementations. The Pragmatic Engineer article emphasizes this for enterprise adoption (proxies, interceptors, logging). Users working in different environments need this flexibility. | MEDIUM | Already planned. HttpClient as interface with createFetchClient() default. Supports fetch, axios, undici. |
| **Zero or minimal runtime dependencies in generated code** | Speakeasy targets minimal third-party deps. Stainless generates standalone code. Generated SDK code that drags in a dependency tree is a dealbreaker for teams with strict dependency policies. | LOW | Already decided: zero runtime dependencies, vanilla TypeScript, fetch-based. Strong decision. |
| **Input validation on schema** | Every generator validates its input schema before attempting generation. Prisma validates the schema file, OpenAPI Generator validates the spec. Failing silently on malformed input destroys trust. | MEDIUM | Already planned. Validate Object Folder Definition JSON and Picklists JSON before parsing. Clear error messages for malformed input. |
| **Pagination support** | Prisma (skip/take, cursor-based), Supabase (.range()), Speakeasy (auto-pagination via async iterables). Any API that returns lists needs pagination. Without it, users hit memory limits or write their own wrappers. | MEDIUM | LiferayPage<T> wrapper and page()/pageSize() in QueryBuilder are planned. Liferay uses offset-based pagination. |
| **Scope/context configuration** | Supabase requires project URL and anon key. Prisma requires DATABASE_URL. Every SDK needs a central configuration point for base URL, auth, and environment-specific settings. | LOW | SDKConfig with baseURL, auth headers, siteId. Already planned. |

### Differentiators (Competitive Advantage)

Features that set the product apart. Not required, but create significant value for the Liferay ecosystem specifically.

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| **Single entry point Manager pattern** | Prisma's `prisma.user.findMany()` pattern is beloved because you never import individual repositories. A `manager.tickets.list()` pattern with autocomplete across all objects is dramatically better DX than importing 11 separate repository classes. Most OpenAPI generators produce disconnected client classes. | MEDIUM | LiferayObjectManager already planned. This is where the SDK feels like Prisma, not like OpenAPI Generator output. Key differentiator. |
| **Picklist union types** | No other Liferay SDK generator handles picklists as typed unions. Liferay returns picklist values as `{key, name, name_i18n}` objects, not strings. Generating `PicklistValue<'active' \| 'inactive'>` gives compile-time safety on enum-like fields that raw string typing misses. | MEDIUM | Already planned. PicklistValue<K> with fallback to string when picklist JSON not provided. Unique to this generator. |
| **Types-only generation mode** | Prisma's community has requested this for years (GitHub discussion #2590 has significant engagement) but Prisma still doesn't support it natively. Teams that already have their own API layer just want the types. Offering `--types-only` out of the box is a clear win. | LOW | Already planned. Generates only types/ directory. Low complexity since it's just skipping repository/manager/config generation. |
| **Inspect/visualize command** | `prisma studio` and GraphQL Playground let developers explore their schema visually. An `inspect` command that shows objects, fields, relationships, and field types from the JSON helps developers understand their data model without opening Liferay's admin UI. | LOW | Already planned. CLI `inspect` command. Could output a tree view or table to terminal. Low effort, high perceived value. |
| **Multi-target config file** | SDKgen supports defining multiple targets in a config file for different output languages/configurations. A `liferay-sdk.config.json` with `targets[]` lets teams generate TypeScript for frontend AND Java for backend from the same JSON, or generate different subsets (objectFilter) for different microservices. | MEDIUM | Already planned. Config file with targets[], each with its own output path, language, and objectFilter. Critical for monorepo workflows. |
| **Object filtering (include/exclude)** | Most SDK generators are all-or-nothing. When your Object Folder has 50 objects but a frontend only needs 5, generating all 50 wastes compilation time and pollutes autocomplete. Selective generation per target is a meaningful workflow improvement. | LOW | Already planned per target in config. Simple include/exclude list by object name. |
| **Automatic scope handling (site vs company)** | Liferay-specific: site-scoped objects need siteId in the URL path, company-scoped objects don't. Making developers figure this out per-object is error-prone. The generator knows each object's scope from the JSON and can wire it automatically. | LOW | Already planned. siteId in global config, each repository applies or ignores based on object scope metadata. Invisible to the user. |
| **System object support** | Most generators only handle custom objects. When User (a system object) appears in your Object Folder because it has relationships to custom objects, generating its repository enables complete relationship traversal. Without it, bidirectional navigation breaks at system object boundaries. | MEDIUM | Already planned. Detect system objects from JSON, generate repositories with correct REST paths (different from custom objects). |
| **Dry-run / preview mode** | AWS SDK migration tool and Hygraph Management SDK both offer dry-run modes. Showing what files WOULD be generated (and diffing against existing output) before writing builds confidence, especially for re-generation after schema changes. | LOW | Not yet planned. Implement as `--dry-run` flag that lists files to be created/modified without writing. Low effort, high trust value. |
| **Generated code that reads like handwritten code** | Fern and Stainless emphasize "hand-written quality" as a key differentiator over OpenAPI Generator's notoriously ugly output. If the generated code is readable, developers trust it more and can debug issues without understanding the generator internals. | MEDIUM | Architecture decision: use clean templates, idiomatic TypeScript (async/await, proper naming), minimal boilerplate. Not a feature per se but a quality standard that must permeate all generation. |

### Anti-Features (Commonly Requested, Often Problematic)

Features that seem good but create significant problems for this specific project scope.

| Feature | Why Requested | Why Problematic | Alternative |
|---------|---------------|-----------------|-------------|
| **Runtime validation (Zod/io-ts) in generated code** | Speakeasy uses Zod for runtime validation. Seems like extra safety. | Adds a runtime dependency to generated code (violates zero-dependency constraint). Doubles the generated code size. Liferay's API is the source of truth -- validating responses client-side is belt-and-suspenders that slows down every request. For a first-party SDK generator where you control the API, compile-time types are sufficient. | Rely on TypeScript's compile-time type checking. If runtime validation is needed later (Phase 3), make it opt-in via a flag, not default. |
| **Automatic retries with exponential backoff** | Speakeasy, Stainless, and enterprise SDKs build this in. Seems production-ready. | The generated SDK targets both browser and Node.js. Retry logic interacts with auth token refresh, rate limiting, and request idempotency in ways that are highly application-specific. Building generic retry logic that works correctly for all Liferay deployments is a rabbit hole. | Provide the HttpClient interface so users can wrap fetch with their own retry logic (e.g., ky, got, or custom middleware). Document the pattern. |
| **React Hooks / framework-specific bindings** | Speakeasy generates TanStack Query hooks. Seems like great DX for React developers. | Couples the SDK to a specific UI framework. The SDK should work in React, Vue, Angular, Node.js, Deno, and plain scripts. Framework bindings are a separate package concern, not a generator concern. Maintaining hooks for multiple frameworks is a maintenance multiplier. | Generate a clean async API that any framework integration can wrap. A separate `@liferay-sdk/react` package could exist later but is not the generator's job. |
| **Watch mode / live re-generation** | GraphQL Code Generator supports --watch. Seems like great DX during development. | Requires file system watchers, adds complexity to the CLI, and the schema JSON rarely changes during a dev session (it changes when you modify Objects in Liferay admin, not during coding). The regeneration cycle is fast enough that manual re-run is fine for v1. | Ship without watch mode. Add in Phase 3 if user feedback demands it. `npx liferay-sdk generate` is already fast. |
| **Direct Liferay API introspection (fetch schema via API)** | Instead of exporting JSON and passing it as a file, connect directly to Liferay and pull the schema. Seems more convenient. | Requires authentication handling, network configuration, and Liferay version compatibility. Breaks offline generation workflow. Adds a hard dependency on a running Liferay instance. File-based input is simpler, testable, and CI-friendly. | Keep file-based input for v1. Add API-based introspection as an optional convenience in Phase 4 (already in PROJECT.md out-of-scope list). |
| **Plugin system for custom generators** | OpenAPI Generator supports custom templates and generators. Extensibility seems valuable. | Premature abstraction. Before you know what users want to customize, building a plugin API means guessing at extension points. Plugin APIs are extremely hard to change once published. The IR layer already enables adding new language generators without plugins. | Build the IR cleanly so adding Java/Python generators is straightforward internally. Defer plugin system to Phase 4 after real user feedback reveals what needs customization. |
| **Batch operations (bulk create/update/delete)** | Prisma has createMany, updateMany, deleteMany. Seems like a natural extension. | Liferay's batch API has different endpoints and behavior than individual CRUD. Batch operations have different error semantics (partial failures), different pagination, and different auth scoping. Mixing batch and single-entity APIs in the same repository muddies the interface. | Defer to Phase 3. When implemented, consider a separate `.batch` namespace on the manager rather than overloading repository methods. |
| **GraphQL support alongside REST** | Liferay exposes both REST and GraphQL APIs. Seems complete to support both. | Two completely different query patterns, response shapes, and error formats. The SDK architecture (Repository + QueryBuilder) is REST-oriented. Adding GraphQL would require a parallel generation pipeline. The REST API is the primary integration path for Liferay Objects. | Focus exclusively on REST/headless API. GraphQL is a different product. |
| **OAuth2 built-in authentication** | Enterprise deployments use OAuth2. Seems essential. | OAuth2 flows (authorization code, client credentials, refresh tokens) are complex, environment-specific, and often handled by API gateways or auth middleware. Baking OAuth2 into the generated SDK means maintaining token lifecycle management, storage, and refresh logic across browser and Node.js. | Provide clear HttpClient interface documentation for auth. Users pass pre-authenticated fetch or add auth headers via interceptors. Add OAuth2 convenience as opt-in in Phase 3. |
| **Documentation generation from schema** | Fern's strongest feature is auto-generating API docs alongside SDKs. | Documentation generation is an entirely separate output format (HTML/Markdown) with its own concerns (styling, hosting, search). It's a different product. Building it into the SDK generator bloats the scope for a different audience (consumers reading docs vs developers using code). | Defer to Phase 4. The generated TypeScript code IS the documentation via JSDoc comments and type signatures. IDE hover gives instant docs. |

## Feature Dependencies

```
[Input Validation]
    └──requires──> [Parser (JSON to IR)]
                       └──requires──> [IR Schema (normalized model)]
                                          ├──requires──> [Type Generation (Entity, CreateInput, PutInput)]
                                          │                  └──enhances──> [PicklistValue<K> union types]
                                          │
                                          ├──requires──> [Repository Generation (CRUD methods)]
                                          │                  ├──requires──> [Type Generation]
                                          │                  ├──requires──> [HttpClient interface]
                                          │                  ├──enhances──> [Relationship methods]
                                          │                  └──enhances──> [Scope handling (site vs company)]
                                          │
                                          ├──requires──> [QueryBuilder Generation]
                                          │                  └──enhances──> [Repository Generation]
                                          │
                                          └──requires──> [Manager Generation (single entry point)]
                                                             └──requires──> [Repository Generation]

[CLI generate command]
    └──requires──> [Parser + IR + All Generators]

[CLI inspect command]
    └──requires──> [Parser + IR] (no generators needed)

[Config file (targets[])]
    └──requires──> [CLI generate command]
    └──enhances──> [Object filtering]

[Types-only mode]
    └──requires──> [Type Generation]
    └──conflicts──> [Repository Generation, Manager Generation] (skips these)

[Dry-run mode]
    └──requires──> [CLI generate command]
    └──enhances──> [Config file] (preview multi-target output)
```

### Dependency Notes

- **Repository Generation requires Type Generation:** Repositories reference entity types in method signatures. Types must be generated first or in the same pass.
- **Manager Generation requires Repository Generation:** Manager aggregates repositories. Cannot exist without them.
- **QueryBuilder enhances Repository Generation:** Repositories use QueryBuilder for list operations. QueryBuilder is useless without repositories to execute queries.
- **Inspect requires only Parser + IR:** This is why inspect can ship early -- it validates the parsing pipeline without needing generators.
- **Types-only mode conflicts with Repository/Manager Generation:** It deliberately skips these. The flag gates which generator stages run.
- **Config file enhances Object filtering:** Per-target objectFilter is only meaningful with a config file that defines multiple targets.
- **PicklistValue<K> enhances Type Generation:** Optional enrichment. Types work with plain `string` when picklist JSON is not provided.

## MVP Definition

### Launch With (v1)

Minimum viable product -- what's needed to validate the core value proposition of "One JSON in, fully-typed SDK out."

- [ ] **Parser + IR** -- Foundation. Everything else depends on this.
- [ ] **Input validation** -- Fail clearly on bad JSON. Trust is built on clear errors.
- [ ] **TypeScript type generation** -- Entity, CreateInput, PutInput per object. The minimum "types-only" value.
- [ ] **PicklistValue<K> types** -- With optional picklist JSON input. Falls back to string.
- [ ] **Common types** -- LiferayPage<T>, LiferayQueryParams, HttpClient interface, SDKConfig.
- [ ] **Repository generation with CRUD** -- list, getById, getByERC, create, put, patch, delete, deleteByERC.
- [ ] **Relationship methods** -- Bidirectional navigation (parent->children, child->parent).
- [ ] **System object repositories** -- When present in Object Folder JSON (e.g., User).
- [ ] **QueryBuilder** -- filter, sort, fields, page, nestedFields, search, aggregationTerms, .raw().
- [ ] **Scope handling** -- siteId applied automatically per object scope.
- [ ] **HttpClient + createFetchClient()** -- Fetch-based, universal Node 18+ / browser.
- [ ] **LiferayAPIError** -- Structured error type with status, message, context.
- [ ] **LiferayObjectManager** -- Single entry point with typed repository properties.
- [ ] **CLI generate command** -- --input, --output, --lang, --picklists, --types-only flags.
- [ ] **Unit tests** -- Parser tests with a real object folder fixture, generator output validation.

### Add After Validation (v1.x)

Features to add once the core generation pipeline is proven correct against real Liferay projects.

- [ ] **CLI inspect command** -- Trigger: users want to explore their schema before generating. Low effort.
- [ ] **Config file (liferay-sdk.config.json)** -- Trigger: users adopt SDK in monorepo or multi-service setups.
- [ ] **Object filtering (include/exclude)** -- Trigger: users with large Object Folders complain about unnecessary code.
- [ ] **Dry-run mode (--dry-run)** -- Trigger: users want to preview re-generation impact after schema changes.
- [ ] **Types-only mode polish** -- Trigger: teams that only want types for their own API layer.

### Future Consideration (v2+)

Features to defer until the TypeScript generator is production-stable and user feedback guides priorities.

- [ ] **Java generator** -- Planned for a future milestone after the TypeScript generator is stable. Requires new generator implementation but the IR is language-agnostic.
- [ ] **Watch mode** -- Phase 3. Only if users demand faster feedback loops during development.
- [ ] **Batch operations** -- Phase 3. Different API semantics, needs careful design.
- [ ] **Runtime validation (opt-in)** -- Phase 3. Only if compile-time types prove insufficient.
- [ ] **OAuth2 convenience** -- Phase 3. Only for teams that can't use API gateway auth.
- [ ] **ManyToMany relationships** -- Phase 3. Not present in current JSON fixtures; needs real data.
- [ ] **Plugin system** -- Phase 4. Only after real users reveal what needs customization.
- [ ] **Python generator** -- Phase 4. Third language target.
- [ ] **Direct API introspection** -- Phase 4. Fetch JSON from running Liferay instance.
- [ ] **Documentation generation** -- Phase 4. Separate concern from code generation.

## Feature Prioritization Matrix

| Feature | User Value | Implementation Cost | Priority |
|---------|------------|---------------------|----------|
| Parser + IR + Input Validation | HIGH | MEDIUM | P1 |
| TypeScript Type Generation | HIGH | MEDIUM | P1 |
| PicklistValue<K> Union Types | HIGH | LOW | P1 |
| Repository CRUD Generation | HIGH | MEDIUM | P1 |
| Relationship Methods | HIGH | HIGH | P1 |
| QueryBuilder Generation | HIGH | HIGH | P1 |
| HttpClient + createFetchClient | HIGH | LOW | P1 |
| LiferayObjectManager | HIGH | LOW | P1 |
| Scope Handling (site/company) | HIGH | LOW | P1 |
| Structured Error Handling | HIGH | LOW | P1 |
| CLI generate Command | HIGH | LOW | P1 |
| System Object Repositories | MEDIUM | MEDIUM | P1 |
| Unit Tests (parser + generator) | HIGH | MEDIUM | P1 |
| CLI inspect Command | MEDIUM | LOW | P2 |
| Config File (targets[]) | MEDIUM | MEDIUM | P2 |
| Object Filtering | MEDIUM | LOW | P2 |
| Dry-run Mode | MEDIUM | LOW | P2 |
| Types-only Mode | MEDIUM | LOW | P2 |
| Java Generator | MEDIUM | HIGH | P3 |
| Watch Mode | LOW | MEDIUM | P3 |
| Batch Operations | MEDIUM | HIGH | P3 |
| OAuth2 Convenience | LOW | HIGH | P3 |
| Plugin System | LOW | HIGH | P3 |

**Priority key:**
- P1: Must have for launch -- validates the core value proposition
- P2: Should have, add after core validation -- enhances workflows
- P3: Nice to have, future consideration -- driven by user feedback

## Competitor Feature Analysis

| Feature | Prisma | Supabase Client | OpenAPI Generator | Speakeasy | Our Approach |
|---------|--------|-----------------|-------------------|-----------|--------------|
| Type safety | Full (generated from schema) | Full (generated from DB introspection) | Partial (varies by generator quality) | Full (with Zod runtime validation) | Full compile-time types from Object Folder JSON. No runtime validation overhead. |
| CRUD operations | findMany, findUnique, create, update, delete, upsert | select, insert, update, delete, upsert | Generated per endpoint | Generated per endpoint | CRUD per repository: list, getById, getByERC, create, put, patch, delete, deleteByERC |
| Query builder | where, orderBy, select, include, skip, take | .eq(), .gt(), .order(), .range(), .select() | N/A (raw method calls) | N/A (raw method calls) | Fluent builder: filter(), sort(), fields(), page(), search(), nestedFields() |
| Relationship navigation | include/select with nested relations | Nested select with foreign key joins | N/A | N/A | Bidirectional: parent->children (filter), child->parent (FK + getById) |
| Single entry point | prisma.model.method() | supabase.from('table').method() | Separate client classes | Separate client classes | manager.objectName.method() -- Prisma-inspired, best-in-class pattern |
| Schema input | .prisma schema file | Database introspection | OpenAPI spec (JSON/YAML) | OpenAPI spec | Object Folder Definition JSON + optional Picklists JSON |
| Generated code quality | Clean, idiomatic | N/A (library, not generated) | Verbose, often non-idiomatic | Clean, idiomatic | Clean, idiomatic TypeScript. Readable as if handwritten. |
| Runtime dependencies | @prisma/client runtime | supabase-js library | Varies (often heavy) | Zod (runtime validation) | Zero. Vanilla TypeScript + fetch. |
| Multi-language | JS/TS only (Prisma Client) | JS/TS, Swift, Dart, Python | 50+ languages | TS, Python, Go, Java, C#, PHP | TypeScript (v1), Java (v2), Python (v4) |
| CLI inspect/explore | Prisma Studio (GUI) | Dashboard | N/A | N/A | CLI `inspect` command (terminal-based schema visualization) |
| Types-only mode | Not supported (community demand exists) | `supabase gen types` (types only by default) | Partial (model-only generators) | Not supported | First-class `--types-only` flag |
| Enum/picklist handling | Prisma enums | PostgreSQL enums | OpenAPI enums | OpenAPI enums | PicklistValue<K> with union types. Unique: handles Liferay's {key, name} object shape. |

## Sources

- [Prisma Client Documentation](https://www.prisma.io/client) - Type safety, CRUD, filtering, pagination, relations
- [Prisma Generators Reference](https://www.prisma.io/docs/orm/prisma-schema/overview/generators) - Generator architecture, ESM support
- [Prisma GitHub Discussion #2590](https://github.com/prisma/prisma/discussions/2590) - Types-only mode demand
- [Supabase TypeScript Support Docs](https://supabase.com/docs/reference/javascript/typescript-support) - Type inference, relationship detection
- [Supabase Query Builder Pattern (DeepWiki)](https://deepwiki.com/supabase/supabase-js/4.1-query-builder-pattern) - Fluent API architecture
- [Speakeasy TypeScript SDK Methodology](https://www.speakeasy.com/docs/sdks/languages/typescript/methodology-ts) - Runtime validation, retry, pagination
- [Speakeasy OSS TypeScript Comparison](https://www.speakeasy.com/docs/sdks/languages/typescript/oss-comparison-ts) - Feature matrix across generators
- [Speakeasy vs Stainless vs Fern Comparison](https://www.speakeasy.com/blog/choosing-an-sdk-vendor) - SDK vendor feature comparison
- [Stainless TypeScript SDK Generation](https://www.stainless.com/blog/how-to-generate-a-typescript-sdk-from-your-openapi-spec) - Type hierarchies, error handling
- [Building Great SDKs (Pragmatic Engineer)](https://newsletter.pragmaticengineer.com/p/building-great-sdks) - Table stakes, DX expectations, anti-patterns
- [8 SDK Generators Review (Nordic APIs)](https://nordicapis.com/review-of-8-sdk-generators-for-apis-in-2025/) - Cross-tool feature comparison
- [Best SDK Generation Tools 2025 (Fern)](https://buildwithfern.com/post/best-sdk-generation-tools-multi-language-api) - Multi-language generation approaches
- [OpenAPI Generator GitHub](https://github.com/OpenAPITools/openapi-generator) - 50+ generators, template customization
- [GraphQL Code Generator Watch Mode](https://the-guild.dev/graphql/codegen/docs/getting-started/development-workflow) - Watch mode implementation patterns
- [tRPC Official Site](https://trpc.io/) - Zero-codegen type inference approach (contrast point)

---
*Feature research for: SDK Generator / Typed Client Code Generation*
*Researched: 2026-03-24*
