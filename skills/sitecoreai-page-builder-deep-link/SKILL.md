---
name: sitecoreai-page-builder-deep-link
description: >-
  Build a direct SitecoreAI Page Builder editor link (formerly XM Cloud Pages) for a known page.
  Use when someone asks for a Page Builder preview link, deep link, direct editor URL, or to open a
  SitecoreAI/XM Cloud page in Page Builder. Use MarketingIQ site and page lookups to populate the
  tenant, organization, page ID, language, site name, and version query parameters. Ask for
  clarification only when MarketingIQ cannot resolve the target unambiguously. Does not create,
  edit, publish, or verify page content.
license: Apache-2.0
metadata:
  display-name: "Sitecore MarketingIQ Open in Page Builder"
  category: authoring
  tags: "marketingiq, page-builder, deep-link, preview, editor-url, sitecoreai, xm-cloud"
---

# Page Builder Deep Links

Before using Sitecore tools, follow `sitecoreai-tooling-router` for MarketingIQ-first routing and capability checks.

Generate a direct link to open a known SitecoreAI page in the Page Builder editor. This is a
navigation link, not a public-site preview URL and not an instruction to change or publish content.

## Resolve target context through MarketingIQ

When MarketingIQ is available, use it to populate all six link parameters rather than copying the
target-specific values from an example link:

1. Discover the `/sites` and `/pages` operations, then read the request schemas for
   `/sites/lookup` and `/pages/lookup`.
2. Fetch `/sites/lookup` without a site selector to resolve tenant context. Use `organization.id`
   for `organization` and `tenant.name` for `tenantName`.
3. Fetch `/sites/lookup` for the exact target site and language. Use `site.name` for `sc_site` and
   `site.id` to scope the page lookup. Match the requested site exactly; do not confuse names such
   as `example-site` and `example-site-2`.
4. Fetch `/pages/lookup` for the target page in that site and language. Use `page.pageRef` (or
   `page.pageId`, if returned) for `sc_itemid`, `page.language` for `sc_lang`, and the numeric
   `page.version` for `sc_version`.

Require a `resolved` domain status from each lookup; HTTP 200 alone is insufficient. Stop for
blocked, conflict or requires-input outcomes rather than constructing a partial link. A null
layout or false content-editing capability does not prevent navigation-link construction when
all six target values resolve, but it does not prove the page will render in the editor.

Verify that all returned values belong to the same tenant, site, page, and language before making
the link. If the requested page or site is ambiguous, ask which one the user means. If MarketingIQ
is unavailable or omits a required value, ask for the missing context instead of guessing.

The query parameters are:

- `tenantName`: `tenant.name` from tenant context.
- `organization`: `organization.id` from tenant context.
- `sc_itemid`: the target page's item ID from page lookup, not a datasource ID or page name.
- `sc_lang`: the target page language.
- `sc_site`: the exact Sitecore site name, not its GUID.
- `sc_version`: the target page's numeric version.

## Construct the link

Use `https://pages.sitecorecloud.io/editor` as the base URL unless the target environment provides
a different working Page Builder base URL.

Use a URL builder such as `URL` and `URLSearchParams` so values are encoded safely. Replace any
existing target-specific `sc_itemid`, `sc_lang`, `sc_site`, or `sc_version`; do not accidentally
reuse values for the page that was open in the supplied link. Keep only the parameters needed for
the Page Builder link above. Do not copy unknown query parameters, secrets, or tokens.

Do not infer tenant or organization from a page host, a repository, or another tenant's link. Do
not add a `mode=preview` parameter unless the target environment provides a working Page Builder
pattern that requires it.

Return the finished URL as a clickable Markdown link. State the target page, language, site, and
version. Explain that opening it requires the user's normal Sitecore sign-in and Page Builder
permissions; a generated link does not prove that the page is published or publicly accessible.

## Keep tenant data private

Keep this skill and its examples tenant-agnostic. Never hard-code or commit a real tenant name,
organization ID, site/page ID, or a generated link containing those values. Resolve them from
MarketingIQ at request time. Treat the generated link as tenant-specific: show it only to the
requester in the current conversation, and do not save it in files, logs, or public documentation.
If the user asks to share the link publicly, explain that it identifies tenant content and may
require Sitecore authentication. Never include credentials, cookies, editing secrets, or auth
tokens in a link.

## Example shape

```text
https://pages.sitecorecloud.io/editor?tenantName=<tenant.name>&organization=<organization.id>&sc_itemid=<page.pageRef>&sc_lang=<page.language>&sc_site=<site.name>&sc_version=<page.version>
```
