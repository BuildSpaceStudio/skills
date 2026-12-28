# BuildSpace SDK API Reference

## Contents

- [Initialization](#initialization)
- [Configuration options](#configuration-options)
- [Auth — client methods](#auth--client-methods)
- [Auth — server methods](#auth--server-methods)
- [Auth — Next.js adapter](#auth--nextjs-adapter-buildspacestudiosdknext)
- [Auth — React bindings](#auth--react-bindings-buildspacestudiosdkreact)
- [Events — client methods](#events--client-methods)
- [Events — server methods](#events--server-methods)
- [Storage — client methods](#storage--client-methods)
- [Storage — server methods](#storage--server-methods)
- [Notifications — server methods](#notifications--server-methods)
- [Billing — server methods](#billing--server-methods)
- [BuildspaceError](#buildspaceerror)

## Initialization

### Server

```ts
import Buildspace from "@buildspacestudio/sdk";

const bs = new Buildspace("bs_sec_...", config?);
```

### Client

```ts
import { createClient } from "@buildspacestudio/sdk/client";

const bs = createClient("bs_pub_...", config?);
```

Key validation is enforced: passing a secret key to `createClient` throws, and passing a publishable key to `new Buildspace` throws.

## Configuration options

Shared options for both `new Buildspace(key, config)` and `createClient(key, config)`:

| Option | Default | Description |
|--------|---------|-------------|
| `baseUrl` | `https://runtime.buildspace.studio` | API endpoint |
| `loginUrl` | `https://login.buildspace.studio` | Auth host |
| `version` | API version header | API version |
| `fetch` | global `fetch` | Custom fetch (server only) |

Client-only options:

| Option | Description |
|--------|-------------|
| `events.flushInterval` | Auto-flush interval in ms |
| `events.maxBatchSize` | Max events per batch |

## Auth — client methods

Available via `bs.auth` on the browser client.

### `getSignInUrl(options)`

Returns a URL string to redirect the user for sign-in.

| Param | Type | Required | Description |
|-------|------|----------|-------------|
| `redirectUri` | `string` | yes | Callback URL after auth |
| `appSlug` | `string` | no | App slug override |
| `env` | `"dev" \| "prod"` | no | Target environment |

### `getSignUpUrl(options)`

Same signature as `getSignInUrl`. Returns a sign-up URL.

## Auth — server methods

Available via `bs.auth` on the server client.

### `handleCallback(requestUrl, options)`

Exchanges an authorization code for a session token.

| Param | Type | Required |
|-------|------|----------|
| `requestUrl` | `string` | yes |
| `options.redirectUri` | `string` | yes |

Returns: `{ access_token: string, expires_in: number, user: { id, email, name } }`

### `getSession(token)`

Validates a session token.

| Param | Type | Required |
|-------|------|----------|
| `token` | `string` | yes |

Returns: `{ user: { id, email, name }, appId: string }` or `null`.

### `revokeSession(token)`

Revokes a session token. Returns `void`.

### `getTermsStatus(token)`

Returns the app's Terms/Privacy URLs (set in Studio → Login branding) and whether this user accepted the current Terms version. Sign-in through the Buildspace login page records acceptance automatically.

Returns: `{ termsUrl, privacyUrl, termsVersion, acceptedVersion, acceptedAt, needsAcceptance }`.

### `acceptTerms({ sessionToken, version })`

Records acceptance of the current Terms version (e.g. after re-prompting). `version` must equal the current `termsVersion` or it throws a 409. Idempotent. Returns the updated terms status.

### `setSession(token)` / `clearSession()`

Attach or detach a user session for subsequent SDK calls.

## Auth — Next.js adapter (`@buildspacestudio/sdk/next`)

| Export | Signature / purpose |
|--------|---------------------|
| `createAuthCallback(client, { redirectTo?, onSignIn?, onError?, cookie? })` | `GET` handler: exchanges `?code=`, runs `onSignIn({ accessToken, request, user })` (failures logged, never block login), sets `bs_session`, 303 to `redirectTo` (default `/`) |
| `createLogoutRoute(client, { cookie? })` | `POST` handler: revokes the session, clears the cookie, returns `{ ok: true }` |
| `createSessionRoute(client)` | `GET` handler: returns `{ session: { appId, user } | null }` (token omitted) |
| `getSession(client, source)` | `source` is a `Request` or `await cookies()`; returns `{ ...session, token }` or `null` (network errors also → `null`) |
| `requireSession(client, source)` | Same, but throws `BuildspaceError` 401 `auth/session-required` |
| `createSessionCookieGuard({ redirectTo? })` | Middleware presence check; 307 to `redirectTo` when no cookie |
| `buildSessionCookie` / `buildClearSessionCookie` / `getSessionToken` / `SESSION_COOKIE_NAME` | Low-level cookie helpers |

## Auth — React bindings (`@buildspacestudio/sdk/react`)

Requires `react >= 19`; ships a `"use client"` banner.

| Export | Purpose |
|--------|---------|
| `<BuildspaceProvider client initialUser? callbackPath? logoutPath? signedOutRedirect?>` | Defaults: `/api/auth/callback`, `/api/auth/logout`, `/` |
| `useAuth()` | `{ user, loading, signIn, signUp, signOut }` |
| `useSession()` | `{ user, loading }` |
| `useBuildspaceClient()` | The client instance (throws outside the provider) |
| `useTrack()` | `(event, properties?) => void`, bound to the signed-in user, never throws |
| `useUpload({ endpoint? })` | See Storage below |

## Events — client methods

Available via `bs.events` on the browser client. Events are batched and auto-flushed.

### `track(event, properties?)`

Queue an event for batched delivery.

| Param | Type | Required |
|-------|------|----------|
| `event` | `string` | yes |
| `properties` | `Record<string, any>` | no |

### `flush()`

Force-flush the current event batch. Returns `Promise<void>`.

### `shutdown()`

Graceful shutdown — flushes remaining events. Returns `Promise<void>`.

## Events — server methods

Available via `bs.events` on the server client. Events are sent immediately.

### `track(event, properties?, actorId?)`

| Param | Type | Required |
|-------|------|----------|
| `event` | `string` | yes |
| `properties` | `Record<string, any>` | no |
| `actorId` | `string` | no |

Returns: `{ event_id: string }`

### `batchTrack(events)`

| Param | Type | Required |
|-------|------|----------|
| `events` | `Array<{ event, properties?, actor_id? }>` | yes |

Returns: `{ count: number, event_ids: string[] }`

## Storage — client methods

Available via `bs.storage` on the browser client.

Publishable-key calls act as the session user (`setSession`); without a session only `public` paths are readable. In Next.js prefer `createUploadRoute` + `useUpload` (below).

### `upload(file, options)`

Signed URL → PUT → `completeUpload` → download URL. Needs a session.

| Param | Type | Required |
|-------|------|----------|
| `file` | `File \| Blob` | yes |
| `options.path` | `string` | yes |
| `options.contentType` | `string` | no |
| `options.onProgress` | `({ loaded, total }) => void` | no |

Returns: `{ key: string, url: string, size: number }`

### `uploadToSignedUrl(file, options)`

PUT to a URL your server minted. `options.uploadUrl` (required), `options.contentType` (must match the signed type), `options.onProgress`.

Returns: `void`

### `completeUpload(key)`

Returns: `{ key: string, size: number, contentType: string }`

### `getUrl(key)`

Returns: `{ url: string }`

### `list(prefix?)`

Returns: `{ objects: Array<{ key, size, lastModified }> }`

### `delete(key)`

Deprecated: needs a secret key, so it fails from the browser. Delete on the server.

## Storage — Next.js upload route + React hook

`createUploadRoute(client, options?)` from `@buildspacestudio/sdk/next` returns a `POST` handler. Requires a session cookie; the server picks the key.

| Option | Type | Purpose |
|--------|------|---------|
| `allowedContentTypes` | `string[]` | e.g. `["image/*"]`; 415 otherwise |
| `maxSize` | `number` | bytes; 413 otherwise |
| `authorize` | `({ session, file, request }) => boolean` | `false` → 403 |
| `keyFor` | `({ session, file }) => string` | default `uploads/{userId}/{uuid}-{filename}` |
| `onUploadComplete` | `({ session, key, size, contentType, request }) => data` | return value sent to the browser |

`useUpload({ endpoint? })` from `@buildspacestudio/sdk/react` (default endpoint `/api/upload`) returns `{ upload(file, { contentType? }), isUploading, progress, error, reset }`. `upload` resolves `{ key, size, contentType, data }`.

## Storage — server methods

Available via `bs.storage` on the server client.

### `getUploadUrl(options)`

Generate a presigned upload URL.

| Param | Type | Required |
|-------|------|----------|
| `options.key` | `string` | yes |
| `options.contentType` | `string` | yes |
| `options.size` | `number` | yes |
| `options.userId` | `string` | no |

The URL only accepts a PUT with exactly this `Content-Type` and size. The object stays pending until `completeUpload`.

Returns: `{ upload_url: string, key: string, expires_in: number }`

### `completeUpload(key, options?)`

Confirm an upload after the PUT. `options.userId` must match the `userId` the URL was issued for.

Returns: `{ key: string, size: number, contentType: string }`

### `getSignedUrl(key, options?)`

Generate a temporary signed download URL.

| Param | Type | Required |
|-------|------|----------|
| `key` | `string` | yes |
| `options.expiresIn` | `number` | no |
| `options.userId` | `string` | no |

Returns: `{ url: string, expiresIn: number }`

### `list(prefix?, options?)`

| Param | Type | Required |
|-------|------|----------|
| `prefix` | `string` | no |
| `options.limit` | `number` | no |
| `options.offset` | `number` | no |

Returns: `{ objects: Array<{ key, size, lastModified }> }`

### `delete(key)`

Returns: `void`

### `getUsage()`

Returns: `{ storageBytes: number, objectCount: number, maxStorageBytes: number }`

## Notifications — server methods

Available via `bs.notifications` on the server client only. Not available in the browser.

### `send(options)`

| Param | Type | Required |
|-------|------|----------|
| `options.to` | `string \| string[]` | yes |
| `options.subject` | `string` | yes |
| `options.html` | `string` | yes |
| `options.text` | `string` | no |
| `options.replyTo` | `string` | no |
| `options.metadata` | `Record<string, string>` | no |

Returns: `{ id: string }`

### `sendTemplate(templateSlug, options)`

| Param | Type | Required |
|-------|------|----------|
| `templateSlug` | `string` | yes |
| `options.to` | `string \| string[]` | yes |
| `options.variables` | `Record<string, string>` | no |
| `options.metadata` | `Record<string, string>` | no |

Returns: `{ id: string }`

## Billing — server methods

Available via `bs.billing` on the server client. Requires SDK >= 0.4.0 and billing enabled in Creator Studio. A client-side namespace also exists (`bs.billing` on the browser client) for listing prices and redirecting to Checkout, but server-side checkout is the preferred integration.

### `getStatus()`

Returns: `{ enabled: boolean, mode: "test" | "live" | null, status: "disabled" | "setup_required" | "active" | "paused" | null, testMode: boolean }`

### `listProducts()`

Returns: `{ products: Array<{ id, name, description, active, createdAt }> }`

### `listPrices()`

Returns: `{ prices: Array<{ id, productId, productName, amountCents, currency, interval, lookupKey, type, active, createdAt }> }`

### `createCheckout(options)`

Creates a Stripe Checkout Session on the creator's connected account.

| Param | Type | Required |
|-------|------|----------|
| `options.successUrl` | `string` | yes |
| `options.cancelUrl` | `string` | yes |
| `options.priceId` | `string` | one of priceId/lookupKey |
| `options.lookupKey` | `string` | one of priceId/lookupKey |
| `options.userId` | `string` | one of userId/appUserId; use `session.user.id` |
| `options.appUserId` | `string` | Buildspace's id for the user inside this app, not an id from another auth system |
| `options.quantity` | `number` | no |
| `options.metadata` | `Record<string, string>` | no |
| `options.allowPromotionCodes` | `boolean` | no — shows Stripe's promotion code field; subscription prices only (SDK >= 0.7.0) |
| `options.promotionCode` | `string` | no — customer-facing code to pre-apply, e.g. `"LAUNCH20"`; server SDK only (SDK >= 0.7.0) |

Returns: `{ url: string, stripe_checkout_session_id: string }`

`allowPromotionCodes` and `promotionCode` are mutually exclusive. The browser client accepts `allowPromotionCodes` on `redirectToCheckout` but not `promotionCode` (the API returns 403 for publishable keys).

### `createPortalSession(options)`

| Param | Type | Required |
|-------|------|----------|
| `options.returnUrl` | `string` | yes |
| `options.userId` / `options.appUserId` | `string` | one of |

Returns: `{ url: string }`

### `getSubscription(options?)`

| Param | Type | Required |
|-------|------|----------|
| `options.userId` / `options.appUserId` | `string` | one of |

Returns: `{ subscription: { id, status, currentPeriodEnd, cancelAtPeriodEnd } | null }`

### `getEntitlements(options?)`

Same params as `getSubscription`.

Returns: `{ active: boolean, paymentProblem: { accessEndsAt, since } | null, purchases: Array<{ priceId, lookupKey, purchasedAt }>, subscription: { id, status, currentPeriodEnd } | null }`

When a renewal payment fails, `active` stays `true` for the app's grace period (7 days by default) and `paymentProblem` is set. Show a banner that opens the customer portal so the user can update their card.

## BuildspaceError

All SDK methods throw `BuildspaceError` on failure.

```ts
import { BuildspaceError } from "@buildspacestudio/sdk";
```

| Field | Type | Description |
|-------|------|-------------|
| `code` | `string` | Service-scoped error code |
| `service` | `"auth" \| "events" \| "storage" \| "notifications" \| "billing"` | Which service threw |
| `status` | `number` | HTTP status code |
| `message` | `string` | Human-readable description |

## Database (outside the SDK)

The managed Turso/libSQL database is **not** accessed through `@buildspacestudio/sdk`. Connect directly using `@libsql/client` and [Drizzle ORM](https://orm.drizzle.team). Credentials are injected as `BUILDSPACE_DB_URL` and `BUILDSPACE_DB_TOKEN` env vars. See the [SDK skill Database section](SKILL.md#database) for setup instructions and patterns.
