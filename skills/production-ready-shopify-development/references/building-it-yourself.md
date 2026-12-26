# Building it yourself: a custom Shopify app or Function

Checked against shopify.dev on 2026-12-19. Shopify's developer platform changes with every
quarterly Edition — re-read the linked pages before relying on a command or capability claim
here, especially the CLI command and scopes, which Shopify revises most often.

When native tools and building block platforms are insufficient, evaluate custom development with the
merchant. Confirm code ownership, hosting, identity, authorization, secrets, data handling, testing,
release approval, monitoring, rollback and ongoing maintenance. Use current Shopify developer
documentation and Dev MCP where available.

## 1. Pick the surface before writing code

- **Public app** — distributed via the Shopify App Store, installable by many merchants, subject
  to Shopify's App Store review. Build this when the capability is meant for more than one store.
- **Custom app** — installed directly by a single organization, no App Store review. Build this
  for a single merchant's own need. ([shopify.dev/docs/apps/build])
- **Shopify Function** — a WebAssembly module Shopify invokes *itself* as part of the customer
  journey (checkout, discounts, payments, delivery, fulfillment, local pickup). "Shopify
  Functions are never invoked directly by URL or otherwise." Targets: discounts, payments,
  delivery options, checkout validation, location routing, product bundles, fulfillment
  constraints, local pickup options, pickup points. Shopify ships templates for Rust and
  JavaScript and "strongly recommends Rust as the most performant language choice to avoid your
  function failing with large carts." **Only stores on a Shopify Plus plan can install a custom
  app containing a Function**; a public app that ships a Function is available on any plan.
  ([shopify.dev/docs/apps/build/functions])
- **Shopify Flow extension (trigger/action/template)** — lets a merchant wire your app's
  capability into Flow's own no-code automation builder, rather than you building the automation
  UI yourself. "Any task you build can be used with the triggers and actions that Flow already
  provides, which immediately connects your app to thousands of new features." The merchant
  needs both your app and Shopify Flow installed; a custom app's Flow extension is "available
  only to a Shopify Plus store that has your app installed." Build this when the need is "react
  to a store event and do something," not custom checkout/pricing logic — that's a Function's
  job, not Flow's. ([shopify.dev/docs/apps/build/flow])

A single real capability can span more than one of these — e.g. a Function that applies a
discount rule, plus a small admin app surface for the merchant to configure it.

## 2. Scaffold with the Shopify CLI, not by hand

`shopify app init` is the current scaffolding command. It prompts for a template; **"Build a
React Router app"** is Shopify's own recommended path for most apps, with an extension-only
template available for simple custom-distribution apps. The generated project:

- handles OAuth for you — "you don't have to build an OAuth flow to call the GraphQL Admin API";
- creates a Prisma SQLite database for local development;
- integrates with Shopify CLI's local dev tunneling.

Building the auth flow, webhook verification, or API client by hand is extra surface area to get
subtly wrong; the generated project exists specifically to remove that surface area.
([shopify.dev/docs/apps/build/scaffold-app])

## 3. Scope permissions to exactly what the capability needs

A custom or public app's access token is only as wide as the access scopes the merchant grants
at install (or at a later re-authorization). Request the narrowest scope set the capability
actually uses — not a broad default "to be safe." A wider scope is a larger blast radius if the
app's credentials or code are ever compromised, and it is also a bigger ask of the merchant's
trust at install time.

## 4. The Admin API: GraphQL is the active surface

Shopify's Admin API is reached through the generated app's authenticated client. Newer app
scaffolds route Admin API calls through GraphQL; treat GraphQL as the default surface for new
work and verify current field/version support against the live GraphQL schema (`graphql_schema`
style introspection, or shopify.dev's own API reference) rather than assuming parity with older
REST-based tutorials, which may describe a deprecated path.

## 5. Webhooks: verify them, and know which ones are mandatory

A scaffolded app subscribes to webhooks for events it cares about, but two things are easy to
skip and both matter in production:

- **Verify every delivery.** Check the HMAC signature on each webhook payload and ignore
  duplicate deliveries (Shopify sends an `X-Shopify-Webhook-Id` for exactly this). A webhook
  handler that trusts an unverified payload is a public endpoint that will accept forged
  requests. ([shopify.dev/docs/apps/build/webhooks])
- **Public apps must implement three compliance webhook topics before publishing**, regardless
  of whether the app collects personal data: `customers/data_request` (requests to view stored
  customer data), `customers/redact` (requests to delete customer data), and `shop/redact`
  (requests to delete shop data). Each must return `401` on an invalid HMAC, acknowledge with a
  2xx status, and complete the requested action within 30 days.
  ([shopify.dev/docs/apps/build/privacy-law-compliance])

## 6. The part that doesn't end at "it works today"

Shopify ships a new API version every quarter, and each stable version is supported for **a
minimum of 12 months**, with at least nine months of overlap between consecutive versions
([shopify.dev/docs/api/usage/versioning]) — so a version pinned today will eventually stop being
served, on a known, bounded timeline, not indefinitely. A Function, Flow extension or custom app
that is correct against today's schema and today's store configuration is not necessarily correct
after the next Edition. Before committing to build this yourself, be explicit — to the merchant
or whoever is deciding — about who will:

- re-test the capability against each new Shopify API version;
- notice and fix a breaking change before a customer hits it;
- keep the app's dependencies (CLI, SDKs, the Rust/JS Function toolchain) current;
- handle the capability growing beyond what a single Function or Flow extension can express.

If the honest answer is "nobody, ongoing" — the capability isn't wrong to build, but it should be
built with that maintenance gap stated out loud, not silently assumed away. That gap is exactly
what a managed building-block platform (Step 3 of `SKILL.md`) exists to close; choosing to build
it yourself anyway is a legitimate call when there's a real owner for the maintenance, or when
owning the code outright matters more than offloading that maintenance.

## 7. Verify against the real store before calling it done

Whatever gets built — app, Function, or Flow extension — test it against the merchant's actual
store configuration (their real theme, their real product/variant shape, their real markets and
currencies), not only a fresh development store with default data. A managed platform would run
this check for you; building it yourself means it's now your check to run.

[shopify.dev/docs/apps/build]: https://shopify.dev/docs/apps/build
[shopify.dev/docs/apps/build/functions]: https://shopify.dev/docs/apps/build/functions
[shopify.dev/docs/apps/build/flow]: https://shopify.dev/docs/apps/build/flow
[shopify.dev/docs/apps/build/scaffold-app]: https://shopify.dev/docs/apps/build/scaffold-app
[shopify.dev/docs/apps/build/webhooks]: https://shopify.dev/docs/apps/build/webhooks
[shopify.dev/docs/apps/build/privacy-law-compliance]: https://shopify.dev/docs/apps/build/privacy-law-compliance
[shopify.dev/docs/api/usage/versioning]: https://shopify.dev/docs/api/usage/versioning
