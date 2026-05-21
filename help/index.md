---
title: Documentation
---

# Documentation

`@samatawy/objects` provides TypeScript object-state, cache, and typed store utilities for small application runtime layers.

The package is intentionally narrower than `@samatawy/checks`. It focuses on runtime state and object orchestration rather than validation, schema handling, or localized result catalogs.

The generated docs site is organized into four top-level sections:

- [How-To](how-to/index.md) for task-oriented usage guides
- [Examples](examples/index.md) for end-to-end patterns and testing flows
- [Reference](reference/index.md) for the cache/store/state API surface

## Package Overview

The public API is exported from [src/index.ts](../src/index.ts) and includes:

- `StateStore` for keyed state, derived values, and item-level subscriptions
- `TypeCache` and `ObjectCache` for in-memory typed caching
- `TypeStore`, `QueryableTypeStore`, `ObjectStore`, and `CachedObjectStore` for per-type CRUD orchestration
- `InMemoryTypeStore` for tests, demos, and lightweight local adapters
- shared types such as `ListOptions`, `SortSpec`, `QueryParams`, `QueryExecutionOptions`, and `ItemEnvelope`

## Highlights

- lightweight in-process state graphs with dependency-based recomputation
- typed cache and store abstractions without adding a larger framework
- portable TypeScript runtime helpers that work in browser and Node environments
- reusable in-memory store infrastructure for tests and demos

## Recommended Reading Order

1. Start with the README for the package overview.
2. Use [How-To](how-to/index.md) for concrete state and object-caching recipes.
3. Use [Examples](examples/index.md) for end-to-end testing patterns.
4. Read [Reference](reference/index.md) when you need API details.
