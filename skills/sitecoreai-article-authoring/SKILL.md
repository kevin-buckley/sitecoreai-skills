---
name: sitecoreai-article-authoring
description: >-
  Create or revise an article in SitecoreAI (formerly XM Cloud) using MarketingIQ, the actual
  site's page types and field schema, scoped media selection, an approved change plan, and
  read-back verification. Use when asked to write an article, add a blog post or news page,
  populate an article template, or fix missing article fields. Do not assume a template path,
  author, publication date, or component layout. For an editor URL only, use
  sitecoreai-page-builder-deep-link; for importing XP content use sitecoreai-content-migration.
license: Apache-2.0
metadata:
  display-name: "Schema-Aware Article Authoring"
  category: authoring
  tags: "article, blog, content, marketingiq, page-types, fields, media, authoring"
---

# Schema-Aware Article Authoring

Before using Sitecore tools, follow `sitecoreai-tooling-router` for MarketingIQ-first routing and capability checks.

## Resolve the destination before drafting

1. Establish the exact site, parent section, language, article topic and whether this is a new
   page or an update. Resolve identifiers through MarketingIQ; do not copy them from another site.
2. Discover `/sites` and `/pages`, then read the schemas for the paths you need.
3. Use `/sites/lookup` to resolve the site and its page types. Require a `resolved` domain status.
   Look up the parent page, and select the article page type supported by that site and parent.
   A tenant-wide template with a similar name is not necessarily the right page type.
4. For updates, look up the existing article in its site and language. For creates, check the
   intended sibling name using supported lookups or a bounded parent-child read. Treat incomplete
   inventory as incomplete, not as proof that no duplicate exists.
5. If the name already exists, ask whether to update that page or use a different name. Prefer
   `conflictPolicy: "fail"` when the discovered create schema supports it; do not silently rename
   the page, overwrite an existing article, or create a second copy after an uncertain result.

## Map the actual article fields

Fetch `/pages/types/{pageTypeRef}/example` with the resolved `siteId` and language. The reference
must come from page-type discovery, not from a guessed template path. Use developer content-type
reads for field types, inheritance and validation rules if the example is insufficient.

Build a mapping for:

- title, body, summary and any separately rendered header title;
- author/byline, display date and read time;
- thumbnail, social image and metadata;
- taxonomy references and any component-owned content.

Record which fields are required by the schema and which the user asked to populate. A field being
empty in an example does not mean it is optional or safe to omit. Do not invent an author,
publication date, statistics or organization claims. Ask for required missing information;
otherwise explicitly report omissions. Compute a read time only if wanted and state the method.

Examples return field descriptors, often an array with `name`, `type` and `value`. A create request
can instead require a name-to-value map at `desiredState.content.pageFields`. Do not send the
descriptor array back as the write body. Read the chosen operation's schema and use the exact
field names and type-specific values it accepts. Do not put content fields at the request root.
Reference and image fields are not interchangeable with plain text.

Treat example content as shape evidence, not copy to reuse. Draft original, supported content.

## Media and page composition

For CMS images discover `/pages/media/search`, read its schema, and use the confirmed media
folder in `filters.root`. Passing `site` alone may still return other sites' assets. Match paths,
image dimensions and alt text. Use shared assets only when that scope is intentional. Never
assign the first same-named image across the tenant.

Determine whether the article's body is read from page fields or a component datasource and
whether presentation is inherited. A null layout in lookup is not proof that no design applies.
Use `sitecoreai-page-design-setup` if design resolution is unclear.

Do not add an extra body component when the page design already supplies it. For necessary layout
changes, inspect allowed components, regions, existing placements and datasource requirements
before planning through MarketingIQ `/pages/update-layout`. Respect false editing capabilities;
do not bypass them through another server.

## Plan, approve, apply

1. Read the schema for `/pages/create` or `/pages/update` with `prepare_change`.
2. Prepare a plan with the resolved target and mapped fields. A planning-only test may use
   `execution.dryRun` when the schema supports it; never apply a test plan.
3. Inspect the domain status, field effects, resolved parent/type, workflow, warnings and publish
   impact. For validation errors, correct the specific schema mismatch instead of guessing paths.
4. Show the proposed copy, destination, omissions, media and layout changes. Obtain explicit
   approval before applying, even if a plan reports `approvalRequired: false`.
5. Read the apply verb's schema, then use its exact execution envelope with the approved plan
   token. Replan expired or changed requests; a previous approval is not approval for new effects.
6. If the response returns an operation reference, follow its discovered status operation to a
   terminal result. On timeout, check status and read back before retrying creation.

Creating or editing a draft does not authorize publishing, approving workflow or changing live
content. Follow `sitecoreai-workflow` for a separately requested publish.

## Verify and report

Read the exact resulting page back in the requested language. Compare the mapped title/body and
other requested fields, parent, type and version with the approved plan. Distinguish page creation
from field enrichment: a partial result is not success and must not trigger a duplicate create.

Check the draft/workflow state with a raw-item read if page lookup omits it. Use
`sitecoreai-page-builder-deep-link` to build an editor link from resolved context. Opening that link,
successful editor rendering and public publication are separate checks; report which were tested.

Return the article identity, language/version, completed changes, omissions and verification
status. Keep tenant identifiers, source examples, content and plan tokens out of public skill
files and test fixtures.
