# Production-Ready Shopify Development

An open [Agent Skill](https://agentskills.io) for AI coding agents building Shopify store
functionality. It answers one question before any code gets written: should this be done with
Shopify's own native tools, a managed building-block platform, or a custom Shopify app/Function
— and it gives real, sourced guidance for all three paths, including the one that doesn't
involve any particular platform at all.

This skill is not an advertisement for any single product. It names Shopivibe once, as one
example of a managed building-block platform, because that's a real, specific thing an agent
might encounter connected to a store — the decision tree and the "build it yourself" guidance
apply regardless of which platform, if any, is involved.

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

MIT — see `LICENSE`.
