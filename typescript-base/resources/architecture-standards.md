# Architecture & Clean Code Standards

Use these patterns for system design, project structure, UI architecture, and maintainable code.

## 1. Dependency Injection (Isolation Principle)

Modules should not depend on global hidden state. Pass dependencies explicitly.

```typescript
// Bad: hidden global dependency
class UserService {
	async getUser(id: string): Promise<User> {
		return await database.query(`SELECT * FROM users WHERE id = $1`, [id]);
	}
}

// Good: explicit dependency injection
class UserService {
	constructor(private readonly db: Database) {}

	async getUser(id: string): Promise<User> {
		return await this.db.query(`SELECT * FROM users WHERE id = $1`, [id]);
	}
}

// Usage - easy to test, easy to swap implementations
const userService = new UserService(postgresDb);
const testService = new UserService(mockDb);
```

## 2. Single Responsibility Principle

If a function handles multiple concerns, split it. Each function should do one thing.

```typescript
// Bad: one function does everything
async function resolveTurn(attacker: Unit, defender: Unit): Promise<void> {
	const damage = attacker.power - defender.armor;
	defender.hp -= damage;
	document.getElementById("hp-bar")!.style.width = `${defender.hp}%`;
	await fetch("/api/sync", { method: "POST", body: JSON.stringify({ damage }) });
}

// Good: separated concerns
function calculateDamage(attacker: Unit, defender: Unit): number {
	return Math.max(0, attacker.power - defender.armor);
}

function applyDamage(target: Unit, damage: number): Unit {
	return { ...target, hp: target.hp - damage };
}

function updateHealthBar(element: HTMLElement, hpPercent: number): void {
	element.style.width = `${hpPercent}%`;
}

async function syncDamage(damage: number): Promise<void> {
	await fetch("/api/sync", { method: "POST", body: JSON.stringify({ damage }) });
}
```

## 3. Unidirectional Data Flow

Data flows in one direction: **Input -> Action -> Pure Handler -> New State**. Side effects happen separately, after the state transformation.

### Bad: mutation + side effects mixed

```typescript
function takeDamage(player: Player, amount: number) {
	player.hp -= amount;  // Mutation
	updateUI();           // Side effect
	playSound("hit");     // Side effect
	sendToServer(player); // Side effect
}
```

### Good: pure transformation + orchestrator

```typescript
// Pure function: calculates new state, no side effects
function applyDamage(player: Player, amount: number): Player {
	return { ...player, hp: Math.max(0, player.hp - amount) };
}

// Orchestrator: handles side effects separately
function handleDamageAction(player: Player, amount: number): Player {
	const nextState = applyDamage(player, amount);
	render(nextState);
	playSound("hit");
	syncToServer(nextState);
	return nextState;
}
```

This pattern applies to any system: game engines, React/Svelte state, API handlers. The pure function is testable without mocks. The orchestrator is the only place that touches the outside world.

## 4. Discriminated Unions for State

Never use boolean flags for state management. Use explicit discriminated unions.

```typescript
// Bad: ambiguous combinations possible
interface AppState {
	isLoading: boolean;
	error: string | null;
	data: User[] | null;
}

// Good: impossible to have invalid state
type AppState =
	| { kind: "idle" }
	| { kind: "loading" }
	| { kind: "error"; message: string }
	| { kind: "success"; data: User[] };

function renderState(state: AppState): string {
	switch (state.kind) {
		case "idle": return "Ready";
		case "loading": return "Loading...";
		case "error": return `Error: ${state.message}`;
		case "success": return `${state.data.length} users found`;
	}
}
```

## 5. Clean Architecture Layers

```
infrastructure/  ->  application/  ->  domain/
(DB, API, FS)       (use cases)       (pure logic & types)
```

Dependencies flow **inward only**. Domain never imports from application or infrastructure.

### Domain Layer (Pure)

```typescript
// domain/types.ts - No imports from other layers
type UserId = string & { readonly __brand: unique symbol };

interface User {
	id: UserId;
	name: string;
	email: string;
}

// domain/validation.ts - Pure functions only
function validateEmail(email: string): boolean {
	return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
}
```

### Application Layer (Orchestration)

```typescript
// application/createUser.ts
interface UserRepository {
	save(user: User): Promise<void>;
	findByEmail(email: string): Promise<User | null>;
}

async function createUser(
	repo: UserRepository,
	name: string,
	email: string,
): Promise<Result<User, CreateUserError>> {
	if (!validateEmail(email)) {
		return err(new CreateUserError("Invalid email"));
	}

	const existing = await repo.findByEmail(email);
	if (existing) {
		return err(new CreateUserError("Email already in use"));
	}

	const user: User = { id: createUserId(), name, email };
	await repo.save(user);
	return ok(user);
}
```

### Infrastructure Layer (External)

```typescript
// infrastructure/postgresUserRepository.ts
class PostgresUserRepository implements UserRepository {
	constructor(private readonly pool: Pool) {}

	async save(user: User): Promise<void> {
		await this.pool.query(
			"INSERT INTO users (id, name, email) VALUES ($1, $2, $3)",
			[user.id, user.name, user.email],
		);
	}

	async findByEmail(email: string): Promise<User | null> {
		const result = await this.pool.query(
			"SELECT * FROM users WHERE email = $1",
			[email],
		);
		return result.rows[0] ?? null;
	}
}
```

## 6. Const Assertions for Configuration

```typescript
// Bad: type widened to string
const ROUTES = {
	home: "/",
	profile: "/profile",
	settings: "/settings",
};

// Good: literal types preserved
const ROUTES = {
	home: "/",
	profile: "/profile",
	settings: "/settings",
} as const;

type Route = typeof ROUTES[keyof typeof ROUTES];
// Type: "/" | "/profile" | "/settings"
```

## 7. Error Handling Strategy

```typescript
// Define domain-specific errors
class DomainError extends Error {
	constructor(
		message: string,
		public readonly code: string,
	) {
		super(message);
		this.name = "DomainError";
	}
}

// Use Result types at boundaries
type Result<T, E = DomainError> =
	| { ok: true; value: T }
	| { ok: false; error: E };

// Only throw for truly exceptional (programmer error) cases
// Use Result for expected failures (validation, not found, etc.)
```

## 8. Module Organization Rules

- One exported concept per file (class, type, or function group)
- Index files (`index.ts`) only for public API re-exports
- Colocate tests next to source files
- Group by feature, not by type (not `models/`, `services/`, `controllers/`)

```
features/
  users/
    types.ts
    createUser.ts
    createUser.test.ts
    userRepository.ts
  orders/
    types.ts
    placeOrder.ts
    placeOrder.test.ts
    orderRepository.ts
```

---

## 9. Respect Existing Architecture (CRITICAL)

**Before applying ANY pattern from this document, understand the project you are working in.**

The patterns here are recommendations for new projects or projects without clear conventions. If the project already has its own structure, **follow it** - do not create a parallel architecture.

### Discovery checklist (run before making structural changes)

1. **Read the folder structure** - What directories already exist? (`lib/`, `utils/`, `helpers/`, `shared/`, `common/`, `constants/`, `config/`)
2. **Check existing imports** - How do other files import shared code? Follow the same pattern
3. **Read tsconfig.json / jsconfig.json** - What path aliases are configured?
4. **Check barrel files** - Does the project use `index.ts` re-exports? Match the style
5. **Look for existing constants** - Where are URLs, IDs, and config values already stored?

### Naming adaptation table

| This skill says | Project already has | You MUST use |
|----------------|-------------------|--------------|
| `consts/` | `constants/` | `constants/` |
| `utils/` | `lib/` or `helpers/` | `lib/` or `helpers/` |
| `services/` | `api/` or `repositories/` | `api/` or `repositories/` |
| `data/` | `fixtures/` or `content/` | `fixtures/` or `content/` |
| `sections/` | `views/` or `features/` | `views/` or `features/` |

### The golden rule

> **Never create a directory that duplicates the purpose of an existing one.**
> If `lib/format.ts` exists, do NOT create `utils/format.ts`. Add your function to `lib/`.

---

## 10. Web Project Structure (Constants, Services, Utils)

Pattern inspired by production web projects. The key idea: **centralize values that repeat, separate concerns by responsibility**. Use this as a **reference for new projects** or when the existing project lacks clear conventions.

### Recommended folder structure for web projects

```
src/
  consts/          # Centralized constants (URLs, IDs, config values)
  data/            # Static data files (JSON, arrays of objects)
  services/        # Stateful API integrations (caching, auth, env vars)
  utils/           # Stateless helper functions (pure input -> output)
  components/      # Reusable UI building blocks
  sections/        # Page-level composition blocks
  layouts/         # Page wrappers (header, footer, meta)
  pages/           # Routes
  icons/           # SVG icon components (separate from UI components)
```

### 10.1 Constants Directory (`consts/`)

**Rule**: Any value used in more than one file MUST live in `consts/`. Group by domain, one file per domain.

```typescript
// consts/links.ts
export const LUGAR_MAPA = "https://maps.app.goo.gl/AWd5ohsAqWvzc7En7";
export const COMPRAR_ENTRADA = "https://tickets.example.com/event";
export const QUIERO_PATROCINAR = "mailto:sponsor@example.com";

// consts/dom-ids.ts
export const MOBILE_MENU_CONTENT_ID = "menuMobileContent";
export const HERO_SECTION_ID = "hero";
export const SPEAKERS_SECTION_ID = "speakers";

// consts/api.ts
export const API_BASE_URL = "https://api.example.com/v1";
export const CACHE_TTL_MS = 1000 * 60 * 5; // 5 minutes

// consts/navigation.ts
export const NAV_ITEMS = [
	{ label: "Speakers", href: `#${SPEAKERS_SECTION_ID}` },
	{ label: "Agenda", href: "#agenda" },
	{ label: "Workshops", href: "#workshops" },
] as const;
```

**Naming**: Use `SCREAMING_SNAKE_CASE` for all constants. Apply `as const` to preserve literal types.

### 10.2 Data Directory (`data/`)

Large datasets that would clutter components go here. Use JSON or TS files.

```typescript
// data/sponsors.json
[
	{
		"category": "Platinum",
		"companies": [
			{
				"name": "Acme Corp",
				"image": "/sponsors/acme.svg",
				"url": "https://acme.com"
			}
		]
	}
]

// data/agenda.ts - TS when you need type safety
import type { AgendaDay } from "@/types/agenda";

export const AGENDA: AgendaDay[] = [
	{
		day: "Day 1",
		date: "March 14, 2026",
		items: [
			{ type: "break", time: "08:45", topic: "Welcome Coffee" },
			{ type: "talk", time: "09:40", topic: "Modern JS", speaker: "Ada" },
		],
	},
];
```

**Rule**: Data in `data/` is consumed read-only. If it changes at runtime, it belongs in `services/`.

### 10.3 Services vs Utils (Clear Separation)

| Aspect | `services/` | `utils/` |
|--------|-------------|----------|
| State | Has state (cache, env vars) | Stateless |
| Side effects | API calls, DB queries | None (pure functions) |
| Dependencies | External APIs, env config | Only its parameters |
| Testing | Needs mocks | Simple input/output tests |

```typescript
// services/ticketService.ts - HAS state, HAS side effects
const API_KEY = import.meta.env.TICKET_API_KEY;
let cachedTickets: number | null = null;
let lastFetchTime = 0;

export async function getAvailableTickets(): Promise<number | null> {
	if (!API_KEY) return null;

	const now = Date.now();
	if (cachedTickets !== null && now - lastFetchTime < CACHE_TTL_MS) {
		return cachedTickets;
	}

	try {
		const response = await fetch(`${API_BASE_URL}/events`, {
			headers: { Authorization: `Basic ${btoa(`${API_KEY}:`)}` },
		});
		const data = await response.json();
		cachedTickets = data.available;
		lastFetchTime = now;
		return cachedTickets;
	} catch (error) {
		console.error("Error fetching tickets:", error);
		return cachedTickets; // graceful degradation
	}
}

// utils/formatDate.ts - NO state, NO side effects
export function formatDate(date: Date, locale = "es-ES"): string {
	return new Intl.DateTimeFormat(locale, {
		day: "numeric",
		month: "long",
		year: "numeric",
	}).format(date);
}

// utils/checkTwitchOnline.ts - stateless helper
export async function checkIsChannelOnline(channel: string): Promise<boolean> {
	try {
		const res = await fetch(`${API_BASE_URL}/uptime/${channel}`);
		if (!res.ok) return false;
		const data = await res.json();
		return data.online;
	} catch {
		return false;
	}
}
```

### 10.4 Variant Maps (Replace CSS/Style Magic Strings)

Centralize style variants in `as const` Records instead of scattering class strings.

```typescript
// consts/styles.ts
export const BUTTON_STYLES = {
	white: "text-black bg-white border-white hover:bg-black hover:text-white",
	black: "text-white bg-black border-black hover:bg-white hover:text-black",
	yellow: "text-black bg-yellow-400 border-yellow-400 hover:bg-white",
	transparent: "text-white bg-transparent border-white hover:bg-white hover:text-black",
} as const satisfies Record<string, string>;

export type ButtonVariant = keyof typeof BUTTON_STYLES;

// Component usage
function getButtonClass(variant: ButtonVariant): string {
	return BUTTON_STYLES[variant];
}
```

### 10.5 Path Aliases (Always Configure)

Always set up `@/*` aliases to avoid relative path hell.

```json
// tsconfig.json
{
	"compilerOptions": {
		"baseUrl": ".",
		"paths": {
			"@/*": ["src/*"]
		}
	}
}
```

```typescript
// Bad: fragile relative imports
import { ROUTES } from "../../../consts/links";
import { formatDate } from "../../utils/formatDate";

// Good: absolute with alias
import { ROUTES } from "@/consts/links";
import { formatDate } from "@/utils/formatDate";
```

### 10.6 Sections vs Components (Page Composition)

For web projects, separate **page-level sections** from **reusable components**.

```typescript
// sections/ = page-level blocks (used once per page)
// Compose the full page from sections:
// pages/index.astro
<Layout>
	<HeroSection />
	<SpeakersSection />
	<AgendaSection />
	<SponsorsSection />
	<VenueSection />
</Layout>

// components/ = reusable UI blocks (used in multiple sections)
// SpeakerCard, Button, Badge, Modal, etc.
```

**Rule**: A section imports components and data. A component never imports a section.

### 10.7 Anti-Pattern Checklist

Detect and fix these on every project:

| Anti-Pattern | Fix |
|-------------|-----|
| Same URL in 3+ files | Move to `consts/links.ts` |
| Same DOM ID string in multiple files | Move to `consts/dom-ids.ts` |
| Hardcoded API base URL in fetch calls | Move to `consts/api.ts` |
| Inline style variant strings | Create a variant map with `as const` |
| Large data arrays inside components | Extract to `data/*.json` or `data/*.ts` |
| Fetch + cache + env logic in a util | Move to `services/` |
| `../../..` import paths | Configure `@/*` path alias |
| Colors/fonts repeated as raw values | Define in Tailwind config or `consts/` |
