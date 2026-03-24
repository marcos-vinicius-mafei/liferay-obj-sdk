# Architecture Research

**Domain:** SDK code generator (Parser -> IR -> Generator pipeline)
**Researched:** 2026-03-24
**Confidence:** HIGH

## Standard Architecture

### System Overview

```
                         CLI Layer (Commander.js)
                              |
                    +---------+---------+
                    |                   |
               "generate"          "inspect"
                    |                   |
          +---------+---------+         |
          |                   |         |
     Config Loader      Input Loader ---+
          |                   |
          v                   v
+---------------------------------------------------+
|                  CORE PIPELINE                     |
|                                                    |
|  +----------+     +----------+     +-----------+   |
|  | Validator |---->|  Parser  |---->|    IR     |   |
|  | (Zod)    |     | (JSON -> |     | (Schema)  |   |
|  +----------+     |  IR)     |     +-----+-----+   |
|                   +----------+           |          |
|                                          |          |
|                   +----------------------+          |
|                   |                                 |
|            +------v------+                          |
|            | Generator   |                          |
|            | Registry    |                          |
|            +------+------+                          |
|                   |                                 |
|         +---------+---------+                       |
|         |                   |                       |
|  +------v------+     +-----v-------+                |
|  |  TypeScript |     |    Java     |                |
|  |  Generator  |     |  Generator  |                |
|  +------+------+     +------+------+                |
|         |                   |                       |
|         v                   v                       |
|      FileMap             FileMap                    |
|    { path: content }   { path: content }            |
+---------------------------------------------------+
                    |
                    v
             File Writer
          (FileMap -> Disk)
```

This is the established architecture for code generator tools. Prisma, OpenAPI Generator, Morphir, and Fern all follow this same fundamental shape: **parse input into a normalized intermediate representation, then feed that IR to language-specific generators that emit code**.

### Component Responsibilities

| Component | Responsibility | Typical Implementation |
|-----------|----------------|------------------------|
| **CLI Layer** | Arg parsing, config loading, orchestration | Commander.js dispatching to core pipeline |
| **Validator** | Validates raw JSON input before parsing | Zod schemas that reject malformed input early |
| **Parser** | Transforms raw JSON into normalized IR | Pure functions: `rawJSON -> IRSchema` |
| **IR Schema** | Normalized, language-agnostic data model | TypeScript interfaces (`ObjectFolder`, `ObjectDefinition`, etc.) |
| **Generator Registry** | Maps language targets to generator implementations | Strategy pattern: `Map<string, Generator>` |
| **Language Generator** | Transforms IR into language-specific code | Emitter functions that produce `FileMap` |
| **FileMap** | In-memory representation of all output files | `Record<string, string>` (path -> content) |
| **File Writer** | Writes FileMap to disk, handles cleanup | Recursive directory creation, optional formatting |

## Recommended Project Structure

```
src/
├── cli/
│   ├── index.ts               # Entry point (#!/usr/bin/env node)
│   ├── commands/
│   │   ├── generate.ts        # Orchestrates: validate -> parse -> generate -> write
│   │   ├── inspect.ts         # Parse + pretty-print IR (no code generation)
│   │   └── init.ts            # Create config file from template
│   └── config-loader.ts       # Load + validate liferay-sdk.config.json
│
├── parser/
│   ├── index.ts               # parseObjectFolder(json) -> ObjectFolder
│   ├── picklist-parser.ts     # parsePicklists(json) -> PicklistDefinition[]
│   └── validator.ts           # Zod schemas for raw JSON validation
│
├── schema/
│   └── types.ts               # IR interfaces: ObjectFolder, ObjectDefinition,
│                               #   ObjectField, ObjectRelationship,
│                               #   PicklistDefinition, FieldType enum
│
├── generators/
│   ├── base.ts                # Generator interface + FileMap type
│   ├── naming.ts              # Shared naming: camelCase, PascalCase, pluralize
│   ├── code-writer.ts         # CodeWriter utility (indentation, blocks, lines)
│   │
│   ├── typescript/
│   │   ├── index.ts           # generateTypeScript(ir, opts) -> FileMap
│   │   ├── type-emitter.ts    # Entity, CreateInput, UpdateInput interfaces
│   │   ├── picklist-emitter.ts    # PicklistValue<K>, union key types
│   │   ├── common-emitter.ts      # LiferayPage<T>, HttpClient, etc.
│   │   ├── repository-emitter.ts  # Repository classes with CRUD + relationships
│   │   ├── query-builder-emitter.ts
│   │   ├── config-emitter.ts      # SDKConfig, createFetchClient()
│   │   ├── manager-emitter.ts     # LiferayObjectManager
│   │   └── barrel-emitter.ts      # index.ts barrel exports
│   │
│   └── java/                  # Future: same emitter structure for Java
│       └── ...
│
├── writer/
│   └── index.ts               # writeFileMap(fileMap, outputDir) -> void
│
└── index.ts                   # Programmatic API barrel export
```

### Structure Rationale

- **`cli/`:** Isolated from core logic. The CLI is a thin shell that loads config, calls the core pipeline, and reports results. This lets the same pipeline be used programmatically via `import`.
- **`parser/`:** The ONLY module that knows the raw Liferay JSON format. If Liferay changes their export schema, only this module changes. Generators never see raw JSON.
- **`schema/`:** Contains only TypeScript interfaces/types/enums for the IR. No logic, no functions. This is the contract between parser and generators.
- **`generators/`:** Each language target is a self-contained directory. Generators receive the IR and return a `FileMap`. They share naming utilities and the CodeWriter but are otherwise independent.
- **`writer/`:** Handles all filesystem I/O for generated output. Generators produce in-memory FileMaps; the writer handles mkdir, write, and cleanup. This separation makes generators pure and testable without touching disk.

## Architectural Patterns

### Pattern 1: FileMap (In-Memory Output Representation)

**What:** Generators produce a `Record<string, string>` mapping file paths to file contents, rather than writing to disk directly. A separate writer component handles filesystem I/O.

**When to use:** Always. This is the standard in Prisma, Morphir, and most code generators. Prisma calls it `FileMap`, Morphir defines it as "a dictionary of file path and file content."

**Trade-offs:**
- Pro: Generators become pure functions (input IR, output FileMap) -- trivially testable
- Pro: Enables dry-run mode, diff mode, and preview without touching disk
- Pro: Writer can handle formatting (Prettier), conflict detection, and cleanup in one place
- Con: For very large codebases, holding all output in memory could be a concern (not relevant here -- SDKs are small)

**Example:**
```typescript
// generators/base.ts
export type FileMap = Record<string, string>;

export interface GeneratorOptions {
  typesOnly: boolean;
  objectFilter?: { include?: string[]; exclude?: string[] };
}

export interface Generator {
  generate(ir: ObjectFolder, options: GeneratorOptions): FileMap;
}

// Usage in generator
const files: FileMap = {};
files["types/referral.ts"] = emitEntityType(referralDef);
files["types/contract.ts"] = emitEntityType(contractDef);
files["repositories/referralRepository.ts"] = emitRepository(referralDef);
return files;
```

### Pattern 2: CodeWriter (Structured String Builder)

**What:** A utility class that manages indentation, newlines, and block scoping for generating syntactically correct code. Avoids raw string concatenation while staying simpler than full AST manipulation.

**When to use:** Use CodeWriter for this project instead of ts-morph or the TypeScript Compiler API. The generated code consists of interfaces, classes, and simple method bodies -- template literals with a CodeWriter hit the sweet spot of readability and maintainability. Full AST manipulation (ts-morph, TypeScript Compiler API) is overkill for generating straightforward type definitions and repository classes. Template literals alone become fragile once you add conditionals and nested blocks -- CodeWriter solves that.

**Trade-offs:**
- Pro: Generated code is readable in the emitter source (you can "see" the output shape)
- Pro: No heavy dependencies (ts-morph adds ~15MB)
- Pro: Easy to understand and modify for new team members
- Con: No syntax validation at generation time (solved by compiling the output in tests)
- Con: More manual than AST for complex transformations (not needed here)

**Example:**
```typescript
// generators/code-writer.ts
export class CodeWriter {
  private lines: string[] = [];
  private indentLevel = 0;
  private indentStr = "  ";

  line(text: string = ""): this {
    this.lines.push(text ? this.indent() + text : "");
    return this;
  }

  block(opener: string, fn: () => void): this {
    this.line(opener + " {");
    this.indentLevel++;
    fn();
    this.indentLevel--;
    this.line("}");
    return this;
  }

  toString(): string {
    return this.lines.join("\n") + "\n";
  }

  private indent(): string {
    return this.indentStr.repeat(this.indentLevel);
  }
}

// Usage in emitter
function emitEntityType(def: ObjectDefinition): string {
  const w = new CodeWriter();
  w.block(`export interface ${def.className}`, () => {
    w.line(`id: number;`);
    for (const field of def.fields) {
      w.line(`${field.name}${field.required ? "" : "?"}: ${field.tsType};`);
    }
  });
  return w.toString();
}
```

### Pattern 3: Emitter-per-Concern (Single Responsibility Generators)

**What:** Each "kind" of generated file has its own emitter module. A type emitter generates type interfaces. A repository emitter generates repository classes. A config emitter generates SDK configuration. The top-level generator orchestrates which emitters to call.

**When to use:** Always for generators of this complexity. Prisma uses this exact pattern -- `createClientFile`, `createModelFile`, `createEnumExports` are all separate file generators. OpenAPI Generator uses per-file template resolution.

**Trade-offs:**
- Pro: Each emitter is focused and testable in isolation
- Pro: Adding a new kind of output (e.g., a new "batch-operations" emitter) doesn't touch existing emitters
- Pro: The `typesOnly` mode is trivially implemented by skipping non-type emitters
- Con: Slightly more files in the project structure (worthwhile trade-off)

**Example:**
```typescript
// generators/typescript/index.ts
export function generateTypeScript(
  ir: ObjectFolder,
  options: GeneratorOptions
): FileMap {
  const files: FileMap = {};

  // Always emit types
  Object.assign(files, emitCommonTypes());
  Object.assign(files, emitPicklistTypes(ir.picklists));
  for (const obj of ir.objects) {
    Object.assign(files, emitEntityTypes(obj));
  }

  // Skip runtime code in typesOnly mode
  if (!options.typesOnly) {
    for (const obj of ir.objects) {
      Object.assign(files, emitRepository(obj, ir));
    }
    Object.assign(files, emitQueryBuilder());
    Object.assign(files, emitConfig());
    Object.assign(files, emitManager(ir));
  }

  Object.assign(files, emitBarrelExports(ir, options));
  return files;
}
```

### Pattern 4: Strategy Pattern for Multi-Language Targets

**What:** A generator registry maps language identifiers to generator implementations. The orchestration layer (CLI command) looks up the right generator by language string and invokes it. All generators conform to the same interface.

**When to use:** When supporting multiple output languages. Prisma uses a generator registry that maps provider names to implementations. OpenAPI Generator has `CodegenConfig.java` as the common interface that each language extends.

**Trade-offs:**
- Pro: Adding a new language target means adding a new directory, not modifying existing code
- Pro: Config file's `targets[]` maps cleanly to registry lookups
- Pro: Makes the future plugin system (Phase 4) a natural extension
- Con: Slight indirection -- but this is the standard approach and well understood

**Example:**
```typescript
// generators/base.ts
export interface Generator {
  readonly language: string;
  generate(ir: ObjectFolder, options: GeneratorOptions): FileMap;
}

// generators/registry.ts
const generators = new Map<string, Generator>();

export function registerGenerator(gen: Generator): void {
  generators.set(gen.language, gen);
}

export function getGenerator(language: string): Generator {
  const gen = generators.get(language);
  if (!gen) throw new Error(`Unknown language: ${language}`);
  return gen;
}

// Registration at startup
registerGenerator(new TypeScriptGenerator());
// registerGenerator(new JavaGenerator()); // Phase 2
```

## Data Flow

### Generation Pipeline Flow

```
Raw JSON File(s)
    |
    v
[Validator] --- Zod schema.parse(rawJSON)
    |              |
    | valid        | invalid -> throw with structured errors
    v
[Parser] --- parseObjectFolder(validatedJSON) -> ObjectFolder (IR)
    |         parsePicklists(picklistJSON) -> PicklistDefinition[]
    |         Link picklists to fields via objectFieldSettings
    |         Build lookup maps (byERC, byName)
    |         Resolve relationships (forward + inverse)
    v
[IR Schema] --- Normalized, language-agnostic data model
    |             No raw JSON artifacts remain
    |             All cross-references resolved
    |             Relationships bidirectional
    v
[Generator Registry] --- Select generator by language string
    |
    v
[Language Generator] --- Iterate IR objects, call per-concern emitters
    |                     Each emitter uses CodeWriter
    |                     Returns FileMap { path: content }
    v
[File Writer] --- Create output directories
                  Write files from FileMap
                  Clean stale files from previous runs
                  Optional: run Prettier on output
```

### IR Resolution Flow (Parser Internals)

```
Raw Object Folder JSON
    |
    +-- objectFolderItems[] ---------+
    |                                |
    v                                v
  objectDefinition            objectDefinition
    |                                |
    +-- objectFields[]               +-- objectFields[]
    |     |                          |
    |     +-- businessType           |
    |     |   -> normalize to        |
    |     |      FieldType enum      |
    |     |                          |
    |     +-- objectFieldSettings    |
    |         -> extract FK name     |
    |         -> extract parent ERC  |
    |         -> match picklist ERC  |
    |                                |
    +-- objectRelationships[]        |
          |                          |
          +-- Build forward rels     |
          +-- Build inverse rels ----+
              (cross-reference via
               externalReferenceCode)
```

### Key Data Flows

1. **Config -> Pipeline:** CLI reads `liferay-sdk.config.json`, iterates `targets[]`, and for each target calls: validate -> parse -> generate(language) -> write(outputDir). Parsing happens once; generation happens per target.

2. **IR Resolution:** The parser builds lookup maps (`Map<erc, ObjectDefinition>`) to resolve relationships in O(1). For each relationship field, it looks up the parent object by ERC and creates both a forward relationship (parent->children) and an inverse relationship (child->parent). This ensures generators can emit bidirectional navigation without re-parsing.

3. **Picklist Linking:** Optional. If picklist JSON is provided, the parser matches each `Picklist`/`MultiselectPicklist` field to its picklist definition via the field's `objectFieldSettings` property. Matched fields get a reference to the picklist; unmatched fields fall back to `string`.

4. **FileMap Assembly:** Each emitter contributes entries to the FileMap. The top-level generator orchestrates which emitters run (e.g., skipping repository emitters in `typesOnly` mode). The FileMap is passed to the writer only after all emitters complete -- this ensures no partial writes on error.

## Scaling Considerations

| Scale | Architecture Adjustments |
|-------|--------------------------|
| 1-50 objects (current) | Single-pass generation, all in memory. No optimization needed. |
| 50-500 objects | May want parallel emitter execution per object. FileMap stays in memory. |
| 500+ objects | Streaming writes (emit + write per object instead of accumulating). Unlikely for this domain. |

### Scaling Priorities

1. **First bottleneck: Parse time for large JSONs.** Solved by the IR lookup maps -- O(1) relationship resolution instead of O(n^2) scanning. Already addressed in the architecture.
2. **Second bottleneck: Generator output size.** For very large object counts, the FileMap could consume non-trivial memory. Mitigation: stream writes per-object. Not needed until 500+ objects, which is rare in Liferay projects.

## Anti-Patterns

### Anti-Pattern 1: Generators Accessing Raw JSON

**What people do:** Pass the raw Liferay JSON directly to generators, parsing fields inline during code generation.
**Why it's wrong:** Couples every generator to the Liferay JSON format. When Liferay changes their export schema (and they will between versions), every generator breaks. Also duplicates parsing logic across languages.
**Do this instead:** The parser is the ONLY module that touches raw JSON. It produces a clean IR. Generators receive the IR and nothing else. This is the single most important boundary in the architecture.

### Anti-Pattern 2: One Giant Generator Function

**What people do:** A single function that generates all files for a language -- types, repositories, config, manager -- in one massive function with interleaved string building.
**Why it's wrong:** Untestable, unreadable, and impossible to extend. Adding a new kind of output requires modifying the monolith. The `typesOnly` flag becomes a mess of conditionals scattered throughout.
**Do this instead:** Emitter-per-concern pattern. Each emitter is a pure function: IR -> FileMap entries. The orchestrating generator decides which emitters to invoke.

### Anti-Pattern 3: Using Full AST Libraries (ts-morph) for Simple Output

**What people do:** Reach for ts-morph or the TypeScript Compiler API to generate interfaces and simple classes.
**Why it's wrong:** ts-morph adds ~15MB of dependencies, has a complex API, and is designed for AST manipulation (refactoring, analysis). For generating type interfaces and repository classes from a known schema, it is overkill. The generated code shapes are predictable -- there is no need for AST-level correctness guarantees when snapshot tests catch syntax issues.
**Do this instead:** CodeWriter + template literals for code emission. Validate the output compiles by running `tsc --noEmit` on generated code in integration tests.

### Anti-Pattern 4: Writing Files During Generation

**What people do:** Each emitter writes its output to disk immediately as it generates.
**Why it's wrong:** If generation fails halfway, the output directory is in a corrupt state with some new files and some stale files. Also makes generators impure and hard to test.
**Do this instead:** FileMap pattern. Accumulate all output in memory, then write atomically. On error, no files are touched. The writer can also diff against the previous output to only write changed files.

### Anti-Pattern 5: Hardcoding Language-Specific Decisions in the IR

**What people do:** Put TypeScript type names (e.g., `string`, `number`) directly in the IR, or include language-specific formatting in the normalized schema.
**Why it's wrong:** The IR must be language-agnostic. If the IR contains `tsType: "string"`, the Java generator has to ignore/re-map it. The IR becomes coupled to the first language implemented.
**Do this instead:** Use a normalized `FieldType` enum in the IR (e.g., `TEXT`, `INTEGER`, `BOOLEAN`, `DATE`). Each language generator maps `FieldType` to its own type system. TypeScript maps `INTEGER -> number`. Java maps `INTEGER -> Integer`.

## Integration Points

### External Services

| Service | Integration Pattern | Notes |
|---------|---------------------|-------|
| Liferay DXP | JSON file input (Object Folder Definition export) | No runtime API calls. Phase 4 may add direct API fetch. |
| npm registry | Package distribution | `npx liferay-sdk generate` as the primary entry point |
| Prettier | Optional post-generation formatting | Run on FileMap contents before writing to disk |

### Internal Boundaries

| Boundary | Communication | Notes |
|----------|---------------|-------|
| CLI -> Core Pipeline | Function calls with typed options | CLI is a thin orchestrator, not business logic |
| Parser -> IR | Pure function: `rawJSON -> ObjectFolder` | One-way. Parser produces IR; IR never flows back to parser |
| IR -> Generators | Read-only. Generators receive `ObjectFolder` by reference | Generators MUST NOT mutate the IR (multiple generators share it) |
| Generators -> Writer | FileMap handoff | Generators return `Record<string, string>`; writer handles I/O |
| Generator <-> Emitters | Function calls within language directory | Each emitter is a module-level function, not a class |

## Build Order Implications

The 3-layer architecture creates clear dependency ordering for implementation:

```
Phase 1: Foundation
  schema/types.ts          # IR interfaces (no dependencies)
  generators/base.ts       # Generator interface + FileMap type
  generators/naming.ts     # Naming utilities
  generators/code-writer.ts # CodeWriter utility

Phase 2: Parser
  parser/validator.ts      # Zod schemas (depends on: schema/types.ts)
  parser/index.ts          # Object folder parser (depends on: schema, validator)
  parser/picklist-parser.ts # Picklist parser (depends on: schema, validator)

Phase 3: TypeScript Generator (incremental, emitter by emitter)
  generators/typescript/type-emitter.ts       # First: types only
  generators/typescript/common-emitter.ts     # Shared types
  generators/typescript/picklist-emitter.ts   # Picklist types
  generators/typescript/repository-emitter.ts # CRUD + relationships
  generators/typescript/query-builder-emitter.ts
  generators/typescript/config-emitter.ts
  generators/typescript/manager-emitter.ts
  generators/typescript/barrel-emitter.ts
  generators/typescript/index.ts              # Orchestrator

Phase 4: Writer + CLI
  writer/index.ts          # FileMap -> disk
  cli/config-loader.ts     # Config file handling
  cli/commands/generate.ts # Wire it all together
  cli/commands/inspect.ts  # Debug/visualization tool
  cli/commands/init.ts     # Config scaffolding
  cli/index.ts             # Entry point
```

**Key dependency insight:** The IR schema (Phase 1) must be designed first because both the parser and all generators depend on it. Getting the IR interfaces right is the critical architectural decision -- everything else flows from it.

**Incremental delivery:** The emitter-per-concern pattern means each TypeScript emitter can be built and tested independently. You can ship `typesOnly` mode as soon as the type emitters work, even before repositories and the manager are complete.

## Sources

- [Prisma Client Generation Pipeline - DeepWiki](https://deepwiki.com/prisma/prisma/2.1-client-generation-pipeline) - Detailed pipeline architecture, DMMF design, FileMap pattern
- [Prisma ARCHITECTURE.md](https://github.com/prisma/prisma/blob/main/ARCHITECTURE.md) - Monorepo structure, DMMF as JSON AST
- [Prisma Generators Reference](https://www.prisma.io/docs/orm/prisma-schema/overview/generators) - Generator interface, provider resolution
- [OpenAPI Generator Templating](https://openapi-generator.tech/docs/templating/) - Template engine approach, Mustache/Handlebars
- [OpenAPI Generator Customization](https://openapi-generator.tech/docs/customization/) - CodegenConfig interface, per-language class hierarchy
- [Morphir Scala Backend](https://morphir.finos.org/docs/scala-backend/) - FileMap pattern, IR -> code generation functions
- [Morphir TypeScript API](https://morphir.finos.org/docs/typescript-api/) - IR type system, Distribution -> FileMap pipeline
- [ts-morph Documentation](https://ts-morph.com/) - TypeScript AST manipulation (evaluated, not recommended for this project)
- [Fern SDK Generator](https://github.com/fern-api/fern) - Multi-language SDK generation from API specs
- [Best SDK Generation Tools 2025 - Fern](https://buildwithfern.com/post/best-sdk-generation-tools-multi-language-api) - SDK generator landscape
- [Zod Documentation](https://zod.dev/) - TypeScript-first schema validation
- [Effective Snapshot Testing - Kent C. Dodds](https://kentcdodds.com/blog/effective-snapshot-testing) - Testing strategies for generated output
- [LLVM Code Generator Documentation](https://llvm.org/docs/CodeGenerator.html) - IR design principles (target-independent, multi-backend)

---
*Architecture research for: Liferay Object SDK Generator (Parser -> IR -> Generator pipeline)*
*Researched: 2026-03-24*
