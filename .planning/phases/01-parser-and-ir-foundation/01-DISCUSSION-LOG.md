# Phase 1: Parser and IR Foundation - Discussion Log

> **Audit trail only.** Do not use as input to planning, research, or execution agents.
> Decisions are captured in CONTEXT.md — this log preserves the alternatives considered.

**Date:** 2026-03-24
**Phase:** 01-parser-and-ir-foundation
**Areas discussed:** IR boundary and normalization, validation and failure model, generator foundation, test and fixture strategy

---

## IR boundary and normalization

| Option | Description | Selected |
|--------|-------------|----------|
| Parser-resolved IR | Resolve Liferay naming, lookup maps, relationships, and normalized field metadata entirely in the parser. | ✓ |
| Mixed responsibility | Keep some normalization in the parser but let emitters derive missing relationship and scope details. | |
| Thin IR | Pass raw Liferay JSON conventions through and let each generator interpret them independently. | |

**User's choice:** Auto-selected recommended default: Parser-resolved IR
**Notes:** Selected from roadmap plus research context because Phase 1 is explicitly responsible for preventing a leaky IR boundary.

---

## Validation and failure model

| Option | Description | Selected |
|--------|-------------|----------|
| Fail fast upfront | Validate inputs before IR construction and stop on malformed object or relationship data. | ✓ |
| Best-effort parsing | Parse what is usable, emit warnings for broken pieces, and continue generation. | |
| Generator-time validation | Delay validation until emitters hit inconsistent fields or relationships. | |

**User's choice:** Auto-selected recommended default: Fail fast upfront
**Notes:** Picklist mismatch still falls back to `PicklistValue<string>`, but core object and relationship inconsistencies remain hard errors.

---

## Generator foundation

| Option | Description | Selected |
|--------|-------------|----------|
| FileMap + CodeWriter foundation | Create pure generator primitives and a structured code-writing utility before feature emitters. | ✓ |
| Direct file writes | Let each emitter write its files directly as soon as it generates content. | |
| AST-first approach | Adopt compiler-API or ts-morph emitters from the first phase. | |

**User's choice:** Auto-selected recommended default: FileMap + CodeWriter foundation
**Notes:** Matches the architecture research and keeps later emitters modular without overcommitting to AST tooling.

---

## Test and fixture strategy

| Option | Description | Selected |
|--------|-------------|----------|
| Real fixtures + determinism checks | Use a real object folder fixture and assert semantic resolution plus stable ordering. | ✓ |
| Synthetic fixtures only | Use hand-written minimal fixtures and postpone real exports until later phases. | |
| Defer parser tests | Focus on implementation first and add parser tests once generators exist. | |

**User's choice:** Auto-selected recommended default: Real fixtures + determinism checks
**Notes:** Phase 1 success criteria already require real fixture coverage, and deterministic output is one of the highest-risk failure modes.

---

## the agent's Discretion

- Zod schema composition and file-level module splits.
- Whether parser tests use snapshots, structured assertions, or both.

## Deferred Ideas

- Repository and relationship API generation — mapped to Phase 3.
- Query/runtime/manager surface — mapped to Phase 4.
- CLI product workflows and validation gates — mapped to Phase 5.
