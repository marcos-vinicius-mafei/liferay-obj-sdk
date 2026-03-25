# Roadmap: Liferay Object SDK

## Overview

This milestone turns the researched architecture into a publishable TypeScript SDK generator by building the normalized Liferay parser first, then layering type emission, repository generation, runtime/query capabilities, and finally the CLI workflows and release validation needed to ship confidently.

## Phases

**Phase Numbering:**
- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

- [ ] **Phase 1: Parser and IR Foundation** - Validate Liferay JSON inputs and normalize them into deterministic IR.
- [ ] **Phase 2: Type Emission and Types-Only Output** - Emit typed model surfaces, picklist unions, and barrel exports from the IR.
- [ ] **Phase 3: Repository and Relationship Generation** - Generate CRUD repositories and bidirectional relationship helpers for custom and system objects.
- [ ] **Phase 4: Query Runtime and Manager Surface** - Add query builder, runtime primitives, and the unified manager API on top of repositories.
- [ ] **Phase 5: CLI Productization and Release Validation** - Ship CLI workflows, config-driven generation, inspect/init commands, and final quality gates.

## Phase Details

### Phase 1: Parser and IR Foundation
**Goal**: Establish a deterministic, validated Liferay-to-IR pipeline that generators can trust without importing raw JSON concerns.
**Depends on**: Nothing (first phase)
**Requirements**: [PARSE-01, PARSE-02, PARSE-03, PARSE-04, PARSE-05, PARSE-06, PARSE-07, PARSE-08, TEST-01, TEST-02]
**Success Criteria** (what must be TRUE):
  1. Invalid Object Folder and picklist inputs fail before generation with actionable validation errors.
  2. The parser produces deterministic IR with lookup maps, categorized fields, and resolved related objects from the object folder fixtures.
  3. Relationship and picklist metadata are linked bidirectionally so generators consume normalized IR only.
  4. Parser tests cover a real object folder fixture and its picklist fixture.
**Plans**: TBD

### Phase 2: Type Emission and Types-Only Output
**Goal**: Generate the full TypeScript type surface from the IR, including picklist unions, shared types, and types-only output.
**Depends on**: Phase 1
**Requirements**: [TYPE-01, TYPE-02, TYPE-03, TYPE-04, TYPE-05, TYPE-06, TYPE-07, TYPE-08, TEST-03]
**Success Criteria** (what must be TRUE):
  1. Generated `types/` output includes Entity, CreateInput, and PutInput interfaces for every object with correct typing and optionality.
  2. PicklistValue<K> and common SDK types are emitted with the correct fallback behavior and reusable exports.
  3. `--types-only` output emits only type artifacts while preserving valid JSDoc and barrel exports.
  4. Type generator tests catch regressions in emitted TypeScript structure and content.
**Plans**: TBD

### Phase 3: Repository and Relationship Generation
**Goal**: Generate repositories that expose the typed CRUD and relationship-navigation API expected from the SDK.
**Depends on**: Phase 2
**Requirements**: [REPO-01, REPO-02, REPO-03, REPO-04, REPO-05, REPO-06, REPO-07, REPO-08, REPO-09, REPO-10, REPO-11]
**Success Criteria** (what must be TRUE):
  1. Each generated repository exposes the full CRUD surface with typed inputs and responses.
  2. Parent-to-child and child-to-parent relationship helpers work for one-to-many relationships using filter and FK flows.
  3. System objects present in the source JSON receive repositories with the correct REST context paths.
  4. Site-scoped and company-scoped objects automatically build the correct request URLs without user branching.
**Plans**: TBD

### Phase 4: Query Runtime and Manager Surface
**Goal**: Add the fluent query builder, runtime primitives, and manager entry point that make the generated SDK cohesive to consume.
**Depends on**: Phase 3
**Requirements**: [QUERY-01, QUERY-02, QUERY-03, QUERY-04, QUERY-05, QUERY-06, QUERY-07, QUERY-08, QUERY-09, RT-01, RT-02, RT-03, RT-04, RT-05]
**Success Criteria** (what must be TRUE):
  1. Generated QueryBuilder provides typed filtering, sorting, projection, pagination, nested-field, search, and aggregation APIs, while still allowing raw parameter overrides through `.raw()`, with documented merge precedence when both surfaces target the same param.
  2. Generated runtime includes SDKConfig, injectable HttpClient, createFetchClient(), and LiferayAPIError with request context.
  3. LiferayObjectManager exposes typed repository properties and shares the same runtime and query primitives across all objects.
  4. A generated SDK can be consumed as a coherent end-to-end client surface without manual patching.
**Plans**: TBD

### Phase 5: CLI Productization and Release Validation
**Goal**: Package the generator as a usable CLI with config-driven workflows and the validation gates needed for a trustworthy v1 release.
**Depends on**: Phase 4
**Requirements**: [CLI-01, CLI-02, CLI-03, CLI-04, CLI-05, TEST-04, TEST-05]
**Success Criteria** (what must be TRUE):
  1. `generate`, `inspect`, and `init` commands support the required flags and workflows for single-target and config-driven usage.
  2. `liferay-sdk.config.json` supports `targets[]` and object include/exclude filters for multi-target generation.
  3. Generated SDK output passes `tsc --noEmit --strict` on the reference fixture.
  4. Repeated generation with identical inputs produces identical file contents.
**Plans**: TBD

## Progress

**Execution Order:**
Phases execute in numeric order: 1 → 2 → 3 → 4 → 5

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Parser and IR Foundation | 0/TBD | Not started | - |
| 2. Type Emission and Types-Only Output | 0/TBD | Not started | - |
| 3. Repository and Relationship Generation | 0/TBD | Not started | - |
| 4. Query Runtime and Manager Surface | 0/TBD | Not started | - |
| 5. CLI Productization and Release Validation | 0/TBD | Not started | - |
