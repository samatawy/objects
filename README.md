# @samatawy/objects

TypeScript object-state, cache, and typed store utilities.

## Typed Stores And Caching

The package includes a small typed runtime layer for applications that want validated objects to move through simple store and cache abstractions.

That layer includes:

- `TypeCache` and `ObjectCache` for in-memory caching
- `TypeStore` and `ObjectStore` for per-type CRUD orchestration
- `CachedObjectStore` for read-through and write-through caching
- `InMemoryTypeStore` for tests, demos, and other local in-process implementations

These helpers are intentionally lightweight. They are meant to sit next to your DTOs, validation rules, and object factories, not replace a full ORM or distributed cache.

## Documentation

The local docs source lives under `help/` and can be turned into the generated site under `docs/` with:

```bash
npm run docs
```

See [Object Caching](help/how-to/object-caching.md), [Cache API](help/reference/cache-api.md), and the [Examples](help/examples/index.md) section for the current patterns.

## Installation

```bash
npm install @samatawy/objects
```

## Quick Start

```ts
import { CachedObjectStore, InMemoryTypeStore, StateStore } from '@samatawy/objects';

class PersonDto {
    constructor(
        public readonly id: string,
        public readonly name: string,
    ) { }
}

const people = new InMemoryTypeStore<PersonDto>({
    keyOf(person) {
        return person.id;
    },
});

const store = new CachedObjectStore().registerTypeStore(PersonDto, people);
const state = new StateStore();

state.define<number>('count', { initialValue: 1 });
await store.create(PersonDto, new PersonDto('1', 'Ada'));
```

## Development

```bash
npm install
npm run lint
npm test
npm run build
```