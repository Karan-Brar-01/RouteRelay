# RouteRelay

A peer-to-peer delivery marketplace connecting buyers with travellers who can collect items along an existing journey. The project uses Next.js Server Actions, Supabase authentication, PostgreSQL/PostGIS, and a QR delivery-verification flow.

**Repository name:** `EasyBuy`; application/package name: **RouteRelay**. Payments and escrow are **simulated database state and ledger entries**. There is no payment gateway, real fund custody, or PayPal integration. No live deployment URL is currently documented.

## Architecture

```mermaid
flowchart LR
    UI[Next.js buyer and traveller pages] --> Actions[Authenticated Server Actions]
    UI --> Auth[Supabase Auth]
    Actions --> DB[(PostgreSQL and PostGIS with RLS)]
    Actions --> Match[Corridor query and detour ranking]
    Match --> DB
    Match --> ORS[Optional OpenRouteService]
    Actions --> HMAC[Server-side HMAC token verification]
    HMAC --> RPC[Transactional release RPC]
    RPC --> DB
    DB --> Audit[Escrow events and simulated transactions]
```

- `src/app/actions`: request creation, travel routes, marketplace feed, matching, order details, analytics, and escrow actions.
- `src/lib/geo`: geographic conversion, Haversine estimates, and optional road routing.
- `src/lib/escrow`: legal-transition checks and HMAC token generation/verification.
- `src/components`: Leaflet maps, marketplace cards, order tracking, QR display/scanning, and analytics.
- `supabase/migrations`: schema, RLS policies, matching RPC, escrow transitions, challenges, and vehicle metadata.

The app uses **Next.js 16.3.3 / React 19**, TypeScript, Tailwind CSS, Leaflet, Supabase, `qrcode`, and `html5-qrcode`. Server Actions are the application interface; there is no separately implemented REST backend.

## Matching: two implemented paths

The [traveller matching action](src/app/actions/matching.ts) calls [`find_routes_in_corridor`](supabase/migrations/002_matching_corridor.sql):

1. PostGIS constructs an origin-to-destination line and uses geography-based `ST_DWithin` to check that both pickup and drop-off are inside a configurable corridor (default **5 km**).
2. It considers `scheduled`/`active` routes, computes an approximate extra distance with `ST_Distance`, and orders by extra distance, trust score, then departure time.
3. The action requests 25 candidates by default and refines only the first 15. Each candidate compares the baseline journey against origin → pickup → drop-off → destination.
4. It rejects detours above the traveller's `max_detour_meters`, calculates a suggested bounty, and sorts by deviation distance with trust score as a tie-breaker.

When `ORS_API_KEY` is absent, routing uses straight-line Haversine distances and an assumed speed. A configured ORS request that fails throws; the matching action skips that candidate. A SQL corridor is a straight-line approximation, not a road-network corridor. Cargo size and departure time are returned but are not fully enforced as matching eligibility constraints.

The visible [marketplace feed](src/app/actions/marketplace.ts) is a **different path**: it reads up to 40 open requests, evaluates detour against the viewer's earliest eligible route, and sorts by estimated minutes. It also builds combined-bounty cards. The dedicated `findMatchingTravelers` action has no discovered UI caller in this checkout; do not describe every marketplace result as coming through the PostGIS corridor RPC.

## Order and simulated escrow lifecycle

```mermaid
stateDiagram-v2
    [*] --> funded_escrow: Create request, then insert funded order
    draft --> funded_escrow: Buyer transition RPC
    funded_escrow --> claimed: Traveller claims
    claimed --> in_transit: Assigned traveller starts delivery
    in_transit --> released_to_traveler: Buyer verifies challenge through app
    released_to_traveler --> [*]
```

The diagram shows the implemented main flow. Additional statuses exist in TypeScript/enums, but are not a complete refund or dispute product.

[`transition_order_escrow`](supabase/migrations/004_escrow_handshake.sql) locks the order with `SELECT ... FOR UPDATE`, compares `p_expected_version`, checks the actor and transition, appends an escrow event, increments `version`, and mirrors request state within one database transaction. A stale version is rejected rather than silently overwriting another update.

The delivery flow issues a random nonce, order-bound **HMAC-SHA256** token, and an eight-digit fallback code. Tokens default to a **180-second** lifetime. Full-token signatures are checked with `timingSafeEqual` in the server action. Challenge registration invalidates prior unused challenges. The release RPC checks the buyer, version, status, expiry, and unused challenge; it consumes the challenge, completes the request/order, increments completed trips, records an event, and inserts a simulated credit transaction atomically.

Initial request creation is **not atomic across both inserts**: [`createDeliveryRequest`](src/app/actions/requests.ts) inserts a delivery request and then a funded order separately. An order failure can leave a saved request. “Funded” here does not mean any money was collected.

## Database model and access boundaries

- `profiles`: user identity, roles/trust metadata, and completed-trip count; profile creation is linked to Supabase Auth.
- `travel_routes`: origin/destination geography, departure, capacity, detour allowance, route status, and vehicle fields.
- `delivery_requests`: buyer, pickup/drop-off, item and bounty amounts, deadline, request status.
- `orders`: request/traveller/route relationships, escrow status, timestamps, optimistic version.
- `transactions`: simulated financial records; these are not evidence of settlement.
- `handshake_challenges`: nonce, derived code/hash, expiry, and consumption timestamp.
- `escrow_events`: transition records appended by the RPCs.

RLS policies exist on these tables, but **RLS presence is not proof of a complete security boundary**. Authenticated participants retain direct order-update privileges from migration 001. The general transition RPC allows buyer release from `in_transit` without a challenge; the app blocks that route, but the SQL function still permits it. Participants can read challenge metadata, including the stored verification hash. These paths prevent claiming that HMAC is unavoidable at the database boundary.

`escrow_events` revokes direct insert/update/delete from authenticated users and exposes participant-scoped reads. This makes the normal RPC path append-only for that role, not a tamper-proof ledger: elevated roles can alter records, and order deletion can cascade. Direct order writes also need not generate an audit event.

## Local setup

Use Node.js compatible with the locked Next.js release (Node 20.9+), npm, and a disposable Supabase environment with Auth and PostGIS. No cloud provisioning is needed for reviewing the source.

```bash
npm ci
cp .env.example .env.local
# Fill the configuration names below with your own development values.
npm run dev
```

Before using the workflows, apply the five SQL migrations to that development database **in numerical order, as separate migrations**. Migration 003 extends an enum used by migration 004 and must commit first. The repository contains SQL migration files but no complete local Supabase CLI project configuration; do not assume a fresh `supabase start` works without initialization. Existing Supabase users can apply each file through their development project's SQL editor.

Environment names, with no secret values:

- `NEXT_PUBLIC_SUPABASE_URL`: development project URL.
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`: browser publishable/anon credential governed by RLS.
- `ESCROW_HMAC_SECRET`: server-only signing secret; the code rejects fewer than 16 characters. Use a strong randomly generated value.
- `ORS_API_KEY`: optional server-only road-routing API key; omit for local straight-line estimates.

Open `http://localhost:3000`, create separate buyer/traveller accounts, add a route, post a request, and inspect `/marketplace` and `/orders/[id]`. Configure Supabase Auth URLs for localhost before relying on email-confirmation redirects. QR camera scanning needs a browser secure context; manual code entry is also implemented.

## Validation and manual test plan

```bash
npm run lint
npm run build
```

No automated test suite or `test` script is checked in. On November 28, 2026, `npm run lint` reported **two existing errors and one warning**: synchronous state updates in `traveler-handshake-qr.tsx` and `route-map.tsx`, plus unused `totalEscrow` in `clustering.ts`. They were not changed during documentation work. A database-backed end-to-end run was not performed.

Before a shared deployment, use disposable accounts/data to verify:

1. Buyer/traveller visibility before and after claiming. In particular, test the unassigned order lookup and access to a request after it leaves `open` under current RLS.
2. Two travellers claiming one order and two updates using the same version; inspect both responses and persisted state.
3. Expired, wrong-order, rotated, and already-consumed QR challenges.
4. Direct database/API access as each participant, not just application button restrictions.
5. Request-created/order-failed recovery, ORS failures, and unsupported refund/dispute states.

These are **proposed checks**, not passed-test claims. Resolve the documented authorization gaps before treating the system as suitable for real funds.

## Future deployment preparation

Build with the locked dependencies, apply reviewed migrations to the intended environment, configure the four variables in the correct server/browser scopes, and set Auth site/redirect URLs to the actual origin. Validate buyer and traveller sessions independently. A hosting provider, URL, successful production build, and end-to-end release result have not been asserted here.

The project demonstrates marketplace workflows and concurrency mechanisms. It does not yet establish production readiness: automated security/concurrency tests, authoritative ledger enforcement, atomic initial creation, stronger matching eligibility, and operational monitoring remain gaps.
