# API Gateway (apps/gateway)

Lightweight, config-driven API Gateway built with Hono (TypeScript, ESM).  
This gateway is designed as a reusable, modular proxy that forwards requests to downstream services while handling auth, tenant extraction, rate-limiting and module routing.

## Highlights
- Hono-based TypeScript app (ESM)
- Config-driven: all downstream targets and toggles come from environment variables
- Modular middleware: JWT auth (toggleable), tenant extraction, module mapping, rate limiting
- Generic proxy helper that streams responses and injects identity headers
- Health endpoint and sensible defaults for dev

## Quick start (dev)
1. Copy `.env.example` -> `.env` and set required variables (see "Config" below).
2. Install dependencies:
```bash
npm install
```
3. Run in dev:
```bash
npm run dev
```

Build and start:
```bash
npm run build
npm start
```

## Config (required env vars)
- PORT — port to bind (default: 3000)
- AUTH_ENABLED — `true|false` (when `false`, JWT middleware is no-op)
- AUTH_SERVICE_URL, ECOMMERCE_SERVICE_URL, HEALTHCARE_SERVICE_URL, SUPPLY_CHAIN_SERVICE_URL, ANALYTICS_SERVICE_URL, ADMIN_CONSOLE_SERVICE_URL — downstream base URLs
- JWT_SECRET — required when `AUTH_ENABLED=true`

Create a `.env` locally from `.env.example`. The app reads env via `dotenv` at startup and fails fast if required vars are missing.

## Routes / Proxy mapping
- `/api/auth/*` -> AUTH_SERVICE_URL
- `/api/ecommerce/*` -> ECOMMERCE_SERVICE_URL
- `/api/healthcare/*` -> HEALTHCARE_SERVICE_URL
- `/api/supply-chain/*` -> SUPPLY_CHAIN_SERVICE_URL
- `/api/analytics/*` -> ANALYTICS_SERVICE_URL
- `/api/admin/*` -> ADMIN_CONSOLE_SERVICE_URL
- `/health` -> returns `{ status: 'ok', service: 'gateway' }`

All proxy routes use `app.all(...)` and forward method, headers and body. The proxy injects identity headers: `x-user-id`, `x-org-id`, `x-tenant-id`, and `x-forwarded-by: gateway` (unless the route is `/health`).

## Middleware (global ordering)
1. CORS (dev-friendly)
2. Request ID / correlation
3. Logger
4. Rate limiter (IP-based, default 100 req/min)
5. JWT auth (skippable for `/api/auth/*` and disabled when `AUTH_ENABLED=false`)
6. Tenant extraction (`x-tenant-id` required)
7. Module access mapping (path -> logical module)

## Types (examples)
JwtPayload:
```typescript
export interface JwtPayload {
  userId: string;
  orgId: string;
  role: string;
  iat?: number;
  exp?: number;
  [k: string]: unknown;
}
```

The Hono Context will be augmented to type `c.get('user')` and `c.get('tenantId')`.

## Observability & resilience (v1)
- Structured logs with requestId, tenantId, userId, module, status and latency are recommended.
- Proxy uses a configurable upstream timeout. Retries/circuit-breakers are targets for v2.

## Security notes
- Never echo internal service URLs in responses or logs. Log only service identifiers.
- Respect `AUTH_ENABLED` toggle: when disabled, JWT middleware becomes a minimal no-op.

## Dependencies (suggested)
- hono
- @hono/node-server
- hono-rate-limiter
- dotenv
- jsonwebtoken

Dev:
- tsx
- typescript
- @types/jsonwebtoken

## TODOs (from plan)
- Scaffold `src/*` files: `index.ts`, `proxy.ts`, `middleware/*` (jwt, tenant, module-access, rate-limit) and `types.ts`.
- Implement JWT verification, tenant validation hook, module access checks and Redis-backed caching/quota in v2.
- Add linting, type-check CI and structured logging integration.

## Contributing
Follow the plan in `.cursor/plans/gateway-plan_5f0f5a82.plan.md`. Keep changes small and add tests for middleware behavior when possible.

## License
MIT

