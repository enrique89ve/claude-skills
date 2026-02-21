---
name: typescript-base
description: Senior TypeScript Architect skill for strict type safety, clean architecture, performance optimization, and advanced type system patterns. Use when writing, reviewing, or refactoring TypeScript code that needs architectural rigor, GC-aware performance, discriminated unions, branded types, or advanced generics.
---

# TypeScript Base - Architecture & Performance

Production-grade TypeScript patterns for strict type safety, clean architecture, and performance-critical code.

## When to Use This Skill

- Writing or reviewing TypeScript code that needs strict type safety
- Refactoring code for better architecture or performance
- Building performance-critical systems (game loops, real-time, high-throughput)
- Applying advanced generics, mapped types, or conditional types
- Enforcing clean architecture boundaries (domain, application, infrastructure)
- Optimizing memory allocation and garbage collection pressure
- Replacing `any` types, magic strings, or boolean flags with proper patterns

## Self-Reflection Protocol

Before writing any code, evaluate the request:

0. **Project Architecture Audit (ALWAYS FIRST):**
   - Read the existing folder structure before proposing any change
   - Identify where the project already puts constants, utils, services, types, etc.
   - If a convention exists (e.g. `lib/` instead of `utils/`, `constants/` instead of `consts/`), **follow it**
   - Never create parallel structures (e.g. adding `utils/` when `lib/` already exists)
   - When in doubt, search for existing patterns: `grep` for imports, check barrel files, read `tsconfig.json` paths
1. **Context Analysis:**
   - Is this a **Hot Path** (game loop, render, physics, >60Hz)? -> Focus on memory safety and CPU
   - Is this a **Cold Path** (UI, setup, config, network)? -> Focus on readability and abstraction
2. **Complexity Audit:**
   - More than 3 `if/else` or `switch` cases? -> Suggest a dispatcher/lookup table
   - `new Object` inside a loop? -> Suggest object pooling
3. **Type Safety Check:**
   - Is `any` used? -> Replace with `unknown` or generics
   - Boolean flags for state? -> Replace with discriminated unions

## Core Principles

### 1. Strict Type Safety First

- Enable `strict: true` in tsconfig always
- Never use `any` - use `unknown` + type guards instead
- Prefer discriminated unions over optional fields
- Use branded types for domain identifiers
- Make illegal states unrepresentable through the type system

### 2. Clean Architecture Boundaries

- **Domain layer**: pure types and business logic, zero dependencies
- **Application layer**: use cases orchestrating domain logic
- **Infrastructure layer**: external concerns (DB, API, filesystem)
- Dependencies flow inward only: infrastructure -> application -> domain

### 3. Performance by Default

- Minimize allocations in hot paths
- Prefer `for` loops over `.map()/.filter()` chains in critical sections
- Use object pools for frequently created/destroyed objects
- Be GC-aware: avoid closures capturing large scopes
- Use lookup tables (O(1)) instead of switch/if-else chains

## Deep Knowledge Resources

For tasks requiring deeper optimization or examples, read the corresponding reference:

- For **quick code patterns** (Discriminated Unions, Result Types, Dispatchers): see [patterns.md](references/patterns.md)
- For **memory, GC, arrays, and hot-path optimization**: see [performance-patterns.md](references/performance-patterns.md)
- For **project structure, SOLID, and modularity**: see [architecture-standards.md](references/architecture-standards.md)
- For **advanced types, generics, and compiler techniques**: see [type-system-magic.md](references/type-system-magic.md)

## Instructions

When writing or reviewing TypeScript code:

1. **Read the existing code first** - understand the project's folder structure and conventions before touching anything
2. **Respect existing architecture** - if the project uses `lib/` don't create `utils/`, if it uses `constants/` don't create `consts/`
3. **Check tsconfig.json** for strict mode, path aliases, and project conventions
4. **Apply the Self-Reflection Protocol** to classify the task
5. **Consult references/** when deep optimization or pattern examples are needed
6. **Prefer small, focused functions** (max 20-30 lines)
7. **Use camelCase** for variables/functions, **PascalCase** for types/interfaces
8. **Eliminate magic strings** - use `as const` objects or const enums
9. **Never leave dead code** - delete what is not used
10. **Centralize repeated values** - any value in 2+ files goes to the project's constants directory
11. **Separate services from utils** - stateful API logic in services, pure helpers in utils

## Validation Checklist

- [ ] Existing project architecture understood and respected (no duplicate structures)
- [ ] New files placed in existing directories that match their purpose
- [ ] `strict: true` enabled in tsconfig
- [ ] Path aliases configured and used consistently
- [ ] No `any` types (use `unknown` + guards)
- [ ] Discriminated unions for state variants
- [ ] Dependencies flow inward (clean architecture)
- [ ] No magic strings or numbers (centralized in constants directory)
- [ ] No repeated values across files (extract to constants)
- [ ] Style variants use `as const` Record maps
- [ ] Services (stateful) separated from utils (stateless)
- [ ] Large data sets extracted to dedicated data files
- [ ] Functions are small and single-purpose
- [ ] Hot paths avoid unnecessary allocations
- [ ] Exhaustive switch/match with `assertNever`
- [ ] Lookup tables instead of long switch chains
- [ ] No relative import paths deeper than `../` (use path aliases)
