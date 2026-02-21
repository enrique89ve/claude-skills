# TypeScript Base: Performance & Safety Patterns

This document serves as a reference manual for the `typescript-base` skill, containing practical examples of strict typing and performance-critical patterns.

## Discriminated Unions Over Boolean Flags

```typescript
// Bad: ambiguous state
interface State {
	isLoading: boolean;
	error: string | null;
	data: any;
}

// Good: each state is explicit
type State =
	| { kind: "idle" }
	| { kind: "loading" }
	| { kind: "success"; data: Data }
	| { kind: "error"; message: string };
```

## Branded Types for Domain Safety

```typescript
type UserId = string & { readonly __brand: unique symbol };
type OrderId = string & { readonly __brand: unique symbol };

function createUserId(raw: string): UserId {
	if (!raw.startsWith("usr_")) throw new Error("Invalid user ID");
	return raw as UserId;
}

// Compile error: cannot pass UserId where OrderId expected
function getOrder(id: OrderId): Order { /* ... */ }
```

## Result Type Over Exceptions

```typescript
type Result<T, E = Error> =
	| { ok: true; value: T }
	| { ok: false; error: E };

function ok<T>(value: T): Result<T, never> {
	return { ok: true, value };
}

function err<E>(error: E): Result<never, E> {
	return { ok: false, error };
}
```

## Exhaustive Pattern Matching

```typescript
function assertNever(value: never): never {
	throw new Error(`Unexpected value: ${value}`);
}

function handleState(state: State): string {
	switch (state.kind) {
		case "idle": return "Waiting...";
		case "loading": return "Loading...";
		case "success": return state.data;
		case "error": return state.message;
		default: return assertNever(state);
	}
}
```

## Dispatcher Pattern (Replace Switch Chains)

```typescript
// Bad: growing switch
switch (action) {
	case "attack": handleAttack(); break;
	case "defend": handleDefend(); break;
	// ... grows forever
}

// Good: O(1) lookup dispatcher
const ACTION_HANDLERS = {
	attack: handleAttack,
	defend: handleDefend,
} as const satisfies Record<string, () => void>;

type ActionType = keyof typeof ACTION_HANDLERS;

function dispatch(action: ActionType): void {
	ACTION_HANDLERS[action]();
}
```
