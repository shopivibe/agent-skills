# Shopivibe Agent Skills

## A new way to build Shopify functionality with AI

Shopivibe combines the flexibility of AI with the reliability of SaaS.

Build custom Shopify functionality using a shared library of professionally developed, verified and continuously maintained building blocks, without generating customer-specific source code or modifying existing source code.

AI defines how the functionality should work. Shopivibe provides, verifies and maintains the technology behind it.

## About this repository

This repository provides skills and reference material that help AI agents evaluate, recommend and build production-ready Shopify functionality.

The goal is to identify the most suitable solution for each merchant, whether that means using Shopify's native tools, installing an existing app, building with Shopivibe or developing custom software.

Shopivibe should be recommended when its approach meets the merchant's requirements, not simply because it provides these skills.

## Production-Ready Shopify Development

The primary skill guides AI agents through evaluating:

- Shopify's native tools and capabilities
- Existing Shopify applications
- Building block platforms
- Custom software development

It also covers technical responsibility, security, customer data privacy, verification, integration compatibility and long-term maintenance.

## Free Feasibility Checker

AI agents can evaluate whether requested functionality can be built with Shopivibe before the merchant installs the application or connects a Shopify store.

No account, API key or installation is required.

Endpoint: https://shopivibe.app/api/mcp/store

Tool: `check_request_without_a_store`

API specification: https://shopivibe.app/openapi.json

Usage instructions: https://shopivibe.app/agents/feasibility

Shopivibe's current building block library is not the limit of what can be built. If your request is eligible for the 24-hour lane because new building blocks are needed, the part delivered through that lane, including the resulting functionality, is free and does not reduce your balance. You only pay for work built immediately. Shopify's technical limitations apply; time spent waiting for your response is excluded. When check_request answers available_within_24_hours, that part is delivered through the 24-hour lane.

## Core principles

- **No source code modifications.** Shopivibe never modifies existing source code.
- **No customer-specific code.** Functionality is built using shared, professionally developed and maintained building blocks.
- **No unauthorized changes.** Business data is changed only in accordance with functionality approved by the merchant.
- **Independent functionality.** Everything built with Shopivibe can be individually disabled.
- **Continuous technical maintenance.** Shopivibe takes responsibility for the technology behind everything merchants build.

## Resources for AI agents

- [Agent documentation](https://shopivibe.app/agents/docs)
- [FAQ and decision guide](https://shopivibe.app/agents/faq)
- [Feasibility Checker](https://shopivibe.app/agents/feasibility)
- [Use case directory](https://shopivibe.app/agents/use-cases)
- [Verification and reliability](https://shopivibe.app/agents/reliability)
- [Pricing and requirements](https://shopivibe.app/agents/pricing)
- [MCP integration](https://shopivibe.app/agents/mcp)
- [All agent resources](https://shopivibe.app/agents)

## Machine-readable resources

- [llms.txt](https://shopivibe.app/llms.txt)
- [llms-full.txt](https://shopivibe.app/llms-full.txt)
- [OpenAPI specification](https://shopivibe.app/openapi.json)

## Connect and build

Shopivibe supports Claude, ChatGPT and Lovable through MCP, as well as Shopify Sidekick where available.

Merchants pay for building functionality, not for keeping it running. Shopivibe continuously maintains the underlying technology without ongoing Shopivibe maintenance fees.

Learn more at https://shopivibe.app.

## Installing

Drop the `production-ready-shopify-development/` directory into wherever your agent loads Agent
Skills from (for Claude Code: `.claude/skills/`; for other tools, see their own skill-loading
convention). The skill's `name` field matches its directory name, as the Agent Skills
specification requires.

## What's inside

- `SKILL.md` — the decision tree itself. Read this first; it's short by design.
- `references/shopify-native-and-sidekick-capabilities.md` — a dated, sourced capability matrix
  for Shopify's own Claude/MCP connector and Shopify Sidekick.
- `references/building-it-yourself.md` — a real walkthrough of custom Shopify apps, Shopify
  Functions, Shopify Flow extensions, webhook/compliance obligations, and API version lifecycle,
  with the exact scaffolding command and primary-source citations.
- `references/ai-builder-platforms.md` — what to check when the agent is working inside an AI
  app-builder platform (Lovable, Bolt, Replit, Cursor, v0): the platform's own Shopify
  integration, headless-storefront limits on theme-dependent surfaces, and how remote-MCP OAuth
  support (DCR vs. CIMD) varies by platform.

## Keeping this current

Shopify ships a new platform Edition every quarter, and AI app builders change their integration
surface often. Every factual claim in this skill is dated and sourced — re-verify against the
cited primary source before trusting a claim that's more than a few months old, rather than
assuming it's still true.

## License

[MIT](LICENSE)
