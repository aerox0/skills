---
name: perfect-architecture
description: Design maintainable, modular and extensible applications. Apply when creating projects, adding features or integrations, refactoring code, or making architectural decisions.
---

# Perfect Architecture

- Organize code by business feature. Colocate related logic, adapters and storage operations.
- Group related files into feature directories as the project grows. Separate features when they have independent responsibilities or reasons to change.
- Keep business rules independent of frameworks, storage and external integrations.
- Pass dependencies explicitly.
- Identify likely points of variation and isolate them behind interchangeable contracts. Adding another implementation should require minimal changes to existing code.
- Keep shared behavior in one place. Adapters should contain only implementation-specific behavior.
- Keep implementation details private and expose clear public contracts.
- Prefer established libraries over handwritten utilities.
- Preserve atomic operations and efficient data access patterns.
- Prefer direct, readable code. Avoid unnecessary layers, pass-through wrappers and premature abstractions.
