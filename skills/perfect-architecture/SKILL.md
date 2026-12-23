---
name: perfect-architecture
description: Design maintainable, modular and extensible applications. Apply when creating projects, adding features or integrations, refactoring code, or making architectural decisions.
---

# Perfect Architecture

- Separate application entrypoints, business features and shared infrastructure. Keep entrypoints thin and reuse business operations across them.
- Group business features under a common parent. Colocate each feature's business logic, adapters, storage and tests.
- Follow the language's native organizational conventions. Introduce separate packages, crates or workspace members when independent dependency boundaries, reuse or deployment justify them.
- Keep business rules independent of frameworks, storage and external integrations.
- Pass dependencies explicitly. Prefer narrow, purpose-specific contracts over exposing broad application or infrastructure dependencies.
- Identify likely points of variation and isolate them behind interchangeable contracts. Adding another implementation should require minimal changes to existing code.
- Keep shared behavior in one place. Adapters should contain only implementation-specific behavior.
- Keep implementation details private and expose clear public contracts.
- Prefer established libraries over handwritten utilities.
- Preserve atomic operations and efficient data access patterns.
- Prefer direct, readable code. Avoid unnecessary layers, pass-through wrappers and premature abstractions.
