# Object Folder Shape Reference

This document captures the expected structure of the Liferay Object Folder export and the related picklist inputs used by the generator.

## Object Folder JSON

The Object Folder export is the primary generator input.

```json
{
  "name": "FolderName",
  "label": { "en_GB": "..." },
  "externalReferenceCode": "uuid",
  "objectFolderItems": [
    {
      "objectDefinitionExternalReferenceCode": "uuid",
      "objectDefinition": {
        "name": "ObjectName",
        "label": { "en_GB": "..." },
        "pluralLabel": { "en_GB": "..." },
        "restContextPath": "/o/c/resource-name",
        "scope": "site",
        "system": false,
        "objectFields": [],
        "objectRelationships": []
      }
    }
  ]
}
```

## Core ObjectDefinition Fields

| Field | Meaning |
|-------|---------|
| `name` | Logical object name used for generated types and repositories |
| `pluralLabel` | Human-friendly plural label |
| `restContextPath` | REST base path for the object |
| `scope` | `site` or `company`; used for URL construction |
| `system` | Whether the object is a system object |
| `objectFields` | Field definitions, including relationship-backed FK fields |
| `objectRelationships` | Relationship metadata exported by Liferay |

## Business Type Mapping

| Liferay businessType | TypeScript target | Java target |
|----------------------|------------------|-------------|
| `Text` | `string` | `String` |
| `LongText` | `string` | `String` |
| `RichText` | `string` | `String` |
| `Integer` | `number` | `Integer` |
| `LongInteger` | `number` | `Long` |
| `Decimal` | `number` | `BigDecimal` |
| `Boolean` | `boolean` | `Boolean` |
| `Date` | `string` (ISO 8601) | `LocalDate` |
| `DateTime` | `string` (ISO 8601) | `LocalDateTime` |
| `Picklist` | `PicklistValue<K>` | `PicklistValue<K>` |
| `MultiselectPicklist` | `PicklistValue<K>[]` | `List<PicklistValue<K>>` |
| `Attachment` | `number` | `Long` |
| `Relationship` | `number` | `Long` |

## Picklist Value Shape

Picklists are not plain strings. The generated SDK preserves Liferay's object shape:

```ts
export interface PicklistValue<K extends string = string> {
  key: K;
  name: string;
  name_i18n?: Record<string, string>;
}
```

Without picklist input, `K` remains `string`.
With picklist input, `K` can be narrowed to a generated union type.

## Picklist Input Contract

The generator does not assume a single aggregated picklists file.
It should accept either:
- a directory containing one JSON file per picklist
- a glob pattern such as `./liferay/**/*-picklist.json`

Each matched file should contain one exported picklist definition such as:

```json
{
  "system": false,
  "name_i18n": { "en-GB": "Session Schedule Reason" },
  "name": "Session Schedule Reason",
  "externalReferenceCode": "PL_SESSION_SCHEDULE_REASON",
  "listTypeEntries": [
    {
      "name_i18n": { "en-GB": "Scheduled" },
      "name": "Scheduled",
      "key": "Scheduled",
      "externalReferenceCode": "SCHEDULED"
    }
  ]
}
```

## Picklist Loading and Matching Rule

The loader should collect all matching picklist files first, then the parser links each `Picklist` or `MultiselectPicklist` field to its picklist definition through `objectFieldSettings` in the Object Definition JSON.

Expected behavior:
- If the match is found, the field gets a strongly typed union-backed `PicklistValue<K>`.
- If the match is missing, the field falls back to `PicklistValue<string>`.
- The fallback should not silently hide the problem; the parser should emit a warning or structured signal.
- File ordering must not affect the final IR or generated output.

## Parsing Expectations

The parser is expected to:
- validate the raw JSON before IR construction
- expand the picklist directory or glob input into a deterministic file list
- normalize business types to an internal enum
- preserve `restContextPath`, `scope`, and `system`
- resolve relationship metadata into normalized IR
- build deterministic lookup maps and sorted collections
