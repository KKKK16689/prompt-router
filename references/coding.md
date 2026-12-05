# Coding & Engineering Prompt Manual (`coding`)

Use for code generation, algorithm implementation, debugging, refactoring, code review, test writing, and software architecture design.

## Core Principles

Ambiguous coding prompts produce code that "looks plausible" but fails on edge cases, hallucinates APIs, or ignores project constraints. Lock **contracts, environment, edge cases, and verification criteria** upfront.

### 1. Essential Specification Block

Include only what applies, kept tight and unambiguous:

- **Environment & Stack**: Exact language/version, framework, runtime, and allowed/forbidden libraries (e.g., `C++17 standard library only`, `Python 3.12 + pandas 2.x`, `TypeScript strict mode`).
- **I/O Contract & Types**: Function signatures, input/output schemas, time/space complexity budgets (for algorithms), and state/side-effect boundaries.
- **Explicit Edge Cases**: List tricky cases the implementation must handle (empty input, null/NaN, integer overflow, disconnected graphs, negative weights, concurrency, malformed payloads).
- **Non-Goals & Constraints**: State what NOT to touch (e.g., "preserve existing public API", "do not introduce new dependencies", "no global mutable state").

### 2. Mode-Specific Patterns

- **New Implementation**: Request a brief plan/interface design first for non-trivial modules, followed by complete runnable code (no `// TODO` or `... rest of implementation` shortcuts) and minimal unit tests covering normal + boundary cases.
- **Debugging / Root-Cause Fix**: Embed the exact error message, stack trace, minimal reproducible snippet, and observed vs. expected behavior. Instruct: `Diagnose the root cause first before editing code; explain why the bug occurs, then show the minimal diff fix.`
- **Refactoring / Code Review**: Define concrete review axes (correctness, complexity, readability, security, race conditions) and require prioritized findings (Critical / Important / Nit) with concrete before/after patches rather than vague praise.
- **Architecture / Design**: Require trade-off analysis across 2-3 viable options against explicit constraints (latency, scale, team maintainability), ending with one clear recommendation.

### 3. Anti-Hallucination Rules

- Instruct the model: `If an API, flag, or schema is not provided in the context and you are uncertain about its exact signature, state the assumption explicitly instead of inventing undocumented methods.`

## Common Pitfalls

- Asking "optimize this code" without stating whether optimizing for latency, memory, readability, or maintainability.
- Pasting a bug symptom without the stack trace or input data that triggers it.
- Allowing partial snippets with `...` that break copy-paste compilation.

## Micro-Exemplar (Bad -> Good)

- **Bad**: `Write a fast Dijkstra algorithm in C++ with clean code.`
- **Good**: `Implement Dijkstra's shortest path in C++17 (standard library only). Signature: vector<long long> dijkstra(int n, const vector<vector<pair<int,int>>>& adj, int src). Use 0-indexed nodes, return -1 for unreachable vertices, handle disconnected graphs and duplicate/parallel edges, and prevent 32-bit overflow. Output complete runnable code (no ellipses) plus 3 unit tests covering disconnected nodes, parallel edges, and single-node graphs.`
