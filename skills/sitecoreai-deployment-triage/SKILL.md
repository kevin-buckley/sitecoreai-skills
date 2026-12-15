---
name: sitecoreai-deployment-triage
description: >-
  Diagnose SitecoreAI (formerly XM Cloud) editing-host and Content SDK rendering-host deployment
  failures on Sitecore Deploy or Vercel without automatically redeploying. Use when a build fails,
  an editing host is unhealthy, Vercel returns an error, a deployed site returns 404/500, or logs
  are needed to identify the failing stage. Resolve the correct starter, repository, environment
  and deployment first. For general rendering configuration use sitecoreai-headless-configuration;
  for an SDK version upgrade use sitecoreai-content-sdk-upgrade.
license: Apache-2.0
metadata:
  display-name: "Rendering-Host Deployment Triage"
  category: project-review
  tags: "deployment, vercel, editing-host, build, logs, cli, diagnostics"
---

# Rendering-Host Deployment Triage

Before using Sitecore tools, follow `sitecoreai-tooling-router` for MarketingIQ-first routing and capability checks.

This skill diagnoses and proposes a repair. It does not authorize a deployment, restart, rollback,
repository relink, environment-variable change or production push.

## Confirm the target

Resolve these independently before collecting logs:

- starter/rendering-host directory and its package manager;
- local repository remote/branch and the deployment's actual repository/commit;
- hosting provider and preview versus production;
- Sitecore organization, project, CM environment and editing-host environment;
- the exact Vercel project/deployment when applicable.

A multi-starter repository can deploy many editing hosts. A shared CM's healthy deployment does
not prove an editing host is healthy. An old and a new organization can have the same site name.
An existing local Vercel link can point at a different project from the failing deployment.
Do not run `vercel link` to resolve that ambiguity. Use confirmed deployment identity and explicit
project/scope selection supported by the installed CLI; do not overwrite a working local link.

Keep actual identifiers and environment values in the private session, not in this public skill.

## Capture the failing stage

Read the project's documented scripts and deployment manifest. Record the deployment timestamp,
commit, stage, exit code and first actionable error with a small amount of surrounding context.
Distinguish a reported symptom from the underlying error.

| Stage | Inspect |
| --- | --- |
| Checkout/install | Repository/branch, lockfile, package manager, registry access, Node/engine compatibility |
| Sitecore generation | Component-map generation, SDK configuration build, site discovery and connectivity |
| Framework build | Compile/type errors, missing modules, incompatible peers, static route/data generation |
| Provision/start | Rendering-host path, build/run commands, port binding, startup status |
| Runtime request | HTTP status, server exception, route/site/language, content publication and provider logs |
| Editor only | Preview context, editing endpoint, iframe behavior and design/component registration |

For Content SDK starters use their documented complete `build` script, not a bare `next build` or
`ng build` that skips generation. Do not install dependencies, clear caches or regenerate artifacts
as an initial diagnostic step. Preserve dirty files and stop before reproductions that overwrite
someone else's generated maps or configuration.

## Sitecore Deploy reads

Find the intended directory containing `sitecore.json`. Inspect installed plugin help before
using commands; if `cloud` is unrecognized, fix configuration resolution rather than running
`sitecore init` in the wrong directory. An expired cloud login is a different failure.

Typical read-only commands, subject to the installed help:

```powershell
dotnet sitecore cloud project list
dotnet sitecore cloud environment list --project-id <project-id>
dotnet sitecore cloud deployment list --environment-id <editing-host-environment-id> --json
dotnet sitecore cloud deployment info --help
dotnet sitecore cloud deployment log --help
```

Choose the deployment for the failing commit/time; do not assume list order means newest.
Deployment JSON can expose `calculatedStatus` plus separate `buildStatus`, `deploymentStatus`,
`provisioningStatus` and `postActionStatus`, not a generic `status`. Read stage-specific failure
messages. Empty selected properties can mean the diagnostic selected the wrong JSON keys.

Inspect the matching deployment's logs using the installed command's documented arguments.
Do not call `create`, `start`, `cancel` or reconnect an environment while diagnosing.

## Vercel reads

Run from the individual starter directory. Use the confirmed deployment URL/ID, not a guessed
alias or whichever project the local directory happens to reference:

```powershell
vercel inspect --help
vercel inspect <confirmed-deployment-url> --json
vercel inspect <confirmed-deployment-url> --logs
vercel logs --help
```

`inspect --logs` reads build logs. Runtime logs require the provider's runtime-log command and
time/deployment selectors supported by that CLI version. `READY` proves provider deployment
readiness, not that every route or the Sitecore editor works. Check the actual failing URL.

Never use `vercel --prod`, `redeploy`, alias changes or a global CLI update as a diagnostic read.

## Narrow reproduction and repair

1. Check Node/package-manager versions against project engines and deployment runtime.
2. Run the smallest existing non-mutating check that targets the error, such as a non-emitting
   type-check. Inspect its script first; some checks emit files or fix source.
3. Reproduce the full build only with its normal generation steps and a safe working tree.
   Ask for a disposable copy if reproduction would overwrite existing work.
4. Separate pre-existing baseline failures from errors introduced by the proposed repair.
5. Propose the smallest fix to the failing layer; obtain approval for externally visible changes.
6. After an approved fix, rerun the failing check and verify the intended deployment/URL. Do not
   report a local type-check as proof that production is repaired.

## Safe diagnostic output

Report target type, failing stage, confirmed cause or bounded hypothesis, exact checks/results,
and the next action requiring approval. If there is no current failure, say diagnostics passed;
do not invent an incident.

Do not paste complete logs, `.env` files, auth configuration, cookies, tokens or CLI `--debug`
output. Redact sensitive values before including a small diagnostic excerpt in any report.
Authentication and access errors are blockers, not permission to probe another organization.
