---
name: perfect-testing
description: Write or review behavioral tests when implementing features, fixing bugs, refactoring, or assessing regression coverage. Identify plausible failures that existing tests would miss.
---

# Perfect Testing

- Start with a business rule and a plausible way it could break. Assert the observable result, including any state that must remain unchanged.
- Exercise the real use case. Substitute only external boundaries and keep business decisions out of test doubles. Use the real adapter when its behavior matters.
- Choose inputs that expose mistakes. Try identical IDs under different owners, repeated updates with different amounts, or both states of a meaningful flag where relevant.
- For interchangeable providers, check the shared contract and each provider's distinct behavior. For asynchronous work, consider timeouts, retries, interrupted work and out-of-order completion.
- Keep focused tests alongside the feature. Reserve cross-feature tests for workflows that depend on multiple features working together.
- Verify that important tests fail for the intended reason. Reproduce the bug before fixing it, or temporarily break the rule in a disposable copy. Confirm the tests pass on the correct implementation.
