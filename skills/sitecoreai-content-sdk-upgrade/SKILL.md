---
name: sitecoreai-content-sdk-upgrade
description: >-
  Rehearse and perform a controlled SitecoreAI (formerly XM Cloud) Content SDK upgrade for one
  rendering host, including independent SDK module versions, peer dependencies, Node/runtime
  requirements, generated component maps, type checks, the complete starter build, and editor
  regression checks. Use when updating @sitecore-content-sdk packages, moving to a newer Content
  SDK release, or resolving upgrade-related React/Next.js peer conflicts. For a configuration
  audit without a version change use sitecoreai-headless-configuration. Does not deploy.
license: Apache-2.0
metadata:
  display-name: "Content SDK Upgrade Rehearsal"
  category: authoring
  tags: "content-sdk, upgrade, dependencies, node, nextjs, peer-dependencies, regression"
---

# Content SDK Upgrade Rehearsal

Before using Sitecore tools, follow `sitecoreai-tooling-router` for MarketingIQ-first routing and capability checks.

Upgrade one starter at a time. Independent starters need not move together. This skill does not
authorize deployment, a production push or unrelated framework/dependency upgrades.

## Inventory and baseline

1. Identify the starter directory, router/framework, package manager, lockfile, current manifest
   and installed versions. Read local contributor instructions and `git status` first.
2. Inspect package scripts before running them. Run the existing smallest non-emitting checks
   first. Capture pre-existing failures without fixing unrelated code.
3. Record the current Node and package-manager versions, project engines, CI and editing-host
   runtime. A passing type-check on an unsupported runtime is not a supported upgrade baseline.
4. Check whether a full baseline build is safe: starter generation may overwrite component maps
   and configuration. If these have existing changes, do not overwrite them. Ask for a disposable
   worktree/copy or report full-build verification blocked.
5. Determine the explicitly requested target version. If the user asks for "latest", resolve
   current registry metadata at execution time and distinguish stable from prerelease.

Typical read-only npm probes, adapted to the project's package manager and actual packages:

```powershell
node --version
npm --version
npm ls @sitecore-content-sdk/nextjs @sitecore-content-sdk/cli --depth=0
npm view @sitecore-content-sdk/nextjs@<target-version> peerDependencies engines --json
```

Read metadata for every installed companion module being changed. For a rehearsal, stop after
the compatibility assessment and baseline; do not edit manifests or install packages.

## Build a compatible upgrade set

Do not set every `@sitecore-content-sdk/*` package to the same version. Next.js integration, CLI,
search, analytics, events and personalization modules can have independent release numbers.
Use each target package's actual peer dependency ranges, engines and release guidance.

Create a small table of current, proposed, compatibility evidence and reason for each change.
Check:

- Node and package-manager support on local, CI, editing and delivery hosts;
- React, React DOM, Next.js/Angular and TypeScript peer requirements;
- independently versioned optional modules and their actual peer relationships;
- removed APIs, configuration changes, middleware/proxy behavior and router-specific APIs;
- package exports, field types, editing APIs and generation commands used by this starter.

Read the target's official release/migration guidance; package metadata alone does not describe
breaking behavior. Do not mix JSS migration into an SDK version update unless explicitly requested.
Use `sitecoreai-code-migration` for broader implementation migration work.

If requirements conflict, explain the concrete conflict and stop before mutation. Do not use
`--force`, `--legacy-peer-deps`, arbitrary casts or disabled build checks to make the install look
successful. A transitive package's independent version is not by itself a conflict.

## Apply the approved scope

When implementation is requested and the compatibility set is clear:

1. Update only the intended starter's dependency manifest with the project's package manager.
2. After changing the manifest, install/update using the existing package manager to produce its
   lockfile. Do not delete the lockfile or switch package managers to hide resolution failures.
3. Use the documented Sitecore generation/build scripts. Do not manually patch generated
   `.sitecore` files, `dist`, `build` or `.next` output.
4. Adapt only affected application call sites using supported types and migration guidance.
   Keep React behavior and field editing intact; do not silence diagnostics with `any`.
5. Review the diff for unexpected lockfile churn, unrelated starter edits, secrets and generated
   output that the repository does not track.

Preserve existing uncommitted changes. If a rehearsal or install fails, report what changed and
why; do not reset or restore the user's files automatically.

## Verify the actual behavior

Use the project's existing commands, recording exact results:

1. Dependency graph/peer resolution, relevant tests and non-emitting type-check.
2. The complete starter `build` command, including Sitecore map/config generation. Never substitute
   bare `next build` or `ng build` for this verification.
3. Rendering-host checks: a normal page, a missing route, field images/links and target languages.
4. Authoring checks: an authenticated editor page, inline field editing, allowed components,
   datasource assignment and a missing/empty datasource. These may require an approved disposable
   draft; do not edit production content merely to smoke-test an upgrade.
5. If installed and affected, search, personalization and analytics behavior; verify personalized
   data is not leaked through shared caching.

Use `sitecoreai-headless-editor-experience` and `sitecoreai-sxa-renderings` for editor and component
regressions. A registry query, successful install, or type-check alone is not end-to-end success.
Report unavailable credentials, unsupported local runtime, unsafe dirty build outputs and missing
write-test permission as explicit limits.

## Return

Summarize versions changed or proposed, compatibility evidence, baseline versus post-change
results, editor/runtime tests performed, and remaining blockers. Keep actual tenant IDs, package
registry credentials and deployment environment values out of public examples and fixtures.
Do not deploy, relink a Vercel project, change cloud runtime settings or push without separate
approval.
