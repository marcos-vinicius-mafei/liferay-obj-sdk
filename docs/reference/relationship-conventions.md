# Relationship Conventions Reference

This document captures the relationship assumptions and conventions that the parser and generators should preserve.

## Relationship Model

The current object folder data model assumes one-to-many relationships.

The generator is expected to support navigation in both directions:
- parent -> children
- child -> parent

## Bidirectional Access Pattern

For a relationship such as `Contract -> Referral`:
- the parent repository exposes a method like `getReferrals(contractId)`
- the child repository exposes a method like `getContract(referralId)`

The child -> parent path is resolved through the child FK field, followed by a lookup of the parent entity.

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
- nested fields naming
- FK and ERC resolution from relationship-backed fields
