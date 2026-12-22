---
name: perfect-architecture
description: Apply feature-first hexagonal architecture and explicit dependency injection when designing an application, adding a feature or integration, refactoring coupled modules, or reviewing dependency boundaries. Use for decisions about where business rules, adapters, storage operations, and background work belong. Follow the project's language and conventions.
---

# Perfect Architecture

Organize by business capability. Keep domain decisions independent of I/O, inject atomic storage operations, and translate vendor formats in adapters. Enforce dependency direction while allowing pure helpers.

## Keep changes local

- Trace one real operation from its entry point through the rules to its effects. Identify who owns the data, which changes must succeed together, and which details vary by provider or platform.
- Keep a feature's rules and public operations together. Reach other features through their public contracts. Respect existing ownership and transaction boundaries when working in an established codebase.
- Choose the smallest structure that makes those responsibilities clear. A function and a module can be enough. Add a registry or plugin lifecycle only when extensions need independent selection, registration, or loading.

## Make dependencies explicit

- Keep decisions testable with ordinary values. Supply time, randomness, configuration, and external services explicitly when they influence behavior. Keep network, database, framework, and device APIs outside pure rules.
- Define narrow contracts in the code that consumes them. Pass functions, traits, interfaces, or language-native services. Wire concrete implementations at the application, request, or worker entry point according to their lifetime.
- Translate external payloads and units at the edge. Route equivalent inputs through the same validation and use case. Adding another vendor should usually change its adapter and wiring while leaving shared rules intact.
- Keep transport handlers and worker loops focused on delivery. Give the use case ownership of the operation and let the adapter implement its storage guarantees.

## Protect correctness and cost

- Express invariants in the contract. For example, an atomic `insertIfAbsent` can protect against concurrent retries where separate `exists` and `insert` calls leave a race. Preserve the scope of identity, authorization, and deduplication.
- When a write must schedule an effect, use the project's durable delivery mechanism. Check what happens after a partial failure, during replay, or when workers overlap. Keep remote calls outside database locks where possible.
- Check what a common read or write costs before changing an adapter. A summary operation should let storage aggregate or maintain a result without forcing callers to load every record. Preserve efficient access paths across refactors. Weigh extra writes, storage, and consistency costs before maintaining derived state.

## Verify the boundaries

- Use the language's module visibility, build targets, compiler settings, or focused import rules to keep dependencies pointing inward. Check direct access to host I/O as well as imports. In TypeScript, a separate domain typecheck with only the required language libraries and ambient types can catch accidental global I/O.
- Exercise both directions of an architectural check. A forbidden adapter dependency should fail and a local pure helper should pass. Run the check through the project's normal tests or CI.
- Test observable behavior at the affected boundaries. Include failure and concurrency cases where relevant. Measure consequential performance trade-offs before claiming speedups.
- Keep edits within the requested scope. For reviews, identify the specific dependency or operation, its consequence, and the smallest useful correction.
