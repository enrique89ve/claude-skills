# Advanced Type System Patterns

Deep TypeScript type system techniques for maximum compile-time safety.

## 1. Const Assertions

Prevent type widening (literal types becoming `string` or `number`).

```typescript
// Without as const: type is { loc: string }
const config = { loc: "US" };

// With as const: type is { readonly loc: "US" }
const config = { loc: "US" } as const;

// Derive union types from const objects
const PERMISSIONS = {
	read: "read",
	write: "write",
	admin: "admin",
} as const;

type Permission = typeof PERMISSIONS[keyof typeof PERMISSIONS];
// Type: "read" | "write" | "admin"
```

## 2. Branded / Nominal Types

TypeScript uses structural typing. Use brands to make types nominally distinct.

```typescript
type PlayerId = string & { readonly __brand: unique symbol };
type MechaId = string & { readonly __brand: unique symbol };

function createPlayerId(raw: string): PlayerId {
	return raw as PlayerId;
}

function createMechaId(raw: string): MechaId {
	return raw as MechaId;
}

// Compile error: Argument of type 'PlayerId' is not assignable to 'MechaId'
function getMecha(id: MechaId): Mecha { /* ... */ }
const playerId = createPlayerId("p1");
getMecha(playerId); // Error!
```

## 3. Mapped Types

Transform existing types into new shapes.

```typescript
// Make all properties optional
type Partial<T> = { [K in keyof T]?: T[K] };

// Make all properties readonly
type Readonly<T> = { readonly [K in keyof T]: T[K] };

// Pick subset of properties
type Pick<T, K extends keyof T> = { [P in K]: T[P] };

// Custom: make specific fields required
type RequireFields<T, K extends keyof T> = T & Required<Pick<T, K>>;

// Custom: make all properties nullable
type Nullable<T> = { [K in keyof T]: T[K] | null };

// Usage
interface UserForm {
	name?: string;
	email?: string;
	age?: number;
}

type ValidatedUserForm = RequireFields<UserForm, "name" | "email">;
// { name: string; email: string; age?: number }
```

## 4. Conditional Types

Types that depend on conditions, like ternary for types.

```typescript
// Extract return type of async functions
type UnwrapPromise<T> = T extends Promise<infer U> ? U : T;

type A = UnwrapPromise<Promise<string>>; // string
type B = UnwrapPromise<number>; // number

// Extract array element type
type ElementOf<T> = T extends (infer E)[] ? E : never;

type C = ElementOf<string[]>; // string
type D = ElementOf<number>; // never

// Conditional based on property existence
type HasId<T> = T extends { id: infer I } ? I : never;

type UserId = HasId<{ id: string; name: string }>; // string
type NoId = HasId<{ name: string }>; // never
```

## 5. Template Literal Types

Build string types with patterns.

```typescript
type EventName = "click" | "focus" | "blur";
type HandlerName = `on${Capitalize<EventName>}`;
// Type: "onClick" | "onFocus" | "onBlur"

// API route types
type HttpMethod = "GET" | "POST" | "PUT" | "DELETE";
type ApiVersion = "v1" | "v2";
type Resource = "users" | "orders" | "products";

type ApiEndpoint = `/${ApiVersion}/${Resource}`;
// Type: "/v1/users" | "/v1/orders" | "/v1/products" | "/v2/users" | ...

// CSS unit types
type CssUnit = "px" | "rem" | "em" | "%";
type CssValue = `${number}${CssUnit}`;

function setWidth(value: CssValue): void { /* ... */ }
setWidth("100px"); // OK
setWidth("2rem"); // OK
setWidth("100"); // Error!
```

## 6. Discriminated Union Utilities

```typescript
// Extract a specific variant from a union
type Extract<T, U> = T extends U ? T : never;

type State =
	| { kind: "idle" }
	| { kind: "loading" }
	| { kind: "success"; data: string }
	| { kind: "error"; error: Error };

type SuccessState = Extract<State, { kind: "success" }>;
// { kind: "success"; data: string }

// Create a type-safe event map
type EventMap = {
	userCreated: { userId: string; name: string };
	orderPlaced: { orderId: string; total: number };
	paymentFailed: { orderId: string; reason: string };
};

type EventHandler<K extends keyof EventMap> = (payload: EventMap[K]) => void;

function on<K extends keyof EventMap>(event: K, handler: EventHandler<K>): void {
	// ...
}

// Fully typed: payload is { userId: string; name: string }
on("userCreated", (payload) => {
	console.log(payload.userId);
});
```

## 7. Type Guards

Narrow types safely at runtime.

```typescript
// Custom type guard
function isString(value: unknown): value is string {
	return typeof value === "string";
}

// Discriminated union guard
function isSuccess(state: State): state is Extract<State, { kind: "success" }> {
	return state.kind === "success";
}

// Assertion function (throws if false)
function assertDefined<T>(value: T | null | undefined, name: string): asserts value is T {
	if (value === null || value === undefined) {
		throw new Error(`Expected ${name} to be defined`);
	}
}

// Usage
function process(input: unknown): string {
	assertDefined(input, "input");
	if (isString(input)) {
		return input.toUpperCase();
	}
	throw new Error("Expected string input");
}
```

## 8. satisfies Operator

Validate type compatibility without widening.

```typescript
// Without satisfies: loses literal types
const colors: Record<string, string> = {
	primary: "#ff0000",
	secondary: "#00ff00",
};
colors.primary; // string (widened)

// With satisfies: keeps literal types AND validates shape
const colors = {
	primary: "#ff0000",
	secondary: "#00ff00",
} satisfies Record<string, string>;
colors.primary; // "#ff0000" (literal)

// Combine with as const for maximum type safety
const CONFIG = {
	maxRetries: 3,
	timeout: 5000,
	baseUrl: "https://api.example.com",
} as const satisfies {
	maxRetries: number;
	timeout: number;
	baseUrl: string;
};

type ConfigKey = keyof typeof CONFIG;
// "maxRetries" | "timeout" | "baseUrl"
```

## 9. Generic Constraints

```typescript
// Constrain to objects with specific properties
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
	return obj[key];
}

// Constrain to objects with an id
function findById<T extends { id: string }>(items: T[], id: string): T | undefined {
	return items.find(item => item.id === id);
}

// Default generic type
function createState<T = Record<string, unknown>>(initial: T): { value: T } {
	return { value: initial };
}

// Multiple constraints with intersection
function merge<T extends object, U extends object>(a: T, b: U): T & U {
	return { ...a, ...b };
}
```
