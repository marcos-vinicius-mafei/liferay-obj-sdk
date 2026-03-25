# Relationship Conventions Reference

This document captures the relationship assumptions and conventions that the parser and generators should preserve.

## Relationship Model

The current object folder data model assumes one-to-many relationships.

The generator is expected to support navigation in both directions:
- parent -> children
- child -> parent

## Bidirectional Access Pattern

For a relationship such as `Contract -> Referral`:
- the parent repository exposes a method like `listReferrals(contractId)`
- the child repository exposes a method like `getContract(referralId)`

The child -> parent path is resolved through the child FK field, followed by a lookup of the parent entity.

### Relationship Method Naming

The generated SDK should use naming that matches the runtime behavior:
- parent -> children: `list{ChildrenPlural}(parentId, query?)`
- child -> parent: `get{ParentSingular}(childId)` or an entity-based overload

Examples:
- `manager.referrer.listReferrals(referrerId, query?)`
- `manager.contract.listReferrals(contractId, query?)`
- `manager.referral.getReferrer(referralId)`
- `manager.referral.getContract(referralId)`

### Parent -> Children Under the Hood

For a relationship such as `Referrer -> Referral`, the generated SDK should list children by calling the child collection endpoint, not by inventing a dedicated nested endpoint.

Example implementation shape:
- parent method: `manager.referrer.listReferrals(referrerId, query?)`
- underlying endpoint: `/o/c/referrals/scopes/{siteId}`
- injected relationship filter: `r_referrerReferral_c_referrerId eq {referrerId}`

Why this is the default:
- the child collection endpoint has the richest query-param support
- it keeps pagination, sorting, fields, nestedFields, search, and `.raw()` available
- it avoids splitting capabilities between `list()` and relationship helpers

### Child -> Parent Under the Hood

For the inverse path, such as `Referral -> Referrer`, the generated SDK should resolve the parent through the child FK metadata and then call the parent repository.

Two common cases:
- when the caller already has the child entity loaded: read the FK from the entity and issue one parent lookup request
- when the caller starts from child `id` or `erc`: issue one request to load the child, then a second request to load the parent

Example implementation shape:
- child method: `manager.referral.getReferrer(referralId)`
- request 1: `GET /o/c/referrals/{referralId}` (or the ERC variant)
- extract FK: `r_referrerReferral_c_referrerId`
- request 2: `GET /o/c/referrers/{referrerId}`

This two-step lookup is expected for child -> parent helper methods that begin from a child identifier rather than a hydrated child entity.

## FK Naming Convention

On the child side, foreign keys follow these patterns:
- custom object parent: `r_{relationshipName}_c_{objectName}Id`
- system `User` parent: `r_{relationshipName}_userId`

Related ERC fields may also be present, for example:
- `r_referrerReferral_c_referrerERC`

The parser should resolve both the FK ID field and the ERC-related metadata from `objectFieldSettings`.

## Relationship Metadata the IR Should Preserve

Each resolved relationship in the IR should retain:
- relationship name
- source object
- target object
- FK field name
- ERC field name when available
- parent object short name
- relationship directionality
- deletion behavior if exported by Liferay

## Nested Fields Convention

For `nestedFields`, the generated query layer should use the pure relationship name rather than the raw FK field name.

Example:
- relationship name: `referrerReferral`
- nested fields usage: `nestedFields("referrerReferral")`

## System vs Custom Objects

System objects differ from custom objects in a few critical ways:
- they may use different REST paths
- they still participate in generated relationship navigation
- they should not have their URLs derived from naming conventions

The IR should preserve:
- `kind: "system" | "custom"`
- the exact `restContextPath`

## Scope-Aware Relationships

Objects can be `site` or `company` scoped.
Scope affects URL construction, but should remain invisible to SDK consumers.

The parser should preserve `scope` in the IR so repositories can decide whether `siteId` is required.

## Example Relationship Graph

Representative object folder data can contain flows such as:
- `User -> Referrer`
- `User -> Contract`
- `Therapist -> Referral`
- `Referral -> SessionSlot`
- `SessionSlot -> SessionScheduleHistory`
- `Contract -> Notification`

The exact fixture data may change, but the generator should preserve the same bidirectional navigation pattern.

## Testing Guidance

Fixture-based tests should cover:
- at least one system object relationship
- at least one site-scoped object
- parent -> child generation
- child -> parent generation
- parent -> child filter injection on the child endpoint
- child -> parent one-request path from a hydrated entity
- child -> parent two-request path from child id or ERC
- nested fields naming
- FK and ERC resolution from relationship-backed fields
