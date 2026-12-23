---
name: perfect-architecture
description: Apply feature-first hexagonal architecture and explicit dependency injection when designing an application, adding a feature or integration, refactoring coupled modules, or reviewing dependency boundaries. Use for decisions about where business rules, adapters, storage operations, and background work belong. Follow the project's language and conventions.
---

# Perfect Architecture

- Use feature-first hexagonal architecture with explicit dependency injection.
- Organize by business capability across all layers. Colocate each feature's domain logic, use cases, and adapters.
- Split features when they have independent business rules, lifecycles, or reasons to change. Avoid catch-all modules.
- Depend on other features through their public contracts. Keep implementation details private.
- Keep domain logic pure and enforce dependency boundaries through compiler or import checks. Verify that local pure helpers compile while adapter imports and direct host I/O both fail in the actual project build.
- Keep vendor-specific formats in adapters.
- Prefer established validation and serialization tools over handwritten utility wrappers when available.
- Preserve atomic storage operations and efficient data access patterns.
- Prefer direct, readable code. Avoid pass-through wrappers and abstractions that add no meaningful behavior or clarity.
