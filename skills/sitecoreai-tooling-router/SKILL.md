---
name: sitecoreai-tooling-router
description: >-
  Choose between the SitecoreAI (formerly XM Cloud) MCP servers (MarketingIQ, marketer, developer)
  and the Sitecore CLI for a task. Use when a request could be done by more than one SitecoreAI
  tool, when planning authoring, content-model, analytics, serialization, or deployment work, or
  when unsure which server or CLI command to call. Defaults to MarketingIQ whenever MarketingIQ and
  marketer can both do the job.
license: Apache-2.0
metadata:
  display-name: "SitecoreAI Tooling Router"
  category: authoring
  tags: "mcp, marketingiq, marketer, developer, cli, routing, sitecoreai, xm-cloud"
---

# SitecoreAI Tooling Router

SitecoreAI exposes three MCP servers plus the Sitecore CLI. Pick one per task using the rules below.

## Precedence

1. **MarketingIQ first.** If MarketingIQ and the marketer server can both do the task, use MarketingIQ.
2. Use marketer only for what MarketingIQ does not cover (see below).
3. Use developer for content-model and component definitions.
4. Use the CLI for serialization and deployment.
5. Discover the tools actually connected in the current agent; server aliases are user-configurable.
   If a capability is unavailable, state the gap and use a supported alternative only in the same
   confirmed environment. Do not treat authentication or permission failures as permission to switch
   environments or bypass access controls.

These are SitecoreAI target tools, not an XP source connection. Migration skills still need a
separately identified XP source and its code. None of these servers implies access to SPE remoting,
arbitrary Authoring GraphQL, role administration, or publishing; inspect the available tools before
claiming support.

## Routing table

| Task | Use |
|---|---|
| Sites, hosts, languages, page lookup and search | MarketingIQ (`/sites`, `/pages`) |
| Create or change page content, metadata, layout | MarketingIQ (`prepare_change`, then `create_entity` / `update_entity`) |
| Briefs, campaigns, work items, brand contexts | MarketingIQ |
| DAM and media asset search | MarketingIQ (`/assets`, `/pages` media lookup) |
| Traffic, search, forms, personalization and experiment analytics | MarketingIQ (`/analytics`, read-only) |
| Page HTML, screenshots, preview URL | marketer (`get_page_html`, `get_page_screenshot`, `get_page_preview_url`) |
| Add, move, remove or replace page components; change datasource or parameters | MarketingIQ `/pages/update-layout`; inspect the schema and page capabilities first |
| Component variants, A/B tests and personalization versions | Discover MarketingIQ operations first; marketer only for unsupported operations |
| Content item by path or ID, references, language add | marketer, unless MarketingIQ lists an equivalent |
| Content types, templates, validation rules | developer (`list_content_types`, `create_content_type`, ...) |
| Component definitions, categories, rendering parameters | developer (`list_component_summaries` for discovery, then definition tools as needed) |
| Serialize items, push or pull, validate | CLI (`dotnet sitecore ser info`, `pull`, `push`, `validate`) |
| Cloud projects, environments, connect | CLI (`dotnet sitecore cloud ...`) |

When unsure whether MarketingIQ covers a task, call `discover_operations` with the likely area
(for example `/pages`) before falling back to marketer.

## MarketingIQ read sequence

1. Discover the relevant area, then call `get_schema` for the chosen path and verb.
2. Use `fetch` for reads. Check the domain response's `status`, not just HTTP 200 or an outer `ok`.
   A blocked, conflict, or requires-input result is not a successful lookup.
3. Resolve the exact site, language and page; never take the first approximate name match.
4. Respect pagination, continuation tokens and truncation. Report the scope of any sample rather
   than presenting it as an inventory of the whole site.
5. Inspect JSON Schema when the compact TypeScript schema contains `unknown`; do not guess the
   missing request shape.

CMS media search under `/pages/media/search` can return assets from other sites even when `site`
is supplied. For site-local results, supply `filters.root` using the confirmed media folder and
check each returned path. Deliberately shared assets may live elsewhere; establish that scope
separately. Do not confuse CMS media with DAM assets under `/assets`.

Page lookup is not a complete raw-item or workflow read. Use marketer's item lookup when raw item
fields, children, references or workflow information are needed and MarketingIQ does not expose
them. Missing system fields or `layout: null` do not establish that the underlying item has no
workflow or presentation.

## Safe usage

- **Writes need approval.** MarketingIQ changes start with `prepare_change`, which returns a plan;
  show it to the user and apply it only after explicit approval. Read the apply verb's schema:
  domain-issued and MarketingIQ-issued plans can require different execution envelopes. Follow
  any returned operation to completion and verify by reading the changed entity. Treat marketer,
  developer and CLI writes the same way: confirm before applying. Preserve any stricter
  tool-specific confirmation requirements.
- **Bound developer reads.** Prefer `list_component_summaries` with `siteId`; request full component
  definitions only when needed. Use filters, `pageSize` and continuation for content types.
- **Resolve CLI configuration first.** Run from the folder containing the intended `sitecore.json`,
  or pass the configuration directory using the command's documented `--config` option. From a
  folder without configuration the CLI can report `Unrecognized command or argument 'cloud'`
  because it cannot resolve the plugin. Do not initialize a second configuration just to fix this.
  Inspect `--help` before choosing plugin commands.
- **Separate CLI authentication from configuration.** `dotnet sitecore cloud login` authenticates
  cloud commands; it does not prove a CM endpoint is connected for serialization. Confirm the
  intended organization, project, environment and serialization root before writes. Do not
  reconnect or replace an existing endpoint as part of a smoke test.
- **Keep tenant data private.** Do not copy tenant names, organization IDs, item IDs, or context IDs
  into public skills, docs, fixtures, or commits. Keep credentials and generated tenant links out
  of test logs as well.

## Testing without changing content

- Run `npm run validate` from this skills repository for format, local references and manifests.
  This is structural validation, not proof that workflows execute correctly in an agent.
- Install into a temporary skills directory and compare installed files with their sources.
  This checks packaging, not Claude/Codex/Copilot activation; test those hosts separately.
- MarketingIQ: resolve tenant context, an exact site and a known page using discovery and schemas.
  For `sitecoreai-page-builder-deep-link`, verify all six values; report browser opening separately.
- Developer: retrieve a bounded content-type list, one type's fields and validation rules, and
  site-filtered component summaries.
- Marketer: exercise only required capabilities not covered by MarketingIQ, such as a raw Page
  Design item, its Partial Design Signature, or an item's workflow state.
- CLI: use `cloud project list`, `cloud environment list --project-id <project-id>`, `ser info` and
  `ser validate` from the appropriate configuration directory. Do not use `--fix`, `ser pull`,
  `ser push`, publish or deploy for a read-only smoke test.
- Review skills need item data, source code and, for runtime checks, browser evidence. Migrations
  need an XP source and an approved disposable target before end-to-end write testing.

For each skill distinguish structural pass, sampled read-only evidence, and end-to-end execution.
Mark unavailable prerequisites as blocked and unexecuted writes as not tested. Missing data is
not evidence of a clean audit; a server connection is not a pass for all skills using it.

## References

- [SitecoreAI documentation](https://doc.sitecore.com/sai)
