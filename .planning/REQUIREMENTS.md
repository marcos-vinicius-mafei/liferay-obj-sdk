# Requirements: Liferay Object SDK

**Defined:** 2026-03-24
**Core Value:** One JSON in, fully-typed SDK out. Change a field in Liferay, re-run the generator, and the compiler tells you everywhere that broke.

## v1 Requirements

Requirements for initial release. Each maps to roadmap phases.

### Parser & IR

- [ ] **PARSE-01**: Parse Object Folder Definition JSON into normalized IR with lookup maps (by ERC, by name)
- [ ] **PARSE-02**: Parse optional picklist JSON sources from a directory or glob pattern and link them to fields via objectFieldSettings
- [ ] **PARSE-03**: Validate input JSONs with clear error messages before parsing
- [ ] **PARSE-04**: Normalize field businessTypes to internal FieldType enum
- [ ] **PARSE-05**: Sort all collections in IR for deterministic output
- [ ] **PARSE-06**: Separate fields into custom, system, and relationship categories
- [ ] **PARSE-07**: Resolve related objects via externalReferenceCode cross-referencing
- [ ] **PARSE-08**: Build bidirectional relationship lists (relationships + inverseRelationships) per object

### Type Generation

- [ ] **TYPE-01**: Generate Entity interface per object with all fields correctly typed
- [ ] **TYPE-02**: Generate CreateInput interface per object (required fields only, no system fields)
- [ ] **TYPE-03**: Generate PutInput interface per object for full-replacement payloads (no system fields)
- [ ] **TYPE-04**: Generate PicklistValue<K> type with union types from picklist sources (fallback to string when no picklist data is provided)
- [ ] **TYPE-05**: Generate common types: LiferayPage<T>, LiferayQueryParams, HttpClient interface
- [ ] **TYPE-06**: Support types-only mode (--types-only) that generates only types/ directory
- [ ] **TYPE-07**: Generate JSDoc comments on all generated types and fields
- [ ] **TYPE-08**: Generate barrel exports (index.ts) for types directory

### Repository & Relationships

- [ ] **REPO-01**: Generate Repository class per object with list() method returning LiferayPage<T>
- [ ] **REPO-02**: Generate getById(id) method returning entity type
- [ ] **REPO-03**: Generate getByERC(erc) method returning entity type
- [ ] **REPO-04**: Generate create(input) method accepting CreateInput type
- [ ] **REPO-05**: Generate put(id, input) method accepting PutInput type (PUT)
- [ ] **REPO-06**: Generate patch(id, input) method accepting Partial<PutInput> (PATCH)
- [ ] **REPO-07**: Generate delete(id) and deleteByERC(erc) methods
- [ ] **REPO-08**: Generate parent→children relationship methods via filter on child endpoint
- [ ] **REPO-09**: Generate child→parent relationship methods via FK field + getById on parent
- [ ] **REPO-10**: Generate repositories for system objects appearing in Object Folder JSON with correct REST paths
- [ ] **REPO-11**: Apply siteId from global config per repository based on object scope (site vs company)

**Repository relationship contract:**
- Parent→children methods should call the child collection endpoint and inject the relationship filter under the hood, instead of calling a parent-specific nested endpoint.
- Parent→children should preserve child-list flexibility, meaning relationship methods can still compose with pagination, sorting, field projection, nested fields, search, and raw query params where supported.
- Parent→children naming should use `list$Children(...)`, not `get$Children(...)`, to reflect that the generated helper is still a collection listing under the hood.
- Child→parent should resolve through the child FK metadata in the IR and then call the parent repository lookup API.
- Child→parent naming should use `get$Parent(...)`, reflecting that the helper resolves a single related entity.
- Child→parent is a one-request path only when the child entity is already in memory with its FK populated; when the caller starts from a child id or ERC, the generated method should perform two requests: first load the child, then load the parent.
- Generated docs/JSDoc should make the one-request vs two-request behavior explicit on child→parent helpers.

### Query Builder

- [ ] **QUERY-01**: Generate fluent QueryBuilder with a typed `filter()` API for common cases
- [ ] **QUERY-02**: Generate a typed `sort()` method for ordering results
- [ ] **QUERY-03**: Generate a typed `fields()` method for field selection
- [ ] **QUERY-04**: Generate page(page, pageSize) method for pagination
- [ ] **QUERY-05**: Generate typed `nestedFields()` and `nestedFieldsDepth()` methods
- [ ] **QUERY-06**: Generate search() method for keyword search
- [ ] **QUERY-07**: Generate aggregationTerms() method for aggregations
- [ ] **QUERY-08**: Generate `.raw()` as an explicit escape hatch for dynamic params merge, including raw string values for query params such as `filter`, `sort`, `fields`, and `nestedFields`
- [ ] **QUERY-09**: QueryBuilder works with both list() and relationship methods

**QueryBuilder API contract:**
- Typed methods are the default path for the common case; `.raw()` is the explicit escape hatch for unsupported or highly dynamic Liferay/OData expressions.
- `filter()` should prefer a callback/builder DSL shape for type-safe composition rather than a raw string overload on the primary method.
- `sort()` should accept typed field references plus direction, instead of requiring the user to hand-build `field:direction` strings.
- `sort()` should support multiple sort clauses through repeated calls and/or a multi-clause input shape, emitting Liferay-compatible ordering in declaration order.
- `fields()` should accept variadic typed field names.
- `nestedFields()` should accept variadic typed relationship names.
- `.raw()` should accept a partial query-param object and allow raw string values for any supported Liferay query param.
- Precedence rule: when the same query param is set by typed methods and `.raw()`, the explicit `.raw()` value wins for that param, while all other typed params remain intact.

### Runtime & Manager

- [ ] **RT-01**: Generate SDKConfig type with baseUrl, siteId, httpClient properties
- [ ] **RT-02**: Generate createFetchClient(authHeader) factory (fetch-based, Node 18+ / browser)
- [ ] **RT-03**: Generate LiferayAPIError with status code, error message, and request context
- [ ] **RT-04**: Generate HttpClient as injectable interface (supports fetch, axios, undici, etc.)
- [ ] **RT-05**: Generate LiferayObjectManager with typed repository properties as single entry point

### CLI

- [ ] **CLI-01**: generate command with --input, --output, --lang, --picklists, --types-only flags, where --picklists accepts a directory or glob pattern
- [ ] **CLI-02**: Support liferay-sdk.config.json with targets[] for multi-target generation
- [ ] **CLI-03**: Object filter (include/exclude by object name) per target in config
- [ ] **CLI-04**: inspect command that visualizes objects, fields, and relationships from JSON
- [ ] **CLI-05**: init command that generates liferay-sdk.config.json interactively

### Testing & Quality

- [ ] **TEST-01**: Unit tests for parser with a real object folder JSON fixture
- [ ] **TEST-02**: Unit tests for the picklist parser with real picklist fixtures loaded from multiple JSON files via directory or glob input
- [ ] **TEST-03**: Unit tests for TypeScript generator validating output correctness
- [ ] **TEST-04**: Generated SDK compiles under tsc --noEmit --strict
- [ ] **TEST-05**: Generated code is deterministic (same input always produces identical output)

## v2 Requirements

Deferred to future release. Tracked but not in current roadmap.

### Java Generator

- **JAVA-01**: Generate Java model POJOs with Jackson annotations
- **JAVA-02**: Generate Java picklist enums/classes
- **JAVA-03**: Generate Java repositories with bidirectional relationship methods
- **JAVA-04**: Generate Java QueryBuilder (fluent API)
- **JAVA-05**: Generate Java LiferayObjectManager entry point
- **JAVA-06**: Support typesOnly mode for Java

### Advanced Features

- **ADV-01**: --dry-run flag (preview generated files without writing)
- **ADV-02**: Watch mode (re-generate on JSON file changes)
- **ADV-03**: Batch operations (batchCreate, batchUpdate, batchDelete)
- **ADV-04**: ManyToMany relationship support
- **ADV-05**: Runtime input validation (opt-in)
- **ADV-06**: OAuth2 built-in authentication convenience
- **ADV-07**: Plugin system for custom generators
- **ADV-08**: Python generator
- **ADV-09**: Direct Liferay API introspection (fetch JSON via API)
- **ADV-10**: Documentation generation (Markdown/HTML) from schema

## Out of Scope

Explicitly excluded. Documented to prevent scope creep.

| Feature | Reason |
|---------|--------|
| React Hooks / framework-specific bindings | Couples SDK to specific UI framework; SDK should be framework-agnostic |
| GraphQL support | Completely different query pattern and response shape; separate product |
| Automatic retries with exponential backoff | Application-specific concern; users can wrap HttpClient with retry logic |
| Runtime Zod validation as default | Adds runtime dependency; violates zero-dep constraint; compile-time types sufficient |
| Mobile-native SDKs (Swift, Kotlin) | Different platform, different tooling; TypeScript covers mobile via React Native |

## Traceability

Which phases cover which requirements. Updated during roadmap creation.

| Requirement | Phase | Status |
|-------------|-------|--------|
| PARSE-01 | Phase 1 | Pending |
| PARSE-02 | Phase 1 | Pending |
| PARSE-03 | Phase 1 | Pending |
| PARSE-04 | Phase 1 | Pending |
| PARSE-05 | Phase 1 | Pending |
| PARSE-06 | Phase 1 | Pending |
| PARSE-07 | Phase 1 | Pending |
| PARSE-08 | Phase 1 | Pending |
| TYPE-01 | Phase 2 | Pending |
| TYPE-02 | Phase 2 | Pending |
| TYPE-03 | Phase 2 | Pending |
| TYPE-04 | Phase 2 | Pending |
| TYPE-05 | Phase 2 | Pending |
| TYPE-06 | Phase 2 | Pending |
| TYPE-07 | Phase 2 | Pending |
| TYPE-08 | Phase 2 | Pending |
| REPO-01 | Phase 3 | Pending |
| REPO-02 | Phase 3 | Pending |
| REPO-03 | Phase 3 | Pending |
| REPO-04 | Phase 3 | Pending |
| REPO-05 | Phase 3 | Pending |
| REPO-06 | Phase 3 | Pending |
| REPO-07 | Phase 3 | Pending |
| REPO-08 | Phase 3 | Pending |
| REPO-09 | Phase 3 | Pending |
| REPO-10 | Phase 3 | Pending |
| REPO-11 | Phase 3 | Pending |
| QUERY-01 | Phase 4 | Pending |
| QUERY-02 | Phase 4 | Pending |
| QUERY-03 | Phase 4 | Pending |
| QUERY-04 | Phase 4 | Pending |
| QUERY-05 | Phase 4 | Pending |
| QUERY-06 | Phase 4 | Pending |
| QUERY-07 | Phase 4 | Pending |
| QUERY-08 | Phase 4 | Pending |
| QUERY-09 | Phase 4 | Pending |
| RT-01 | Phase 4 | Pending |
| RT-02 | Phase 4 | Pending |
| RT-03 | Phase 4 | Pending |
| RT-04 | Phase 4 | Pending |
| RT-05 | Phase 4 | Pending |
| CLI-01 | Phase 5 | Pending |
| CLI-02 | Phase 5 | Pending |
| CLI-03 | Phase 5 | Pending |
| CLI-04 | Phase 5 | Pending |
| CLI-05 | Phase 5 | Pending |
| TEST-01 | Phase 1 | Pending |
| TEST-02 | Phase 1 | Pending |
| TEST-03 | Phase 2 | Pending |
| TEST-04 | Phase 5 | Pending |
| TEST-05 | Phase 5 | Pending |

**Coverage:**
- v1 requirements: 51 total
- Mapped to phases: 51
- Unmapped: 0

---
*Requirements defined: 2026-03-24*
*Last updated: 2026-03-24 after roadmap creation*
