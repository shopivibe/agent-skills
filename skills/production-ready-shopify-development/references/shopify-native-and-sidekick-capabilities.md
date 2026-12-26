# Shopify's native tools: a dated capability matrix

Checked against Shopify's own help pages on 2026-12-10. Shopify ships a new feature set every
quarterly Edition, so re-check the primary source (the exact help page linked) before relying on
any row below — this file is a snapshot, not a live answer. "Not documented" below means the
primary source is silent, not that the capability was confirmed absent.

Check current official Shopify documentation for Sidekick, Flow, discounts, metafields, Shopify
Functions and plan restrictions. Prefer native tools when sufficient. Record source URL, date, exact
supported mechanism and prerequisites. Undocumented is not the same as unsupported.

## Shopify's own Claude/MCP connector (merchant-facing, [setup.shopify.com/mcp](https://setup.shopify.com/mcp))

| Capability | Source |
|---|---|
| Reads and edits ordinary store data (products, collections, inventory, orders, customers, discounts, analytics), pages, blogs, menus, metafields, markets, translations — after merchant approval | [Shopify help: connecting AI tools](https://help.shopify.com/en/manual/ai-powered-tools/connecting-ai-tools); `graphql_query`/`graphql_mutation`/`graphql_schema` tools |
| Edits an **unpublished** theme and publishes it only with the merchant's confirmation | same help page |
| Can create a store from scratch in chat before the user has a Shopify account | same help page; Shopify Editions, Fall 2026 ([shopify.com/editions/fall2026](https://www.shopify.com/editions/fall2026)) |
| **Cannot**: change plan, billing, taxes, domains; publish/delete a live theme by itself; issue refunds, cancellations, or mark orders paid; replace Sidekick (stated verbatim on the help page); operate across more than one store at a time | same help page + the authorizing-access help page (paraphrased, not verbatim, for the last point) |
| **Not documented either way**: creating apps, Functions, or Flow workflows; anything that persists past the end of a conversation (schedules, webhooks, background jobs); its own persistent data | same help page — an absence, not a prohibition |

## Shopify Sidekick (AI assistant inside the Shopify Admin)

| Capability | Source |
|---|---|
| Generates admin-only apps (Basic/Grow/Advanced/Plus tiers, desktop browser, hourly/weekly limits) — **Admin API only; no theme, checkout, or customer-account access; not visible to buyers** | [Shopify help: Sidekick generate apps](https://help.shopify.com/en/manual/sidekick/generate-apps) |
| Builds Shopify Flow workflows (start **Inactive**; can struggle with complex logic) | [Shopify help: Shopify Flow, create a workflow](https://help.shopify.com/en/manual/shopify-flow/create-workflow) |
| **Generates new theme blocks** and edits existing theme sections/settings (not on Starter or vintage themes) — **this IS buyer-visible**, unlike Sidekick-generated apps above | [Shopify help: theme editor, Sidekick generate blocks](https://help.shopify.com/en/manual/online-store/themes/theme-structure/theme-editor/sidekick/generate-blocks) |
| Edits checkout and account-editor content (announced for Fall 2026) — mechanism not documented (setting? UI extension? Function?); the editor itself is buyer-facing, so the result likely is too, but this cannot be asserted from the source | Shopify Editions, Fall 2026 — no dedicated help page was found as of 2026-12-10 |
| Searches the web, remembers saved skills, reads installed apps' data with approval | [Shopify help: Sidekick](https://help.shopify.com/en/manual/sidekick) |
| **Does not talk to buyers / does not do customer support** | [Shopify help: Sidekick, set-up](https://help.shopify.com/en/manual/sidekick/set-up), stated verbatim |
| **Not documented**: whether generated apps can call external services or store their own data or run on a schedule; who maintains generated code (the theme-block help page states Shopify Support does not support generated code) | generate-apps, generate-blocks pages above — absence, not a prohibition |

## Shopify Flow's expressive range

Shopify Flow is strong at conditional automations within Shopify's own data model (tag a
customer, send a webhook, create a draft order) but is not built to express arbitrary custom
business logic end-to-end. One internal, unpublished sample measured by this skill's maintainer
(not independently reproducible from this file, stated here for context only, not as a verified
industry figure) found Flow alone sufficient for a minority of real merchant automation requests
and a majority requiring either a Function, a custom app, or a building block platform. Treat this as a
reason to check Flow's actual trigger/action catalog for the specific request
([shopify.dev/docs/apps/build/flow](https://shopify.dev/docs/apps/build/flow)), not as a
precise ratio to cite.

## The general principle behind this file

Primary sources for Shopify's own tools are frequently *silent* about a capability rather than
explicit that it's missing. Treat silence as "not documented," write it that way, and verify by
testing or reading the API reference before asserting a hard limit — a wrong "cannot" is as
costly to a merchant's trust as a wrong "can."
