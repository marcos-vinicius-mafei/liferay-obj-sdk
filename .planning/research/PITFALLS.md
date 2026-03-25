# Pitfalls Research

**Domain:** SDK Generator / Schema-to-Code Generator (Liferay Object SDK)
**Researched:** 2026-03-24
**Confidence:** HIGH (based on documented failures from OpenAPI Generator, Prisma, GraphQL Codegen, and Mux's post-mortem)

## Critical Pitfalls

### Pitfall 1: Leaky Abstraction in the IR Layer

**What goes wrong:**
The Intermediate Representation (IR) leaks Liferay JSON structure details into the generators. Generators start checking for Liferay-specific quirks (e.g., `r_{name}_c_{object}Id` FK naming patterns, `objectFieldSettings` arrays) instead of consuming clean, normalized data. When Liferay changes their JSON export format in a future DXP version, every generator breaks instead of just the parser.

**Why it happens:**
Under time pressure, developers pass "almost raw" data through the IR. The parser does minimal normalization, and generators compensate by interpreting raw Liferay conventions themselves. This is especially tempting for relationship fields where the FK naming pattern (`r_referrerReferral_c_referrerId`) is complex and easy to "just pass through."

**How to avoid:**
- The IR must contain fully resolved, generator-agnostic data. FK fields should already be resolved to `{ fieldName, ercFieldName, parentObjectName, relationshipName }` by the parser.
- The golden rule: **a generator should be writable by someone who has never seen Liferay's JSON format.** If a generator needs to know that `objectFieldSettings` is an array with a key called `objectDefinition1ShortName`, the IR is leaking.
- Write an integration test that verifies no generator file imports from the parser module.

**Warning signs:**
- Generator code contains string patterns like `r_` or `_c_` or references `objectFieldSettings`
- Adding a new target language requires understanding Liferay JSON structure
- Parser and generator tests share the same JSON fixture interpretation logic

**Phase to address:**
Phase 1 (Parser + IR design). This is a foundational architectural decision. Getting the IR boundary wrong here means rewriting generators later.

---

### Pitfall 2: Non-Deterministic Code Generation Output

**What goes wrong:**
Running the generator twice on the same input JSON produces different output -- property ordering changes, imports reorder, or relationship methods appear in different sequences. This causes noisy git diffs, breaks snapshot tests, and erodes developer trust in the tool.

**Why it happens:**
JavaScript objects and `Map` iteration order depends on insertion order, which in turn depends on JSON parse order. Using `Object.keys()`, `for...in`, or `Map.forEach()` on parsed JSON data produces output that varies when the source JSON reorders properties (common when Liferay re-exports after editing an object). The OpenAPI Generator project had this exact problem -- they shipped a `SORT_MODEL_PROPERTIES` option in v7.20.0 to fix it after years of complaints about non-deterministic output.

**How to avoid:**
- Sort all collections explicitly before iterating for code generation. Fields alphabetically by name, relationships by relationship name, objects by object name.
- Enforce determinism in CI: generate twice from the same input and diff the output -- any difference fails the build.
- Never rely on JSON key ordering. The IR should normalize into sorted arrays, not objects.

**Warning signs:**
- Snapshot tests are "flaky" (pass sometimes, fail others)
- Developers report "phantom changes" in generated code after re-running without changing input
- Git diffs show reordering but no semantic changes

**Phase to address:**
Phase 1 (Generator foundation). Bake sorting into the IR construction, not as an afterthought in generators.

---

### Pitfall 3: String Template Spaghetti in Code Generation

**What goes wrong:**
Code generation starts with template literals (`\`export interface ${name} {\n${fields}\n}\``) which work beautifully for simple cases. As complexity grows (conditional fields, optional imports, relationship methods, scope-dependent URL construction), templates become deeply nested, unreadable, and impossible to test in isolation. Eventually, a single generator file exceeds 500 lines of interleaved logic and string construction.

**Why it happens:**
Template literals feel natural and produce readable output quickly. The problem creeps in gradually -- each new feature adds one more conditional inside a template. By the time it is painful, refactoring is expensive. The Government Digital Service of Singapore documented this exact progression when building their TypeScript code generator, ultimately recommending a hybrid approach.

**How to avoid:**
- Use a **builder pattern** for code generation, not raw template literals. Create small composable functions: `generateInterface(name, fields)`, `generateMethod(name, params, body)`, `generateImport(from, names)`.
- Each builder function takes typed inputs and returns a string. This keeps each function testable and under 30 lines.
- Do NOT use TypeScript's compiler AST API (`ts.factory.createInterfaceDeclaration`). It is powerful but massively verbose for this use case and ties the generator to TypeScript internals. Simple builder functions with template literals inside are the sweet spot.
- Run Prettier on the final output as a post-processing step. This eliminates manual whitespace management from the builders entirely.

**Warning signs:**
- Template literals contain more than 2 levels of `${...}` nesting
- A single generator function exceeds 100 lines
- Adding a new field type requires changes in 5+ template locations
- Whitespace/indentation bugs in generated code

**Phase to address:**
Phase 1 (Generator architecture). Establish the builder pattern from the first generated file. Retrofitting onto spaghetti templates is a rewrite.

---

### Pitfall 4: System Object vs Custom Object Asymmetry

**What goes wrong:**
The generator treats all objects uniformly, but system objects (like User) and custom objects have fundamentally different REST API paths, field structures, and relationship behaviors. Custom objects live at `/o/c/{pluralLabel}` while User lives at `/o/headless-admin-user/v1.0/user-accounts`. The generated SDK either fails at runtime for system objects or requires ugly special-case logic scattered throughout.

**Why it happens:**
The Object Folder Definition JSON includes system objects alongside custom objects, making them look similar at parse time. The differences only surface at code generation and runtime: different base URLs, different response wrappers, different pagination parameters, and limitations like the fact that `nestedFields` for custom objects on the many-side of a one-to-many with a system object are currently unavailable.

**How to avoid:**
- In the IR, mark each object with a `kind: 'custom' | 'system'` discriminator. Store the `restContextPath` as-is from the JSON -- do not try to construct it from conventions.
- The Repository generator should use `restContextPath` directly for all URL construction. Never derive URLs from naming conventions.
- Write explicit integration tests for system object repositories. Do not assume that passing custom object tests implies system objects work.
- Document Liferay's known limitation: nested fields are unavailable when a custom object is on the many-side of a relationship with a system object.

**Warning signs:**
- Repository class has `if (this.isSystem)` branches
- URL construction uses string concatenation with guessed path segments
- Tests only cover custom objects
- System object relationships silently return wrong data

**Phase to address:**
Phase 1 (Parser + Generators). The IR must capture this distinction from the start. Tests for the object folder fixture must cover the User (system) object.

---

### Pitfall 5: Picklist Type Matching Fragility

**What goes wrong:**
The optional picklist JSON file needs to be linked to object fields via `objectFieldSettings`. This matching is brittle -- the link is through an `externalReferenceCode` buried in a settings array, not through a direct FK. If the picklist JSON uses a different naming convention, was exported from a different Liferay instance, or the ERC was regenerated, the match silently fails and all picklist fields fall back to `PicklistValue<string>`, losing all type safety without any error or warning.

**Why it happens:**
The two JSONs (Object Folder Definition and Picklists) are independently exported and not referentially linked. The only connection is a string-based ERC match. Liferay does not validate cross-file consistency.

**How to avoid:**
- When a picklist field has `objectFieldSettings` referencing a picklist ERC that is NOT found in the provided picklist JSON, emit a **warning** (not an error) during generation. List all unmatched picklist references in a summary.
- Provide a `--strict-picklists` flag that promotes these warnings to errors for CI usage.
- In the IR, represent picklist fields with an explicit `resolved: boolean` flag so generators can differentiate "no picklist JSON provided" from "picklist JSON provided but match failed."
- Add an `inspect` command output section that shows picklist matching status for every field.

**Warning signs:**
- All picklist types in generated code are `PicklistValue<string>` despite providing a picklist JSON
- No output during generation indicating match failures
- Generated types change unexpectedly when picklist JSON is updated

**Phase to address:**
Phase 1 (Parser). The matching logic and warning system must be in the parser. The `inspect` command (also Phase 1) should surface matching status.

---

### Pitfall 6: Generated TypeScript Fails to Compile

**What goes wrong:**
The generated code looks correct but fails `tsc --noEmit` due to: circular import dependencies between entity types and repositories, missing `.js` extensions in ESM imports, incorrect `null` vs `undefined` handling, or reserved word collisions in generated identifiers. Users run `npx liferay-sdk generate`, open their IDE, and see a wall of red.

**Why it happens:**
The generator author tests output by visual inspection or by running it, not by running the TypeScript compiler against it. ESM requires `.js` extensions on relative imports (even for `.ts` source files when `moduleResolution: "NodeNext"` is used), which is easy to forget. Liferay field names or relationship names can collide with TypeScript reserved words (`type`, `class`, `default`). Circular dependencies arise when Entity A references Entity B and vice versa through relationships.

**How to avoid:**
- The CI pipeline must include a step that: (1) generates the SDK from the object folder fixture, (2) runs `tsc --noEmit --strict` on the output. This is non-negotiable -- it is the single most important test.
- Use `import type` for all entity type cross-references to break circular dependency chains. Type-only imports are erased at compile time and do not create circular module loading.
- Generate `.js` extensions on all relative imports unconditionally (ESM requirement).
- Maintain a reserved word blocklist. If a generated identifier collides, append a suffix (e.g., `type` becomes `typeValue`).
- Handle optional fields with `field?: Type | undefined` pattern to satisfy `exactOptionalPropertyTypes`.

**Warning signs:**
- No `tsc` step in CI/tests
- Generated imports use `.ts` extensions or no extensions
- Entity types import each other's concrete types (not `import type`)
- Generated code only tested in a project with lenient tsconfig

**Phase to address:**
Phase 1 (Generator + CI). The "generate and compile" test must exist from the very first generated file.

---

### Pitfall 7: Mishandling the Create vs Put vs Patch Input Type Distinction

**What goes wrong:**
The generator produces a single entity type and reuses it for creation, full replacement, and partial updates. But Liferay's API has different expectations for each: `create` requires all mandatory fields, `put` (PUT) replaces the entire entity, and `patch` (PATCH) accepts partial updates. Using the same type means either: (a) create allows missing required fields (runtime 400 errors), or (b) patch requires all fields (defeating the purpose of PATCH).

**Why it happens:**
Generating three separate types per entity (Entity, CreateInput, PutInput) feels like over-engineering at first. The differences are subtle until write semantics diverge. Developers think "I'll just use `Partial<Entity>`" which breaks create validation and blurs PUT vs PATCH semantics.

**How to avoid:**
- Generate three distinct types per entity as required by the current requirements and reference docs: `Entity` (full response shape), `CreateInput` (required fields mandatory, system fields omitted), `PutInput` (full replacement payload, system fields omitted).
- System-managed fields (`id`, `dateCreated`, `dateModified`, `creator`, `status`) must be present in `Entity` but absent from `CreateInput` and `PutInput`.
- `patch` payloads should be modeled as `Partial<PutInput>` so partial updates stay explicit in the API surface.
- Relationship FK fields should be writable in `CreateInput` but read-only in the entity type (Liferay manages them after creation).
- Test this by attempting to create an entity with a `CreateInput` that is missing a required field -- TypeScript should catch it at compile time.

**Warning signs:**
- Only one type per entity in generated output
- `Partial<T>` used in repository method signatures
- Runtime 400 errors on create that TypeScript did not catch
- PATCH requests sending unnecessary fields

**Phase to address:**
Phase 1 (Type generation). The three-type pattern must be established from the first generated entity.

---

### Pitfall 8: Scope-Unaware URL Construction

**What goes wrong:**
Site-scoped objects require a `siteId` in the URL path (`/o/c/referrers/scopes/{siteId}`), while company-scoped objects do not. If the generator ignores scope, all site-scoped API calls fail with 404. If it requires `siteId` everywhere, company-scoped calls break or confuse users.

**Why it happens:**
The scope distinction (`site` vs `company`) is a property on the object definition that is easy to overlook. During development, testing happens against a single site, so the URL "just works" with a hardcoded siteId. The failure only surfaces when a company-scoped object is called with an unnecessary siteId segment, or when a site-scoped object is called without one.

**How to avoid:**
- The IR must store `scope: 'site' | 'company'` per object.
- The SDK config takes a global `siteId`. Each repository internally decides whether to include it in the URL based on its object's scope.
- Generate a repository constructor or configuration that makes scope handling invisible to the end user -- they never need to think about which objects are site-scoped.
- Test both a site-scoped and company-scoped object in the integration test against the object folder fixture.

**Warning signs:**
- All generated repository URLs include/exclude siteId uniformly
- No `scope` field in the IR's object definition
- Runtime 404 errors for one category of objects but not the other

**Phase to address:**
Phase 1 (Repository generation). Scope handling is part of the core URL construction pattern.

---

## Technical Debt Patterns

| Shortcut | Immediate Benefit | Long-term Cost | When Acceptable |
|----------|-------------------|----------------|-----------------|
| Single output file per object (types + repo in one file) | Simpler file generation logic | Files grow massive (500+ lines for objects with many relationships); IDE performance degrades; harder to tree-shake | Never -- separate types/ and repositories/ from day one |
| Hardcoded Prettier config in generator | No need to detect user preferences | Generated code style clashes with user's project config; unnecessary dependency | MVP only -- later, detect user's .prettierrc or delegate formatting to user's toolchain |
| Skipping `.js` extensions on imports | Works with some bundlers | Breaks ESM-strict environments (Node.js with `"type": "module"`); hard to retrofit | Never -- ESM requires it |
| Generating all objects always (no filter) | Simpler generator loop | Large Liferay instances with 50+ objects produce massive SDKs; users only need a subset | MVP only -- add `objectFilter` (include/exclude) in Phase 1 or early Phase 2 |
| Inlining HTTP client implementation in each repository | No shared config to manage | Duplicated error handling, auth logic, base URL across every repo; changes require regeneration | Never -- use injected HttpClient interface from the start |

## Integration Gotchas

| Integration | Common Mistake | Correct Approach |
|-------------|----------------|------------------|
| Liferay Headless API - nestedFields | Assuming `nestedFields` works symmetrically. It does NOT: using nestedFields from a custom object on the many-side of a relationship with a system object is unsupported. | Document the limitation. Generate the parent-to-child navigation method but add a JSDoc warning on child-to-parent when system objects are involved. Test both directions. |
| Liferay Headless API - Pagination | Assuming page numbering starts at 0. Liferay uses 1-based pages. | Hardcode the page offset in the SDK. QueryBuilder `.page(1)` should map to `page=1` directly, not `page=0`. |
| Liferay Headless API - Filter syntax | Using standard OData filter syntax without accounting for Liferay's deviations (e.g., `contains` instead of `substringof`). | Build the QueryBuilder's filter DSL around Liferay's actual OData subset, not the full OData spec. Test against real Liferay responses. |
| Liferay Headless API - ERC fields | Assuming all objects have ERC (external reference code) fields. System objects may not expose ERC in the same way as custom objects. | Check for ERC field presence in the IR. Generate `getByERC` methods conditionally, only when the object actually has an ERC field. |
| npx execution | Assuming the CLI runs in ESM context. `npx` runs the bin script, which must have a proper shebang and work with the user's Node.js version. | Use `#!/usr/bin/env node` shebang. Compile CLI entry point to ESM. Test with Node 18, 20, and 22. Set `"type": "module"` in package.json and ensure all imports use `.js` extensions. |

## Performance Traps

| Trap | Symptoms | Prevention | When It Breaks |
|------|----------|------------|----------------|
| Running Prettier on every generated file individually | Generation takes 10-30 seconds for a medium project (10+ objects). Developers perceive the tool as slow. | Run Prettier once on the entire output directory after all files are written, not per-file. Or better: generate clean enough code that Prettier is optional, and let users run their own formatter. | At 15+ objects with relationship methods |
| Synchronous file writes for each generated file | I/O bottleneck on large projects. | Use `Promise.all` with `fs.writeFile` for parallel writes. Group files by directory and create directories first. | At 30+ generated files |
| Re-parsing the input JSON for each generator target | When supporting multiple languages or output modes, parsing the same JSON repeatedly wastes time. | Parse once into the IR, pass the IR to all generators. This is the core architecture -- but easy to violate when adding `--types-only` mode. | When multi-target config is used |
| nestedFieldsDepth > 2 in generated relationship methods | Liferay performance degrades severely with deep nested queries. Users copy patterns from generated code. | Default nestedFieldsDepth to 1 in generated methods. Document the performance tradeoff. Do not generate deeply nested convenience methods by default. | At 100+ related records with depth > 2 |

## Security Mistakes

| Mistake | Risk | Prevention |
|---------|------|------------|
| Generated HttpClient stores credentials in plain config object | Credentials visible in memory dumps, logs, or browser DevTools | The `SDKConfig` should accept a credentials provider function, not a static password string. The `createFetchClient` should call the provider on each request. |
| Generated code includes file system paths from the build machine | Absolute paths in comments or error messages leak build environment details | Never embed build-time file paths in generated output. Use relative references only. |
| No input validation on the JSON before parsing | Malicious or malformed JSON could cause prototype pollution or unexpected behavior in the parser | Validate JSON structure against a schema before processing. Use `JSON.parse` (safe) not `eval`. Validate all string fields that become identifiers against an allowlist pattern. |

## UX Pitfalls

| Pitfall | User Impact | Better Approach |
|---------|-------------|-----------------|
| No clear error messages during generation | User sees stack trace and has no idea what to fix in their JSON | Wrap parser errors with context: "Field 'xyz' in Object 'Abc' has unsupported businessType 'Geolocation'. Supported types: Text, Integer, ..." |
| Generated code has no JSDoc comments | Users must reference Liferay docs to understand what each method does; IDE autocomplete is opaque | Generate JSDoc on every public method: `/** Lists all Referral entities. Supports pagination, filtering, and sorting. */` |
| Silent degradation instead of warnings | Unmatched picklist fields silently fall back to string; unrecognized field types are silently skipped | Always emit warnings to stderr. Provide a `--verbose` flag for detailed output. Use exit code 0 for success-with-warnings, making warnings visible in CI. |
| `inspect` command output is raw JSON dump | Users cannot quickly understand their object model | Format `inspect` output as a readable table: objects, fields, relationships, picklist mappings. Use color and grouping. |
| Overwriting user modifications without warning | User edits generated code, re-runs generator, loses changes | Generate a `// @generated` header in every file. Before overwriting, check for modifications (compare hash). Warn if file was manually edited. Or better: strongly communicate that generated files should never be edited -- output to a clearly separate `generated/` directory. |

## "Looks Done But Isn't" Checklist

- [ ] **Type generation:** Often missing system-managed fields (`dateCreated`, `dateModified`, `creator`, `status`) in the Entity type. These are returned by the API but should not be in CreateInput -- verify both.
- [ ] **Relationship methods:** Often missing the child-to-parent direction. Generating `getChildren()` on the parent is easy; generating `getParent()` on the child (which requires reading the FK value and calling getById) is frequently forgotten.
- [ ] **ESM compatibility:** Often missing `.js` extensions on generated import statements. Code works in some bundlers but fails in strict ESM environments.
- [ ] **Error handling:** Often missing `LiferayAPIError` class with structured error information (status, message, response body). Repositories throw raw fetch errors instead.
- [ ] **Pagination:** Often missing the `LiferayPage<T>` wrapper type with `items`, `page`, `lastPage`, `totalCount`. Returning raw JSON instead of typed page objects.
- [ ] **QueryBuilder `.raw()`:** Often missing the escape hatch. Users need to pass arbitrary query parameters that the QueryBuilder does not model.
- [ ] **Empty state handling:** Often missing proper typing for empty pages (`items: []`, not `items: null`). The API returns empty arrays, not null.
- [ ] **`deleteByERC` method:** Often missing from generated repositories. The ERC-based delete endpoint exists but is easy to overlook when focusing on ID-based operations.
- [ ] **Config validation:** Often missing validation of `SDKConfig` at construction time. Invalid `baseURL` (trailing slash, missing protocol) causes confusing runtime errors.

## Recovery Strategies

| Pitfall | Recovery Cost | Recovery Steps |
|---------|---------------|----------------|
| Leaky IR abstraction | HIGH | Requires refactoring parser to normalize fully, then updating every generator to use the new IR shape. Snapshot tests all break. Budget 1-2 days. |
| Non-deterministic output | LOW | Add explicit sorting in IR construction. Update snapshot tests. Can be done incrementally -- sort one collection at a time. |
| String template spaghetti | MEDIUM | Extract templates into builder functions one at a time. Each extraction is safe if you have snapshot tests to verify output equality. Budget 3-5 hours per generator file. |
| System vs custom object asymmetry | MEDIUM | Add `kind` discriminator to IR, update URL construction in repositories. Risk: if URLs were hardcoded or derived from names, all generated URLs change. |
| Picklist matching silently failing | LOW | Add warning output in parser. No generated code changes needed -- just better diagnostics. Budget 1-2 hours. |
| Generated code does not compile | HIGH | Requires systematic audit of all generated output patterns. Fix imports, add type-only imports, handle reserved words. Each fix cascades through snapshots. |
| Single type instead of Create/Put/Entity | MEDIUM | Add CreateInput and PutInput generation. Existing Entity type stays. Repository method signatures change, which breaks users' code. |
| Scope-unaware URLs | MEDIUM | Add scope to IR, update repository URL construction. All generated code changes. Integration tests needed against both scope types. |

## Pitfall-to-Phase Mapping

| Pitfall | Prevention Phase | Verification |
|---------|------------------|--------------|
| Leaky IR abstraction | Phase 1 (Parser/IR) | No generator file imports from parser module; generator tests use only IR types |
| Non-deterministic output | Phase 1 (IR + Generator) | CI step: generate twice, diff output, fail on any difference |
| String template spaghetti | Phase 1 (Generator architecture) | No generator function exceeds 50 lines; each builder function has its own unit test |
| System vs custom object asymmetry | Phase 1 (Parser + Repository gen) | Object folder fixture tests cover User (system) object CRUD and relationship navigation |
| Picklist matching fragility | Phase 1 (Parser) | Test with mismatched picklist JSON; verify warnings are emitted |
| Generated code fails to compile | Phase 1 (CI/Testing) | CI runs `tsc --noEmit --strict` on generated output from the object folder fixture |
| Create/Put/Entity type confusion | Phase 1 (Type generation) | CreateInput omits system fields; PutInput models full replacement payloads; patch uses `Partial<PutInput>`; compile test validates |
| Scope-unaware URLs | Phase 1 (Repository generation) | Integration test verifies URL construction for both site-scoped and company-scoped objects |
| Formatting inconsistency (debt) | Phase 1 or 2 | Generated code passes Prettier with default config; no whitespace diffs on re-generation |
| nestedFields limitations | Phase 1 (Documentation) | JSDoc warnings on affected methods; README documents limitation |

## Sources

- [An adventure in OpenAPI V3 code generation - Mux](https://www.mux.com/blog/an-adventure-in-openapi-v3-api-code-generation) - Validation gaps, inline type generation, tooling inconsistency
- [Why Prisma ORM Generates Code into Node Modules](https://www.prisma.io/blog/why-prisma-orm-generates-code-into-node-modules-and-why-it-ll-change) - Output location pitfalls, "magical" behavior lessons
- [OpenAPI Generator deterministic output - Issue #59809](https://github.com/dotnet/aspnetcore/issues/59809) - Non-deterministic ordering in generated specs
- [OpenAPI Generator - Issue #7490](https://github.com/OpenAPITools/openapi-generator/issues/7490) - Community frustrations with generated code quality
- [Writing a TypeScript Code Generator: Templates vs AST - GDS Singapore](https://medium.com/singapore-gds/writing-a-typescript-code-generator-templates-vs-ast-ab391e5d1f5e) - Template literal vs AST tradeoffs
- [GraphQL Codegen - Issue #2325](https://github.com/dotansimha/graphql-code-generator/issues/2325) - Generated arrays incorrectly allowing null
- [OpenAPI Generator - Issue #7565](https://github.com/OpenAPITools/openapi-generator/issues/7565) - All properties generated as optional even when required
- [GraphQL Codegen Best Practices - The Guild](https://the-guild.dev/blog/graphql-codegen-best-practices) - Operation-based vs schema-based generation
- [Prettier and Linters integration - GraphQL Codegen](https://the-guild.dev/graphql/codegen/docs/integrations/prettier) - Formatting generated code slows down generation
- [Using nestedFields to Query Related Entries - Liferay Learn](https://learn.liferay.com/w/dxp/integration/headless-apis/object-apis/custom-object-apis/using-nestedfields-to-query-related-entries) - nestedFields depth performance, system object limitations
- [Snapshot Testing - Jest](https://jestjs.io/docs/snapshot-testing) - Golden file testing for generated output verification
- [How to fix circular dependency issues - Michel Weststrate](https://medium.com/visual-development/how-to-fix-nasty-circular-dependency-issues-once-and-for-all-in-javascript-typescript-a04c987cf0de) - Breaking circular imports with type-only imports

---
*Pitfalls research for: Liferay Object SDK Generator*
*Researched: 2026-03-24*
