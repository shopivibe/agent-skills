# Building Shopify functionality from inside an AI app-builder platform

Checked 2026-12-19, from each builder's own documentation read directly. If an AI agent is
working inside a platform like Lovable, Bolt, Replit, Cursor, or v0 — rather than as a
general-purpose coding agent — two things are specific to that situation and worth checking
before applying Step 3 or Step 4 of `SKILL.md`.

Evaluate the actual builder, its current Shopify integration, code ownership/export, hosting,
backend, security and maintenance terms. Verify headless and theme compatibility. Do not assume all
builders generate code or share the same capabilities.

## 1. The platform may already have its own Shopify integration

Several of these platforms ship a first-party Shopify integration, separate from anything built
through an MCP connector:

- **Lovable** has its own Shopify App Store listing. It can create, update and delete products,
  images, collections, filters, wishlists, and reviews, and create simple percentage/fixed
  discount codes with a validity window (batches capped at 20 creates/updates, 50 deletes). It
  does **not** do metafields, Shopify Functions, automatic discounts, or order automations.
  Architecture is **headless**: Lovable hosts the storefront, Shopify runs catalog, checkout,
  payments and orders.
- Shopify's own "Build with AI" page lists Lovable, Manus, Replit and v0 as AI app-builder
  partners, and separately promotes its own "Shopify MCP for your store" and "for your platform"
  — a first-party alternative to any third-party connector, worth being aware of as an option in
  its own right.

Before reaching for a custom build or an external platform's building blocks, check whether the
app-builder's *own* Shopify integration already covers the request — it's usually the
lowest-friction path when it fits.

## 2. A theme-dependent surface does not exist on a headless storefront

If the app-builder's architecture is headless (Lovable's is; check others individually), nothing
shipped as a **theme app extension, theme app embed, or anything else that renders inside a
Shopify theme** will be visible to that storefront's buyers — there is no theme to embed into.
Classify any UI-layer capability as backend-only (checkout/discount/fulfillment logic, webhooks,
data sync — works regardless of storefront) or theme-dependent (visible only on a standard
Shopify-hosted storefront) before promising it will work for a merchant using a headless builder.

## 3. Remote MCP connectors: OAuth mechanics vary by platform

If a capability is reached through a remote MCP connector rather than the platform's built-in
integration, authentication mechanics differ by platform and matter for whether a connection
even succeeds:

| Builder | What's documented |
|---|---|
| Lovable | Custom MCP ("Add & authorize"): OAuth by default, bearer token or no-auth as fallbacks. Does not document whether it supports Client ID Metadata Documents (CIMD) vs. Dynamic Client Registration (DCR). |
| Replit Agent | OAuth **documented as auto-detected via Dynamic Client Registration (DCR)**. |
| v0 (Vercel) | Custom MCP via its Platform API, with v0 itself acting as the OAuth client. |
| Cursor | `cursor.com/docs/mcp` currently redirects (308) to `docs.grok.com`; the redirect target documents DCR plus static OAuth, not CIMD. |

DCR was deprecated in the MCP specification's 2026-07-28 revision in favor of CIMD, but DCR
support in a given builder's client is an independent fact about that builder, not something a
connector's own choice of CIMD or DCR can assume away. A connector that only implements one of
the two should expect connection failures against a client that only implements the other, and
should verify with a real connection attempt rather than assuming compatibility either way.
