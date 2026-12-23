---
name: perfect-architecture
description: Design maintainable, modular and extensible applications. Apply when creating projects, adding features or integrations, refactoring code, or making architectural decisions.
---

# Perfect Architecture

- Keep entrypoints thin. Group transport code, feature code and shared infrastructure separately, and wire dependencies at startup. Reuse business operations across entrypoints.
- Group features under a common parent, one directory per independent business capability. Colocate each feature's logic, adapters, storage, wiring and tests.
- Follow the language's native organizational conventions. Introduce separate packages, crates or workspace members when independent dependency boundaries, reuse or deployment justify them.
- Keep business rules independent of frameworks, storage and external integrations.
- Pass dependencies explicitly. Let each use case declare the smallest contract it needs so a substitute can implement it without casts or unrelated stubs.
- Identify likely points of variation and isolate them behind interchangeable contracts. Adding another implementation should require minimal changes to existing code.
- Keep shared behavior in one place. Adapters should contain only implementation-specific behavior. As integrations grow, separate independent providers so each can evolve in isolation.
- Keep implementation details private and expose clear public contracts.
- Prefer established libraries over handwritten utilities.
- Preserve atomic operations and efficient data access patterns.
- Prefer direct, readable code. Avoid unnecessary layers, pass-through wrappers and premature abstractions.
