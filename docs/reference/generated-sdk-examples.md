# Generated SDK Examples

This document captures the expected developer experience of the generated SDK. It is a reference target for planning and implementation, not a final public API guarantee.

## Initialization

```ts
import { LiferayObjectManager, createFetchClient } from "./generated";

const manager = new LiferayObjectManager({
  baseUrl: "https://my-liferay.com",
  siteId: 12345,
  httpClient: createFetchClient("Basic dXNlcjpwYXNz"),
});
```

Design intent:
- `httpClient` is injectable
- `createFetchClient()` works in browser and Node 18+
- `siteId` is configured once and applied internally where needed

## CRUD

```ts
const page = await manager.referral.list({ page: 1, pageSize: 20 });
const referral = await manager.referral.getById(42);
const byErc = await manager.referral.getByERC("abc-123-def");

const created = await manager.referral.create({
  youngPersonGivenName: "Alice",
  youngPersonFamilyName: "Smith",
  referralStatus: { key: "pending", name: "Pending" },
});

await manager.referral.patchByERC("abc-123-def", {
  referralStatus: { key: "approved", name: "Approved" },
});

await manager.referral.putByERC("abc-123-def", { ...created });

await manager.referral.patch(42, {
  referralStatus: { key: "approved", name: "Approved" },
});

await manager.referral.put(42, { ...created });
await manager.referral.delete(42);
await manager.referral.deleteByERC("abc-123-def");
```

Expected repository surface:
- `list`
- `getById`
- `getByERC`
- `create`
- `patchByERC`
- `putByERC`
- `put`
- `patch`
- `delete`
- `deleteByERC`

## Picklists

```ts
export interface PicklistValue<K extends string = string> {
  key: K;
  name: string;
  name_i18n?: Record<string, string>;
}
```

Example of narrowed union types:

```ts
type ReferralStatusKey = "pending" | "approved" | "rejected" | "cancelled";

interface Referral {
  referralStatus?: PicklistValue<ReferralStatusKey>;
}
```

## Query Builder

```ts
import { query } from "./generated";

const activeReferrals = await manager.referral.list(
  query()
    .filter((f) =>
      f.and(
        f.eq("referralStatus", "approved"),
        f.contains("youngPersonGivenName", "Maria"),
      ),
    )
    .fields("youngPersonGivenName", "youngPersonFamilyName", "referralStatus")
    .sort("dateCreated", "desc")
    .nestedFields("referrerReferral")
    .page(1, 50)
);
```

## Multiple Sort

```ts
const referrals = await manager.referral.list(
  query()
    .sort("referralStatus", "asc")
    .sort("dateCreated", "desc")
    .sort("id", "asc"),
);
```

Design intent:
- repeated `sort()` calls append clauses in declaration order
- the generated query should map to Liferay's multi-sort syntax
- `.raw({ sort: "..." })` remains available for edge cases not covered by the typed API

Expected methods:
- `filter()`
- `sort()`
- `fields()`
- `page()`
- `nestedFields()`
- `nestedFieldsDepth()`
- `search()`
- `aggregationTerms()`
- `raw()`

## Conditional Query Construction

```ts
let q = query().page(1, 20);

if (statusFilter) {
  q = q.filter((f) => f.eq("referralStatus", statusFilter));
}

if (sortBy) {
  q = q.raw({ sort: sortBy });
}

const results = await manager.referral.list(q);
```

Design intent:
- no special conditional API is needed
- the builder remains idiomatic and chainable
- undefined params can still be merged through `.raw()`

## Raw Escape Hatch

```ts
const results = await manager.referral.list(
  query()
    .fields("id", "referralStatus")
    .raw({
      filter: "contains(youngPersonGivenName,'Maria') and referralStatus eq 'approved'",
      sort: "dateCreated:desc",
      nestedFields: "referrerReferral",
    }),
);
```

Design intent:
- typed methods are the default path
- `.raw()` is the single escape hatch for unsupported query expressions
- when `.raw()` provides the same param as a typed method, the `.raw()` value wins for that param

## Bidirectional Relationships

```ts
const referrals = await manager.referrer.listReferrals(referrerId);
const contractReferrals = await manager.contract.listReferrals(contractId);

const referrer = await manager.referral.getReferrer(referralId);
const contract = await manager.referral.getContract(referralId);
const therapist = await manager.referral.getTherapist(referralId);
```

Design intent:
- parent repositories expose child collection helpers
- child repositories expose parent lookup helpers
- relationship methods can also accept query options where relevant

Under the hood:
- `manager.referrer.listReferrals(referrerId, query?)` should call the `Referral` list endpoint and inject the relationship filter for the referrer id
- this keeps the child-side list capabilities available, including pagination, sort, fields, nestedFields, search, and `.raw()`
- `manager.referral.getReferrer(referralId)` should first load the referral, read its FK to the referrer, and then load the referrer
- if the SDK already has a hydrated `Referral` entity in hand, a helper overload may resolve the parent in a single request using the FK already present on the entity

## Java Preview

```java
LiferayObjectManager manager = new LiferayObjectManager(
    SDKConfig.builder()
        .baseUrl("https://my-liferay.com")
        .siteId(12345)
        .httpClient(new OkHttpLiferayClient(authToken))
        .build()
);
```

This is a directional reference only. Java support is not part of the current phase scope.
