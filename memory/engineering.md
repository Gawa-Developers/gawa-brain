# Engineering — Gawa Developers

General engineering patterns and best practices applicable across all Gawa projects.

---

## API Design

### Headless Interface Pattern

Never hardcode a vendor SDK into business logic. Always define an interface and depend on it — not on the implementation.

```typescript
// Define the interface first
interface PaymentGateway {
  createIntent(params: CreatePaymentParams): Promise<PaymentIntent>
  parseWebhook(rawBody: Buffer, signature: string): Promise<WebhookEvent>
}

// Implement per provider
class PayMongoGateway implements PaymentGateway { ... }
class PayMayaGateway implements PaymentGateway { ... }

// Resolve at runtime — business logic never changes when providers change
function resolveGateway(config: TenantConfig, method: PaymentMethod): PaymentGateway
```

Apply this pattern to: payment gateways, email providers, storage providers, SMS providers, search engines.

### Validation at System Boundaries

Validate all external input with Zod (or equivalent schema library). Never trust `req.body` directly.

```typescript
const schema = z.object({ amount: z.number().positive(), method: PaymentMethodSchema })
const body = schema.parse(await request.json()) // throws on invalid input
```

Internal code, framework guarantees, and DB output do not need re-validation.

---

## Webhooks

**Critical pattern — apply to every webhook handler:**

1. Read raw body as `Buffer` BEFORE any JSON parsing:
   ```typescript
   const rawBody = Buffer.from(await request.arrayBuffer())
   ```
2. Verify HMAC-SHA256 signature against raw body. Throw if invalid. Never process an unverified webhook.
3. Parse JSON only after verification.
4. Write to an idempotency table (`WebhookEvent { gatewayIntentId, processedAt }`) — skip already-processed events.
5. Enqueue processing via a job queue. Return `200` immediately. Never process synchronously in the handler.

Calling `request.json()` before signature verification corrupts the raw body — this is a common mistake that breaks HMAC validation.

---

## Async Jobs

Never run these synchronously in a web request handler:
- PDF / document generation (CPU-intensive, 1–5s)
- Transactional email sending
- Payment webhook processing
- External API calls with unpredictable latency
- File processing after upload

Use BullMQ (or equivalent job queue) for all of the above. Return a `202 Accepted` or redirect immediately, process in a worker.

---

## File Uploads

Always use signed URL direct-to-storage upload (S3/R2/GCS). Never proxy file bytes through the application server.

Pattern:
1. Client requests a signed URL from `/api/uploads/sign`
2. Client PUTs directly to storage using the signed URL
3. Client notifies the server the upload is complete
4. **Server validates before committing URL to DB**: MIME type whitelist, max file size, malware scan hook

Skipping step 4 allows arbitrary file upload — including executables, oversized files, and malicious content.

---

## Multi-Tenancy

### Isolation hierarchy (in order of trust)

1. **Database-level RLS** — primary guard. Enforced regardless of application code. Must be tested independently with no application code in the path.
2. **ORM middleware tenant injection** — convenience layer for query efficiency. Not a security boundary. Bypassable by raw queries, workers, and webhook handlers.
3. **Application-level scoping** — defense in depth. Always pass `tenantId` explicitly in job payloads and webhook contexts.

### PgBouncer + RLS

RLS policies that use `SET LOCAL` / `current_setting('app.tenant_id')` are **incompatible with PgBouncer transaction-mode pooling**. Session variables bleed or disappear across reused connections. Always use **session-mode pooling** when RLS relies on session variables.

### Admin tenant scoping

Admin routes must scope from `session.user.tenantId` (from the auth session), NOT from the request hostname. Shared admin subdomains fail hostname-based tenant resolution.

---

## Database

### Prisma v7 adapter pattern

Prisma v7 removed `url` from the `datasource` block in `schema.prisma`. The DB URL now lives in `prisma.config.ts` for CLI use and in an explicit adapter for the runtime client.

**`prisma.config.ts` (CLI only):**
```typescript
import { config } from 'dotenv'
import { defineConfig } from 'prisma/config'
config({ path: '.env.local' })   // must specify .env.local explicitly — 'dotenv/config' only reads .env
export default defineConfig({
  schema: 'prisma/schema.prisma',
  datasource: { url: process.env.DATABASE_URL },
})
```

**`src/lib/db.ts` (runtime):**
```typescript
import { PrismaClient } from '@prisma/client'
import { PrismaPg } from '@prisma/adapter-pg'
import { Pool } from 'pg'

function createPrismaClient() {
  const pool = new Pool({ connectionString: process.env.DATABASE_URL })
  const adapter = new PrismaPg(pool)
  return new PrismaClient({ adapter })
}
```

**Common pitfalls:**
- `datasource db { url = env("DATABASE_URL") }` in `schema.prisma` will throw — remove the `url` line entirely from the schema
- `import 'dotenv/config'` in `prisma.config.ts` only reads `.env`, not `.env.local` — use `config({ path: '.env.local' })` instead
- `new PrismaClient({ datasourceUrl })` no longer works — use the adapter pattern above

### Prisma connection pooling

- `connection_limit=1` is for serverless/edge functions (new process per request). Do NOT use in a long-running container.
- For a containerized app, set `connection_limit` to 10–25. Use PgBouncer in front.
- Prisma + PgBouncer: use session-mode if RLS session variables are required; transaction-mode otherwise.

### Migrations

- Use expand/contract pattern for large table migrations to avoid locking.
- Never run a migration that locks a high-traffic table during a production deployment without a maintenance window.

---

## Security Baseline

- **CSP headers**: configure via framework/middleware. Never rely on the browser default.
- **Rate limiting**: apply to all payment, auth, and high-value mutation routes.
- **No secrets in source**: all secrets via environment variables. `.env` in `.gitignore`. Use Doppler, Infisical, or equivalent for secret management.
- **Signed cookies / JWT**: set `httpOnly`, `secure`, `sameSite=lax` minimum. Never store JWTs in localStorage.
- **CORS**: whitelist explicit origins. Never `Access-Control-Allow-Origin: *` on authenticated routes.

---

## Next.js 16+

### `proxy.ts` replaces `middleware.ts`

Next.js 16 deprecated `middleware.ts`. The equivalent is `src/proxy.ts` exporting a `proxy` function (not `middleware`):

```typescript
// src/proxy.ts
export function proxy(request: NextRequest) { /* tenant resolution etc. */ }
export const config = { matcher: ['/((?!_next/static|...).*)'] }
```

### Route group collision

Route groups `(name)` strip their prefix from URLs. `(booking)/tours/[slug]` and `(admin)/tours/[id]` both resolve to `/tours/*` — causing an ambiguous route error.

**Fix:** prefix admin pages with an explicit `admin/` segment inside the group:
```
src/app/
  (booking)/tours/[slug]/   → resolves to /tours/[slug]
  (admin)/admin/tours/[id]/ → resolves to /admin/tours/[id]  ✓ no collision
```

Never rely on the group name `(admin)` to scope the URL — it doesn't.

---

## Zod + React Hook Form

### `z.coerce.number()` breaks resolver types in Zod v4

`z.coerce.number()` infers its input type as `unknown` in Zod v4, which is incompatible with react-hook-form's `Resolver` generic. TypeScript will error on the schema.

**Fix:** use `z.number()` with `{ valueAsNumber: true }` in the `register()` call instead:
```typescript
// Schema
const schema = z.object({ price: z.number().positive() })

// Component
<input type="number" {...register('price', { valueAsNumber: true })} />
```

---

## Third-Party Libraries

### node-vibrant v4 — named import from node subpath

Default import no longer exists in v4. Use the named export from the node-specific subpath:

```typescript
import { Vibrant } from 'node-vibrant/node'
const palette = await Vibrant.from(imageBuffer).getPalette()
```

### BullMQ — pass plain connection object, not an IORedis instance

BullMQ's `connection` option expects `{ host, port }` (or a `ConnectionOptions` object), not an `IORedis` instance. Passing an IORedis instance causes a TypeScript error and runtime failure:

```typescript
// ✓ correct
new Queue('pdf', { connection: { host: 'localhost', port: 6379 } })

// ✗ wrong
const redis = new Redis(process.env.REDIS_URL)
new Queue('pdf', { connection: redis })
```

### Generating brand assets (SVG + PNG) in Node — use resvg's text engine, not path-outlining

For programmatic logo/moodboard/icon generation (`opentype.js` + `@resvg/resvg-js` — both bundle native binaries, no system libs like librsvg/cairo needed):

- **Render text with resvg's native text engine, not by outlining glyphs to `<path>`.** Outlining text with opentype (`font.getPath()` / `charToGlyph().getPath()` → `<path d>`) hits resvg quirks that silently **truncate long `d` attributes and drop individual glyphs** — producing garbled words with no error. Instead emit `<text>` elements and pass the TTFs to resvg: `new Resvg(svg, { font: { fontFiles: [...ttfPaths], loadSystemFonts: false } })`. resvg's mature text engine renders every glyph correctly.
- **For a portable SVG** (renders in browsers/design tools without the fonts installed), also embed the fonts in the SVG as base64 `@font-face` in a `<defs><style>` block. Then the same file works both ways: browsers use the embedded `@font-face`, resvg uses `fontFiles`.
- **opentype.js is still useful for measuring** advance widths (layout math) and for a *single short* outlined wordmark (e.g. a 5-letter logo, which outlines fine) — the truncation/drop problem only bites at scale (many/long text runs). If you must outline, note `opentype.parse(buf)` (not the deprecated `loadSync`), slice the Buffer to a real ArrayBuffer, and neutralize GSUB (`font.tables.gsub = undefined`) to avoid ccmp-ligature throws on some fonts.

**How to apply:** any "generate our logo/social-card/icon set as SVG+PNG" task — reach for `<text>` + resvg `fontFiles` from the start; don't burn iterations debugging dropped glyphs from path-outlining.

---

## Availability Enforcement (Transactional Inventory)

For any time-slot or capacity-limited booking, enforce availability atomically inside a DB transaction:

```typescript
const booking = await db.$transaction(async (tx) => {
  const avail = await tx.tourAvailability.findUnique({
    where: { tourId_date: { tourId, date: bookingDate } },
  })
  if (avail && (avail.maxPax - avail.bookedPax) < pax) {
    throw Object.assign(new Error('Not enough availability'), { code: 'AVAILABILITY_EXCEEDED' })
  }
  if (avail) {
    await tx.tourAvailability.update({
      where: { tourId_date: { tourId, date: bookingDate } },
      data: { bookedPax: { increment: pax } },
    })
  }
  return tx.booking.create({ data: { ... } })
})
```

Catch the thrown error outside the transaction and return a `409 Conflict` response. The check and increment must be in the same transaction — doing them in separate queries creates a race condition that allows overselling.

---

## Feature Gating

### The "Never-Wired Gate" Anti-Pattern

A boolean column/flag designed to gate a feature (e.g. `is_verified`, `is_liveness_verified`, `has_completed_kyc`) that defaults to the blocking value with no real path to the unblocking value — because the feature meant to flip it (a verification flow, an onboarding step) was never actually built — silently breaks the gated feature for **100% of real users**, not just an edge case.

This is especially dangerous when the gate is checked from the *candidate* side of a matching/discovery/search query rather than the *viewer* side: it makes every genuine record invisible to *every* viewer, not just one pairing. The resulting symptom is confusing — "user A can't see user B" looks like a pairwise bug (mismatched filters, a block, already-actioned), when the actual cause is a global, one-sided filter that predates any of those users.

**Diagnostic tell:** if more than one independent viewer reports the same record as missing/invisible, suspect a candidate-side flag or filter before a pairwise interaction bug. Check what gates the *listed* side of the query, not just the *viewing* side.

**How to apply:** when auditing a "nothing shows up" or "X can't see Y" bug in any query with a candidate-side filter, list every column that filter reads and ask, for each one: "is there a real, currently-working path for this to become true, or was it designed for a feature that doesn't exist yet?" If the latter, that's very likely the actual bug, and the fix is either building the missing feature or making a deliberate, tracked, temporary decision to relax the gate (see D9).

---

## Mobile

### iOS Simulator Ships a Fixed Default GPS Location

Never assume a "candidates too far away" / "no one shows up nearby" bug is real geo/distance logic before checking the actual stored coordinates. Absent an explicit custom location (Xcode: Debug → Simulate Location; Simulator app: Features → Location), iOS Simulator reports a fixed default fix: **37.785834, -122.406417** (San Francisco). A test account run in Simulator without setting a custom location will silently report itself thousands of km from real devices testing elsewhere — producing a bug that looks geo/radius-related but is actually simulator test hygiene.

**How to apply:** before debugging a proximity/distance/discovery-radius bug, query the raw stored lat/lng for the accounts involved and check for this exact value (or any other suspiciously round/default-looking coordinate, e.g. `0, 0` "null island") before assuming the matching logic itself is wrong.

### Expo CNG: native-asset & config changes need `expo prebuild`, not just a rebuild

On a Continuous-Native-Generation Expo project (`ios/`/`android/` gitignored, regenerated from `app.json` + assets), changing anything that gets **baked into the native project** — the app icon, splash, `app.json` config, adding/removing a native module — does NOT take effect from a plain `xcodebuild`/`gradle` rebuild. Those native folders only re-sync when `npx expo prebuild` runs. Symptom seen: swapped the app-icon PNGs + edited `app.json`, rebuilt with `xcodebuild`, and the icon stayed stale/blank (the `AppIcon.appiconset/Contents.json` had no `filename` entry at all) — because the asset catalog was last synced at an earlier prebuild.

The distinction that explains what updates vs. doesn't:
- **Runtime-loaded assets** (a bundled video/image `require`'d into the JS, the JS bundle itself) — picked up on any rebuild, no prebuild needed. (This is why a video swap "just worked" while the icon didn't.)
- **Build-time-baked assets** (app icon asset catalog, splash, Info.plist/manifest from `app.json`, native module linking) — need `expo prebuild` first.

**How to apply:** after changing the icon, splash, `app.json`, or native deps, run `npx expo prebuild --clean -p ios` (or android) BEFORE the compile, and verify the asset actually landed (e.g. open `ios/<App>/Images.xcassets/AppIcon.appiconset/` — there should be a real PNG referenced by `Contents.json`, not just a bare size entry).

### iOS on-device install without the flaky "developer disk image" mount

Building with a device-targeted destination (`xcodebuild -destination "id=<UDID>"`) requires Xcode to mount the developer disk image on the phone first — which fails intermittently on a wireless/loosely-paired device with `error: The developer disk image could not be mounted on this device` (exit 70), and is not a code problem. Reliable workaround: build for a **generic destination** and install the finished `.app` separately, which skips the DDI mount:

```bash
xcodebuild -workspace App.xcworkspace -scheme App -configuration Release \
  -destination "generic/platform=iOS" -derivedDataPath ios/build \
  -allowProvisioningUpdates DEVELOPMENT_TEAM=<TEAM> CODE_SIGN_STYLE=Automatic build
xcrun devicectl device install app --device <UDID> \
  ios/build/Build/Products/Release-iphoneos/App.app
```

Related device-connection diagnostics (a locked or Wi-Fi-only phone is the usual cause of install failures):
- `xcrun devicectl list devices` — the tool that actually matters for install; `available` = good to go, even if `xctrace list devices` shows the phone as offline.
- **`ioreg -p IOUSB -w0 | grep -i iphone` sees the device over USB even when `system_profiler SPUSBDataType` doesn't** — so `ioreg` finding it means the cable/port are fine and the issue is pairing/trust, not hardware.
- "Trust This Computer?" never appearing: iOS defers that prompt until the phone is **unlocked while connected** — unplug, unlock, replug. If still stuck, `sudo rm -rf /var/db/lockdown/*` clears the Mac's cached pairing (safe/reversible; only the pairing cache, no device data) then replug unlocked.

---

## Internationalization (i18n)

### Keep Canonical/Matched Values Separate From Their Translated Display

When a value is both (a) stored and matched/compared across records — e.g. a multi-select tag like "interests" used for a shared-interest overlap calculation, or an enum used in a `WHERE` clause — and (b) shown to users, translate only at the render boundary via a small key-lookup helper, and never let the stored/compared value itself change with locale.

Concrete pattern:
```typescript
// Canonical values stay in English (or whatever the original app-default
// locale was) at the data layer — never translated, never re-keyed.
const HOBBY_OPTIONS = ["coffee", "hiking", "board games", ...];

// Deterministic slug for the lookup key — spaces/punctuation only, no
// external mapping table to keep in sync.
function hobbyTranslationKey(value: string): string {
  return value.replace(/\s+/g, "_");
}

// At every render site: translation key first, raw value as the i18n
// fallback default (so an unmapped/new value never renders blank).
<Chip label={t(`hobbies_catalog.${hobbyTranslationKey(hobby)}`, hobby)} />
```

**Why:** translating the stored value directly breaks cross-record matching/comparison the moment two records are on different locales (e.g. two users' `hobbies` arrays would stop intersecting once one of them is stored translated). A naive full retrofit also requires hunting down every display site by hand; the lookup-helper pattern makes each site a one-line change and keeps the data layer locale-agnostic permanently, not just at first translation pass.

**How to apply:** before adding a second locale to any app, audit every stored value used in a comparison, filter, or match — not just ones with obvious display text — and route its display through this pattern instead of translating in place.

---

## Anti-Patterns to Avoid

| Anti-pattern | Why | Do instead |
|---|---|---|
| Vendor SDK in business logic | Locks to one provider, untestable | Headless interface pattern |
| `request.json()` before webhook signature verify | Breaks HMAC, security gap | Read raw `Buffer` first |
| `connection_limit=1` in a container | Serializes all DB access | Size pool to concurrency |
| Synchronous PDF/email in request handler | Blocks event loop | BullMQ worker |
| Prisma middleware as sole tenant guard | Bypassable by raw queries | RLS + explicit scoping |
| Committing secrets to git | Irreversible leak | Env vars + secret manager |
| i18n as a retrofit | Requires extracting all strings | Scaffold i18n infrastructure early; keep matched/stored values locale-agnostic (see i18n section above) |
| Translating a stored/matched value in place | Breaks cross-record comparison across locales | Translate only at render via a key-lookup helper |
| Never-wired gate (flag defaults blocking, unblocking feature never built) | Silently breaks the feature for 100% of users, not an edge case | Audit candidate-side filters first when "nothing shows up"; see Feature Gating section above |
