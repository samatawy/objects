---
title: Platform Compatibility
group: Reference
category: Common Tasks
---

# Platform Compatibility

`@samatawy/objects` is designed so its core runtime API works in both Node and browser environments.

The package does not depend on Node-only file I/O, schema loading, or binary inspection helpers.

## Compatibility Matrix

| Feature | Browser | Node | Notes |
| --- | --- | --- | --- |
| `StateStore` | Yes | Yes | Pure TypeScript runtime logic. |
| `TypeCache` and `ObjectCache` | Yes | Yes | Uses standard JavaScript collections and timers. |
| `TypeStore`, `ObjectStore`, `CachedObjectStore` | Yes | Yes | Works anywhere your store implementation works. |
| `InMemoryTypeStore` | Yes | Yes | Pure in-process implementation. |

## Notes

- `TypeCache` uses `setTimeout(...)` for TTL expiration, so cache eviction follows the host runtime's timer behavior.
- `ObjectStore` and `CachedObjectStore` are portable, but any concrete store you register may still depend on browser-only or Node-only APIs.
- `ObjectStore.global`, `ObjectCache.global`, and `CachedObjectStore.global` are process-wide or runtime-wide singletons. In SSR or test environments, explicit instances are often easier to reason about.

## Practical Guidance

Use the main package import for both browser and Node code:

```ts
import { CachedObjectStore, InMemoryTypeStore, StateStore } from '@samatawy/objects';
```

If you need validation, schema loading, or file-based helpers, compose this package with another package such as `@samatawy/checks` instead of expecting those features here.