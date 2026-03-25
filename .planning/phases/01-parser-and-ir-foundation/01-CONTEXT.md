# Phase 1: Parser and IR Foundation - Context

**Gathered:** 2026-03-24
**Status:** Ready for planning

<domain>
## Phase Boundary

Establish the validated Liferay JSON ingestion path for the project: parse Object Folder Definition JSON plus optional picklists loaded from a directory or glob pattern into a deterministic, language-agnostic IR that later generators can consume without touching raw Liferay payloads. This phase includes the parser-centric test fixture setup and the shared generator primitives needed to protect the parser/IR boundary, but it does not yet deliver the full repository, query, runtime, or CLI surface.

</domain>

<decisions>
## Implementation Decisions

### IR Boundary and Normalization
- **D-01:** The parser is the only layer allowed to understand raw Liferay JSON structure; all downstream generators must consume normalized IR only.
- **D-02:** The IR must include lookup maps, normalized `FieldType` values, explicit `scope` and `kind` metadata, `restContextPath`, and resolved relationship plus inverse-relationship collections so later phases never re-derive Liferay conventions.
- **D-03:** Collections are sorted during parsing to make the IR deterministic and keep generated diffs stable.

### Validation and Failure Model
- **D-04:** Object Folder JSON and optional picklist sources are validated before IR construction, with fail-fast structured errors for malformed or inconsistent input.
- **D-05:** Picklist input is not a single file contract; the parser must accept either a directory of per-picklist JSON files or a glob pattern such as `./liferay/**/*-picklist.json`.
- **D-06:** Picklist matching may fall back to `PicklistValue<string>` when a picklist reference cannot be resolved, but relationship resolution and core object metadata must never degrade silently.

### Generator Foundation
- **D-07:** Phase 1 should lay down the shared generator primitives immediately needed by later emitters: `src/schema/types.ts`, `src/generators/base.ts`, `src/generators/naming.ts`, and `src/generators/code-writer.ts`.
- **D-08:** Generators produce pure `FileMap` output in memory; a separate writer and formatting layer handles filesystem effects later.

### Test and Fixture Strategy
- **D-09:** A representative object folder JSON and matching picklist fixtures split across multiple JSON files are the canonical fixture inputs for this phase.
- **D-10:** Parser tests must assert semantic resolution and deterministic ordering, not just successful parsing.

### the agent's Discretion
- Exact Zod schema layout and parser module boundaries, as long as the parser remains the only raw-JSON-aware layer.
- Assertion style and snapshot granularity for parser tests.

</decisions>

<specifics>
## Specific Ideas

- Preserve the product promise: "One JSON in, fully-typed SDK out."
- Keep the architecture Prisma-like: parser and IR first, then emitter-per-concern generation.
- Preserve Liferay's picklist object shape (`{ key, name, name_i18n }`) instead of flattening picklists to strings.
- Treat picklists as a multi-file input source, not as a single aggregated JSON file.

</specifics>

<canonical_refs>
## Canonical References

**Downstream agents MUST read these before planning or implementing.**

### Product and scope
- `.planning/PROJECT.md` — Core value, constraints, and current project-level decisions.
- `.planning/REQUIREMENTS.md` — Phase-mapped requirements, especially `PARSE-*` and `TEST-*` for Phase 1.
- `.planning/ROADMAP.md` — Phase 1 goal, dependency chain, and success criteria.

### Input contracts
- `docs/reference/object-folder-shape.md` — Object folder JSON structure, business type mapping, multi-file picklist input contract, and picklist matching rules.

### Relationship semantics
- `docs/reference/relationship-conventions.md` — FK naming, ERC conventions, system-vs-custom handling, and bidirectional navigation expectations.

### Layout and fixtures
- `docs/reference/project-layout.md` — Expected source layout, generated output layout, and recommended fixture locations for parser and generator tests.

### Research and architecture
- `.planning/research/SUMMARY.md` — Recommended phase ordering, Phase 1 build order, and critical architectural risks.
- `.planning/research/ARCHITECTURE.md` — Target module structure, FileMap pattern, CodeWriter pattern, and separation of responsibilities.
- `.planning/research/STACK.md` — Chosen tooling constraints for TypeScript, validation, testing, formatting, and CLI runtime.
- `.planning/research/PITFALLS.md` — Failure modes Phase 1 must prevent, especially leaky IR and non-deterministic output.

### Future-facing references
- `docs/reference/generated-sdk-examples.md` — Expected generated SDK ergonomics; useful as a downstream DX target, but not the primary source for Phase 1 parser work.
- `docs/reference/cli-and-config-examples.md` — CLI and config examples; primarily relevant for later CLI work, but useful to keep flag semantics aligned early.

</canonical_refs>

<code_context>
## Existing Code Insights

### Reusable Assets
- None yet — the repository is greenfield and Phase 1 will create the first source modules.

### Established Patterns
- Planning artifacts already lock an ESM-first TypeScript generator and a docs-first workflow.
- Research recommends pure `FileMap` emitters, a `CodeWriter` utility, and a dedicated writer layer instead of direct file writes.

### Integration Points
- Phase 1 should establish `src/schema/`, `src/parser/`, and the shared `src/generators/` foundation so later phases can attach emitters, runtime modules, and CLI commands to stable seams.

</code_context>

<deferred>
## Deferred Ideas

- Full TypeScript repository, relationship, runtime, and query generation belong to Phases 3 and 4.
- CLI product workflows (`generate`, `inspect`, `init`, config targets) belong to Phase 5.
- Java generation remains a future milestone.

</deferred>

---

*Phase: 01-parser-and-ir-foundation*
*Context gathered: 2026-03-24*
