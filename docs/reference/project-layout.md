# Project Layout Reference

This document captures the intended source layout of the generator project and the expected layout of generated output.

## Proposed Source Layout

```text
liferay-object-sdk/
├── package.json
├── tsconfig.json
├── README.md
├── src/
│   ├── index.ts
│   ├── parser/
│   │   ├── index.ts
│   │   ├── picklist-parser.ts
│   │   └── validator.ts
│   ├── schema/
│   │   └── types.ts
│   ├── generators/
│   │   ├── naming.ts
│   │   ├── base.ts
│   │   ├── code-writer.ts
│   │   ├── typescript/
│   │   │   ├── index.ts
│   │   │   ├── type-emitter.ts
│   │   │   ├── picklist-emitter.ts
│   │   │   ├── repository-emitter.ts
│   │   │   ├── manager-emitter.ts
│   │   │   ├── query-builder-emitter.ts
│   │   │   └── config-emitter.ts
│   │   └── java/
│   ├── cli/
│   │   ├── index.ts
│   │   ├── commands/
│   │   │   ├── generate.ts
│   │   │   ├── inspect.ts
│   │   │   └── init.ts
│   │   └── config-loader.ts
│   └── runtime/
│       ├── fetch-client.ts
│       └── errors.ts
└── tests/
    ├── parser/
    ├── generators/
    └── fixtures/
```

## Responsibilities by Area

| Path | Responsibility |
|------|----------------|
| `src/parser/` | raw Liferay JSON validation and parsing |
| `src/schema/` | normalized IR types and enums |
| `src/generators/` | language-specific code generation |
| `src/cli/` | command entry points and config loading |
| `src/runtime/` | reusable runtime helpers copied or referenced by generated output |
| `tests/fixtures/` | real object folder and picklist fixtures used by parser and generation tests |

## Fixture Location

Recommended fixture paths:
- `tests/fixtures/object-folder.json`
- `tests/fixtures/picklists/*.json`

Alternative test input form:
- `tests/fixtures/**/*-picklist.json`

These files are the natural source inputs for:
- parser tests
- picklist parsing tests
- generator snapshot or output validation tests
- compile-level validation of generated output

## Generated Output Layout

### Full Output

```text
src/generated/
├── index.ts
├── types/
│   ├── index.ts
│   ├── common.ts
│   ├── picklists.ts
│   └── *.ts
├── repositories/
│   └── *Repository.ts
├── query-builder.ts
├── config.ts
└── manager.ts
```

### Types-Only Output

```text
src/generated/
├── index.ts
└── types/
    ├── index.ts
    ├── common.ts
    ├── picklists.ts
    └── *.ts
```

## Planning Implications

Phase 1 should establish:
- `src/schema/types.ts`
- `src/parser/`
- shared generator foundations such as `src/generators/base.ts`, `src/generators/naming.ts`, and `src/generators/code-writer.ts`

Later phases can then add:
- type emitters
- repositories
- query/runtime modules
- CLI commands
