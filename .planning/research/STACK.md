# Stack Research

**Domain:** TypeScript SDK/Code Generator CLI (JSON-to-typed-code pipeline)
**Researched:** 2026-03-24
**Confidence:** HIGH

## Recommended Stack

### Core Technologies

| Technology | Version | Purpose | Why Recommended |
|------------|---------|---------|-----------------|
| TypeScript | ~5.8.3 | Language for the generator itself | Latest stable 5.x. TS 6.0 released 2026-03-23 but is one day old -- too early to adopt. 5.8 is battle-tested, supports `--erasableSyntaxOnly` for Node native TS execution, and all tooling is proven compatible. Upgrade to 6.x in a future milestone after ecosystem catches up. **Confidence: HIGH** |
| Node.js | >=20 (target 22 LTS) | Runtime | Node 20 EOL is 2026-04-30 (one month away). Node 22 LTS is in maintenance until 2027-04-30. Set `engines` to `>=20` for compatibility but develop/test against 22. **Confidence: HIGH** |
| Commander.js | ^14.0.3 | CLI framework | 122K+ dependents, the de facto standard for Node CLIs. v14 requires Node >=20, supports both CJS and ESM. v15 (ESM-only) ships May 2026 -- too soon to adopt. The project already decided on Commander in PROJECT.md. **Confidence: HIGH** |
| Zod | ^4.3.6 | JSON input validation | Zod 4 delivers 14x faster string parsing over v3, 2.3x smaller bundle, and native `.toJSONSchema()`. TypeScript-first with full type inference from schemas -- perfect for validating Object Folder Definition JSON and Picklist JSON before parsing into IR. **Confidence: HIGH** |
| Vitest | ^4.1.1 | Testing framework | Native ESM support with zero config, native TypeScript without ts-jest, 10-20x faster watch mode than Jest. The PROJECT.md specifies Jest, but this is a strong override recommendation: Jest's ESM support remains experimental in 2026 and requires flags + ts-jest for TypeScript. Vitest is the 2026 default for new ESM-first TypeScript projects. **Confidence: HIGH** |

### Code Generation Approach

| Approach | Recommendation | Rationale |
|----------|---------------|-----------|
| **String template literals** | **USE THIS** | The generator emits structured, predictable TypeScript files (types, classes, methods). Template literals with helper functions give full control, zero dependencies, and are trivial to debug. This is what Prisma's generator does internally for predictable output shapes. |
| ts-morph (AST-based) | Do not use | ts-morph (v27.0.2) wraps the TypeScript compiler API. It excels at *refactoring existing code* and *complex AST transformations* but is overkill for *generating new files from scratch*. Adds ~15MB to node_modules, pins to a specific TS compiler version (currently supports up to TS 5.9, no confirmed TS 6 support), and makes templates harder to read/maintain. The generator output is highly predictable -- AST manipulation adds complexity without proportional value. |
| Handlebars/EJS templates | Do not use | External template engines add indirection (separate .hbs files, partial registration, helpers) for a marginal readability gain. OpenAPI Generator uses Handlebars but it targets dozens of languages -- the abstraction pays off there. For a single-language generator with predictable output, TypeScript template literals + helper functions are simpler, type-safe, and keep everything in one language. |

**Confidence: HIGH** -- This is the proven pattern for TypeScript-to-TypeScript generators. String template literals with Prettier formatting is the sweet spot of simplicity and output quality.

### Build & Distribution

| Technology | Version | Purpose | Why Recommended |
|------------|---------|---------|-----------------|
| tsdown | ^0.20.3 | Bundle for npm distribution | Spiritual successor to tsup, powered by Rolldown (next-gen Vite bundler). Generates ESM output, .d.ts declarations, handles CLI entry point. tsup is no longer actively maintained and recommends tsdown. Has built-in migration from tsup configs. **Confidence: MEDIUM** -- tsdown is at 0.x, which means API may shift. Fallback: use tsc for compilation + manual package.json exports. |
| tsc | (via typescript) | Type checking | Run `tsc --noEmit` in CI for type safety. Even with tsdown bundling, tsc remains the source of truth for type correctness. **Confidence: HIGH** |
| Prettier | ^3.6.2 | Format generated code | The generated TypeScript output should be human-readable and consistent. Use Prettier's programmatic API (`prettier.format()`) to format generated files before writing to disk. This eliminates the need for precise whitespace management in template literals. **Confidence: HIGH** |

### Supporting Libraries

| Library | Version | Purpose | When to Use |
|---------|---------|---------|-------------|
| picocolors | ^1.1.x | Terminal colors | 14x smaller and 2x faster than chalk. Supports CJS+ESM. Use for colored CLI output (success/error/warning messages). No chaining needed for this project's simple output needs. **Confidence: HIGH** |
| ora | ^9.0.0 | Terminal spinners | Elegant spinner for `generate` and `inspect` commands that may take a moment. ESM-only package, aligns with project's ESM-pure constraint. **Confidence: HIGH** |
| cli-table3 | ^0.6.5 | Table output | For the `inspect` command -- display objects, fields, relationships in a readable table. Battle-tested, 0 active vulnerabilities. **Confidence: HIGH** |
| fast-glob | ^3.3.x | File discovery | Only needed if implementing multi-file input patterns or config file discovery. For V1 with explicit `--input` flag pointing to a single JSON, `node:fs` is sufficient. Add later if needed. **Confidence: MEDIUM** |

### Development Tools

| Tool | Purpose | Notes |
|------|---------|-------|
| Vitest | Unit + integration tests | `vitest.config.ts` with minimal config. Use `vitest --run` in CI, `vitest` in watch mode for dev. |
| Biome | Lint + format source code | Modern, fast, single-tool replacement for ESLint + Prettier *for source code*. Note: Prettier is still needed programmatically for *generated* output formatting. Biome handles linting the generator's own source. |
| tsdown | Build + bundle | `tsdown src/index.ts src/cli.ts --format esm --dts` for library + CLI entry points. |
| tsx | Dev-time execution | Run TypeScript directly during development without build step. `tsx src/cli.ts generate --input test.json`. |

## Installation

```bash
# Core dependencies
npm install commander@^14 zod@^4 picocolors ora cli-table3

# Build + dev dependencies
npm install -D typescript@~5.8 tsdown vitest prettier tsx @biomejs/biome
```

## Package.json Configuration

```jsonc
{
  "type": "module",
  "engines": { "node": ">=20" },
  "exports": {
    ".": {
      "import": "./dist/index.js",
      "types": "./dist/index.d.ts"
    }
  },
  "bin": {
    "liferay-sdk": "./dist/cli.js"
  },
  "files": ["dist"],
  "scripts": {
    "build": "tsdown src/index.ts src/cli.ts --format esm --dts",
    "check": "tsc --noEmit",
    "test": "vitest --run",
    "test:watch": "vitest",
    "dev": "tsx src/cli.ts",
    "lint": "biome check .",
    "lint:fix": "biome check --write ."
  }
}
```

## Alternatives Considered

| Recommended | Alternative | When to Use Alternative |
|-------------|-------------|-------------------------|
| Vitest ^4.1 | Jest ^30 + ts-jest | Only if project already has deep Jest infrastructure with custom matchers/reporters that would be expensive to migrate. For a greenfield ESM project, Vitest wins on every axis. |
| Zod ^4.3 | AJV + TypeBox | If you need JSON Schema compliance (e.g., validating against a published JSON Schema spec). AJV is 5-18x faster for complex validations. For this project, we define our own validation shapes and Zod's TypeScript inference is more valuable than raw speed. |
| tsdown ^0.20 | tsc (direct) | If tsdown's 0.x stability becomes an issue, fall back to `tsc` with `"module": "NodeNext"` in tsconfig.json. You lose bundling but gain zero-dependency builds. Acceptable for a CLI tool where bundle size matters less. |
| tsdown ^0.20 | tsup ^8.x | tsup is feature-complete and stable but officially unmaintained. Acceptable if tsdown has a blocking bug, but prefer the actively maintained path. |
| picocolors | chalk ^5.6 | If you need 256-color or TrueColor support, or chained style composition (`chalk.bold.red.bgWhite`). For simple CLI messages, picocolors is sufficient and lighter. |
| String templates | ts-morph ^27 | If the generator needs to *read and modify existing user code* (e.g., a future plugin system that patches existing files). For pure generation from IR, string templates are simpler. |
| Biome | ESLint + Prettier | If you need ESLint plugins not yet available in Biome (e.g., eslint-plugin-import for import ordering). Biome covers >90% of common lint rules and is 10-100x faster. |

## What NOT to Use

| Avoid | Why | Use Instead |
|-------|-----|-------------|
| Jest + ts-jest | ESM support is still experimental in Jest 30 (requires `--experimental-vm-modules` flag). ts-jest adds a slow transpilation layer. Configuration overhead for what should be zero-config in 2026. | Vitest ^4.1 -- native ESM, native TypeScript, zero config. |
| ts-morph for generation | 15MB+ dependency, pins to specific TS compiler version, overkill for generating new files. Introduces AST complexity where string concatenation suffices. Risk: ts-morph v27 only supports TS 5.9, no confirmed TS 6 compatibility yet. | String template literals + Prettier formatting. |
| Handlebars/EJS/Mustache | Adds separate template files, partial registration, custom helpers -- all in a non-TypeScript DSL. Loses type safety in templates. Makes debugging harder (template errors vs code errors). | TypeScript template literal functions. Keep generation logic in the same language as the output. |
| webpack/rollup (direct) | Over-engineered for a CLI library. Webpack has massive config surface. Direct rollup lacks the TypeScript/DTS conventions tsdown handles automatically. | tsdown (or tsc fallback). |
| chalk ^5.6 | 101KB vs picocolors' 7KB. ESM-only which is fine, but offers features (TrueColor, chaining) this project does not need. | picocolors for basic colored output. |
| fs-extra | Node.js 20+ has `fs.cp`, `fs.rm` with `recursive: true`, and `fs/promises` covers all use cases. fs-extra was essential in Node 14 era but is now redundant. | `node:fs/promises` -- zero dependencies. |
| inquirer/prompts | This is a code generator, not an interactive wizard. The CLI takes flags (`--input`, `--output`, `--lang`). Interactive prompts slow down CI/CD usage and `npx` workflows. | Commander.js options + config file (`liferay-sdk.config.json`). |
| CJS dual-package | Dual CJS/ESM packages are a maintenance burden with subtle bugs. The project targets Node 20+ which has full ESM support. Every downstream consumer can use ESM. | Pure ESM (`"type": "module"`). |

## Stack Patterns by Variant

**If tsdown proves unstable (0.x risk):**
- Fall back to `tsc` with `tsconfig.json` targeting `"module": "NodeNext"`, `"moduleResolution": "NodeNext"`
- Use `tsc` for both type checking and compilation
- Slightly slower builds but zero risk of bundler bugs

**If ts-morph becomes needed (future plugin system):**
- Add ts-morph only in Phase 4 when plugin system needs to read/modify existing user code
- Keep current string template approach for core generation
- ts-morph would be a dev dependency of the plugin subsystem, not core

**If generated output needs runtime validation (Phase 3):**
- Consider shipping a tiny `@liferay-sdk/runtime` package with Zod schemas for input validation
- Or use `@zod/mini` (1.9KB gzipped) for tree-shakable runtime validation in generated code
- Current Phase 1 scope generates zero-dependency code, so this is deferred

## Version Compatibility

| Package | Compatible With | Notes |
|---------|-----------------|-------|
| TypeScript ~5.8.3 | tsdown ^0.20, Vitest ^4.1, Zod ^4.3 | All tested against TS 5.5+. TS 6.0 just released (2026-03-23) -- let ecosystem validate before upgrading. |
| Commander ^14.0.3 | Node >=20 | v14 requires Node 20+. ESM + CJS dual. v15 (May 2026) will be ESM-only. |
| Vitest ^4.1.1 | Vite 7/8, TypeScript 5.x | Native ESM, no transpilation layer needed. |
| Zod ^4.3.6 | TypeScript >=5.5 | Zod 4 requires TS 5.5+. Upgrade TS first if on older version. |
| ora ^9.0.0 | Node >=18 | ESM-only package. Compatible with project's ESM-pure constraint. |
| tsdown ^0.20.3 | Rolldown (bundled) | Pre-1.0 but actively developed by Vite team. Breaking changes possible between minor versions. Pin exact version. |

## Architecture Alignment

The stack directly supports the 3-layer pipeline architecture from PROJECT.md:

```
Parser Layer:     Zod validates JSON input -> node:fs reads files
IR Layer:         Pure TypeScript interfaces (no library needed)
Generator Layer:  String template literals -> Prettier formats -> node:fs writes
CLI Layer:        Commander.js parses args -> orchestrates pipeline
```

No library touches more than one layer. The IR (Intermediate Representation) is plain TypeScript types with zero dependencies -- exactly as it should be.

## Sources

- [Commander.js npm](https://www.npmjs.com/package/commander) -- version 14.0.3, Node >=20 requirement verified
- [Commander.js GitHub releases](https://github.com/tj/commander.js/releases) -- v15 ESM-only timeline (May 2026)
- [Vitest npm](https://www.npmjs.com/package/vitest) -- version 4.1.1 confirmed
- [Vitest vs Jest 2026 comparison](https://dev.to/saswatapal/why-i-chose-vitest-over-jest-10x-faster-tests-native-esm-support-13g6) -- ESM and performance analysis
- [Zod v4 release notes](https://zod.dev/v4) -- performance improvements, .toJSONSchema()
- [Zod migration guide](https://zod.dev/v4/changelog) -- breaking changes from v3
- [TypeScript 6.0 announcement](https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/) -- released 2026-03-23, last JS-based version
- [TypeScript 5.8 docs](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-8.html) -- erasableSyntaxOnly flag
- [ts-morph npm](https://www.npmjs.com/package/ts-morph) -- v27.0.2, supports up to TS 5.9
- [ts-morph GitHub](https://github.com/dsherret/ts-morph) -- active maintenance, TS 6 compatibility unconfirmed
- [tsdown documentation](https://tsdown.dev/guide/) -- migration from tsup, Rolldown-powered
- [tsdown npm](https://www.npmjs.com/package/tsdown) -- v0.20.3
- [tsup deprecation notice](https://www.npmjs.com/package/tsup) -- recommends tsdown for new projects
- [Prettier API docs](https://prettier.io/docs/api) -- programmatic format() for generated code
- [picocolors GitHub](https://github.com/alexeyraspopov/picocolors) -- 14x smaller, 2x faster than chalk
- [Node.js release schedule](https://nodejs.org/en/about/previous-releases) -- Node 20 EOL April 2026, Node 22 LTS until April 2027
- [Templates vs AST for code generation](https://medium.com/singapore-gds/writing-a-typescript-code-generator-templates-vs-ast-ab391e5d1f5e) -- analysis of tradeoffs
- [Building CLI tools in 2026](https://dev.to/chengyixu/the-complete-guide-to-building-developer-cli-tools-in-2026-a96) -- ecosystem survey

---
*Stack research for: Liferay Object SDK Generator*
*Researched: 2026-03-24*
