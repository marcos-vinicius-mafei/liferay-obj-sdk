# CLI and Config Examples

This document captures example CLI usage and config-file behavior expected from the generator.

## Generate

```bash
npx liferay-sdk generate \
  --input ./object-folder.json \
  --output ./src/generated \
  --lang typescript
```

## Generate with Picklists

```bash
npx liferay-sdk generate \
  --input ./object-folder.json \
  --picklists "./liferay/**/*-picklist.json" \
  --output ./src/generated \
  --lang typescript
```

Alternative input form:

```bash
npx liferay-sdk generate \
  --input ./object-folder.json \
  --picklists ./liferay/picklists \
  --output ./src/generated \
  --lang typescript
```

## Generate Types Only

```bash
npx liferay-sdk generate \
  --input ./object-folder.json \
  --output ./src/generated \
  --lang typescript \
  --types-only
```

## Inspect

```bash
npx liferay-sdk inspect --input ./object-folder.json
```

## Init

```bash
npx liferay-sdk init
```

## Example Config

```json
{
  "input": "./liferay/object-folder.json",
  "picklists": "./liferay/**/*-picklist.json",
  "targets": [
    {
      "lang": "typescript",
      "output": "./frontend/src/generated",
      "options": {
        "typesOnly": false,
        "includeJSDoc": true,
        "includeSystemObjects": false,
        "httpClientType": "fetch"
      },
      "objectFilter": {
        "include": ["Referral", "Referrer", "Contract", "Therapist"],
        "exclude": []
      }
    },
    {
      "lang": "java",
      "output": "./backend/src/main/java/com/myapp/sdk",
      "options": {
        "typesOnly": true,
        "packageName": "com.myapp.sdk",
        "useLombok": true,
        "useJackson": true
      },
      "objectFilter": {
        "include": [],
        "exclude": ["AuditEvent"]
      }
    }
  ]
}
```

## Expected Config Behavior

- `generate` with no extra flags should use `liferay-sdk.config.json` when present.
- `picklists` accepts either a directory path or a glob pattern.
- `targets[]` allows multi-target generation in a single run.
- `objectFilter` is target-specific.
- `typesOnly` may differ per target.
- separate repos may keep separate config files if multi-target is unnecessary.

## `--types-only` Output Contract

When `typesOnly` is enabled:

| Artifact | Included |
|----------|----------|
| `types/*.ts` | Yes |
| `types/picklists.ts` | Yes |
| `types/common.ts` | Yes |
| `repositories/*.ts` | No |
| `query-builder.ts` | No |
| `config.ts` | No |
| `manager.ts` | No |
