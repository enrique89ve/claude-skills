# Performance Patterns (Hot Path Focus)

Use these patterns when code runs in tight loops (game loop, render loop, physics, real-time processing).

## 1. Memory Management & GC

Creating objects inside a loop causes Garbage Collection pauses (frame hiccups, latency spikes).

### Bad: Allocating Every Frame

```typescript
// Runs 60 times per second - creates a NEW object every frame
function update(): DamageResult {
	const damage = { raw: 10, final: 5 };
	return damage;
}
```

### Good: Object Pooling / Reusing

```typescript
// Allocated ONCE at startup
const damageResult = { raw: 0, final: 0 };

function update(): DamageResult {
	damageResult.raw = 10;
	damageResult.final = 5;
	return damageResult;
}
```

### Generic Object Pool

```typescript
class ObjectPool<T> {
	private pool: T[] = [];
	private factory: () => T;
	private reset: (obj: T) => void;

	constructor(factory: () => T, reset: (obj: T) => void, initialSize: number) {
		this.factory = factory;
		this.reset = reset;
		for (let i = 0; i < initialSize; i++) {
			this.pool.push(factory());
		}
	}

	acquire(): T {
		return this.pool.pop() ?? this.factory();
	}

	release(obj: T): void {
		this.reset(obj);
		this.pool.push(obj);
	}
}

// Usage
const vectorPool = new ObjectPool(
	() => ({ x: 0, y: 0 }),
	(v) => { v.x = 0; v.y = 0; },
	100
);

function update(): void {
	const pos = vectorPool.acquire();
	pos.x = 10;
	pos.y = 20;
	// ... use pos ...
	vectorPool.release(pos);
}
```

## 2. TypedArrays Over Standard Arrays

For numeric data (HP, positions, physics), standard arrays `[]` are slow (hash maps internally). Use TypedArrays for contiguous memory.

| Type | Use Case |
|------|----------|
| `Int32Array` | HP, enum IDs, flags, counters |
| `Float32Array` | Positions, physics, percentages |
| `Uint8Array` | Byte data, binary flags |
| `Float64Array` | High-precision calculations |

```typescript
// Bad: standard array (hash map, GC pressure)
const positions: number[] = new Array(1000).fill(0);

// Good: TypedArray (contiguous memory, no GC)
const positionsX = new Float32Array(1000);
const positionsY = new Float32Array(1000);

// Struct of Arrays (SoA) is faster than Array of Structs (AoS)
// because of CPU cache locality
function updatePositions(count: number, dt: number): void {
	for (let i = 0; i < count; i++) {
		positionsX[i] += velocitiesX[i] * dt;
		positionsY[i] += velocitiesY[i] * dt;
	}
}
```

## 3. Lookup Tables (O(1) Access)

Never use `switch` or `if/else` chains for data-driven lookups. Use a `Record` or `Map`.

```typescript
// Bad: O(n) linear search
function getItemDamage(itemId: string): number {
	switch (itemId) {
		case "sword": return 10;
		case "axe": return 15;
		case "bow": return 8;
		default: return 0;
	}
}

// Good: O(1) lookup
const ITEM_DAMAGE = {
	sword: 10,
	axe: 15,
	bow: 8,
} as const;

type ItemId = keyof typeof ITEM_DAMAGE;

function getItemDamage(itemId: ItemId): number {
	return ITEM_DAMAGE[itemId];
}
```

## 4. Loop Optimization

```typescript
// Bad: method calls + temporary arrays in hot path
function processEntities(entities: Entity[]): number[] {
	return entities
		.filter(e => e.active)
		.map(e => e.health * e.modifier)
		.filter(h => h > 0);
}

// Good: single pass, no allocations
function processEntities(entities: Entity[], output: number[]): number {
	let count = 0;
	for (let i = 0; i < entities.length; i++) {
		const e = entities[i];
		if (!e.active) continue;
		const health = e.health * e.modifier;
		if (health <= 0) continue;
		output[count++] = health;
	}
	return count;
}
```

## 5. Avoid Closures in Hot Paths

Closures capture their surrounding scope, which prevents GC from collecting those variables.

```typescript
// Bad: closure captures entire scope every frame
function createUpdater(world: World) {
	return function update() {
		// world reference is held even if only one property is needed
		world.entities.forEach(e => e.tick());
	};
}

// Good: extract only what you need
function createUpdater(entities: Entity[]) {
	return function update() {
		for (let i = 0; i < entities.length; i++) {
			entities[i].tick();
		}
	};
}
```

## 6. String Operations

```typescript
// Bad: string concatenation in loops (creates new strings each time)
let result = "";
for (const item of items) {
	result += item.name + ", ";
}

// Good: array join (single allocation)
const result = items.map(i => i.name).join(", ");

// For hot paths: pre-allocated buffer
const buffer: string[] = [];
for (let i = 0; i < items.length; i++) {
	buffer[i] = items[i].name;
}
const result = buffer.join(", ");
```

## 7. When to Optimize

| Path | Priority | Approach |
|------|----------|----------|
| Game loop / render | Critical | Zero allocations, TypedArrays, object pools |
| Event handlers (60Hz+) | High | Minimize allocations, reuse objects |
| API responses | Medium | Readability first, profile if slow |
| Config / setup | Low | Clean code, no optimization needed |
