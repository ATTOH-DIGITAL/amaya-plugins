# AMAYA Plugins

**AMAYA is a standalone commercial plugin marketplace and plugin-production platform.** Customers and developers must be able to use AMAYA without being ATTOH customers. ATTOH provides reusable production capabilities and optional integration routes; it is not a runtime prerequisite or a customer-facing dependency.

> **Current repository truth:** this repository contains a Claude Code marketplace package and a UK company-formation skill, plus supporting documentation, manifests, scripts and a Supabase migration. It is not yet evidence of a complete commercial marketplace, hosted plugin runtime, billing product, developer studio or autonomous Dark Factory. Do not describe planned integrations as connected or live.

## Product modes

1. **Standalone commercial platform** — customers discover, acquire, install and manage plugins; developers create, validate and publish plugins.
2. **Embedded marketplace** — another application can embed or link to AMAYA's catalogue and plugin-management capabilities through documented contracts.
3. **Agent-operated Dark Factory** — an authorised factory agent can research, create, test, secure, package, submit and maintain plugins, with approval gates for consequential actions.

All three modes share the same product and plugin contracts. Standalone mode must continue to work if ATTOH integrations are unavailable.

## What exists in this repository today

| Capability | Repository evidence | Status |
|---|---|---|
| Claude Code marketplace entry | `plugins/amaya/.claude-plugin/marketplace.json` | Present; validate installation against current Claude Code |
| AMAYA plugin manifest | `plugins/amaya/.claude-plugin/plugin.json` | Present |
| UK company-formation skill | `plugins/amaya/skills/uk-company-formation/SKILL.md` | Present |
| Plugin verification script | `scripts/bot_verify.mjs` | Present; limited repository/pillar checks, not a full plugin security audit |
| Test runner | `scripts/test-runner.mjs` | Present; inspect and expand coverage before claiming product acceptance |
| Runtime manifest and notes | `runtime/manifest.json`, `runtime/README.md` | Descriptive scaffolding; not proof of a working hosted runtime |
| Snap module manifest | `snap_modules/manifest.json` | Present; declared modules must be reconciled against actual files |
| Supabase migration | `supabase_migrations/0001_sovereign_tenant_rls_baseline.sql` | Present; not proof of a live database connection or production RLS acceptance |
| Commercial marketplace, customer accounts, developer studio, billing, hosted runtime, SDK, MCP server, REST API and autonomous factory | No complete working product evidenced by the current repository inventory | Not yet implemented/verified here |

### Existing plugin

The current `amaya` plugin provides UK company-formation guidance. Keep it working and use it as the first compatibility fixture. Do not rewrite it merely to create the wider platform.

## ATTOH estate integration map

The estate is a source of reusable capabilities. AMAYA should **consume** these capabilities through stable, versioned interfaces; it must not copy their implementation or create competing infrastructure.

The status below is deliberately conservative. A repository or component existing is not the same as AMAYA being connected to it. Mark a connection **CONNECTED** only after a working end-to-end integration test has passed and its evidence is recorded.

| Estate capability | Known source / integration target | Intended use inside AMAYA | Current AMAYA connection status | Required proof |
|---|---|---|---|---|
| Application assembly and app generation | `ATTOH-DIGITAL/app-builder` — existing assembler, block generator, materialiser, deployment and security-gate code | Generate plugin companion apps, developer tools, marketplace surfaces and packaging workflows from existing parts | **READY TO INTEGRATE — not verified connected** | Identify callable API/MCP contracts, auth, version pin and a successful AMAYA-triggered assembly receipt |
| Reusable product parts / builder catalogue | App Builder's existing parts and builder-block catalogue; canonical inventory/register is the discovery source | Reuse existing UI, backend and workflow components rather than rebuilding them | **READY TO INTEGRATE — exact catalogue endpoint not yet verified** | Identify canonical catalogue, schema, version and a real component resolution test |
| MCP tool access | Existing estate MCP Tool Runner / approved MCP servers | Let AMAYA and its factory agent discover and invoke authorised estate capabilities | **READY TO INTEGRATE — AMAYA server not evidenced** | Tool discovery, permission checks, tenant context, call result and audit test |
| Agent execution and orchestration | Existing ATTOH agent runtime and agent registry | Run the AMAYA Factory Director and specialist production jobs | **READY TO INTEGRATE — owner agent currently unassigned in repository notes** | Register AMAYA agent, assign tools/permissions, run a complete job and record output |
| Security and release assurance | **Pharoah SENTRY** repository/product; App Builder security gate | Scan plugin packages, assess posture, produce release decisions and evidence | **READY TO INTEGRATE — no AMAYA integration evidenced** | Submit a sample plugin, receive a real result, verify fail-closed behaviour and approval gates |
| Identity and tenant services | Existing ATTOH authentication and tenant services | Optional ATTOH single sign-on and tenant context for embedded/partner deployments | **NOT CONNECTED / source contract to verify** | Document provider, OAuth/OIDC or token contract, tenant isolation and standalone identity fallback |
| Data persistence | Existing approved ATTOH data infrastructure; this repository contains a Supabase migration | Persist customers, developers, plugin metadata, versions, jobs, approvals and audit events | **NOT CONNECTED / migration only** | Choose the canonical production store, verify schema and RLS, migrations, backup and multi-instance tests |
| Billing and entitlements | Existing ATTOH Stripe / checkout components where available | Plugin purchases, subscriptions, entitlements, refunds and developer economics | **READY TO AUDIT — exact reusable source not yet verified** | Identify source implementation; test checkout, webhook signature, entitlement grant/revoke and reconciliation |
| Deployment | App Builder deployment engine and approved hosting infrastructure | Deploy AMAYA independently and deploy approved plugin services where required | **READY TO INTEGRATE — no AMAYA production deployment evidenced** | Successful staging deployment, health check, secrets handling and rollback |
| White-label and tenant branding | Existing ATTOH partner-skin / tenant configuration capabilities | Optional reseller-branded marketplaces and embedded catalogue surfaces | **READY TO AUDIT — no AMAYA connection evidenced** | Apply two distinct tenant brands without copying AMAYA code; verify isolation |
| Packaging and marketing | Packaging OS and MASON | Generate approved listings, release notes, screenshots, product videos and campaign packs | **READY TO INTEGRATE — no AMAYA publishing workflow evidenced** | Produce a version-bound asset pack from a tested plugin; keep external publishing approval-gated |
| Distribution | Distribution OS and approved channel adapters | Publish approved plugins to supported marketplaces and distribution channels | **READY TO INTEGRATE — no AMAYA publishing connection evidenced** | Demonstrate one approved channel adapter, status reconciliation and rollback/unpublish handling |
| Monitoring and operations | Existing estate logging, audit and operational monitoring | Monitor factory jobs, plugin health, failures, usage and release status | **READY TO AUDIT — no AMAYA operational integration evidenced** | Correlated job IDs, tenant-safe logs, alerts, health and incident/recovery test |

### Integration rules

- The table is a target architecture and audit register, **not a statement that these services are currently connected**.
- Before implementation, inspect the named source repository and find the real entry point, API/MCP tool, schema, version and tests. Do not infer endpoints or invent environment variables.
- Prefer existing estate components where they meet AMAYA's requirements. Extend them through their owning repositories rather than copying their code into AMAYA.
- AMAYA must retain its own product boundary, customer experience, data ownership model, documentation and standalone deployment path.
- ATTOH SSO, tenant provisioning, agent execution, billing and distribution are optional adapters. A customer must still be able to use AMAYA independently.
- Never pass secrets through plugin manifests, prompts, URLs, browser storage or logs.
- All cross-tenant access must be authorised server-side. Every plugin receives only declared, granted permissions.
- Plugin execution must be isolated and resource-limited. Untrusted plugin code must not execute inside the marketplace web process.
- External publication, payment/refund actions, permission escalation and destructive operations require explicit policy and approval gates.
- Pin integration versions and provide compatibility checks, rollback and deprecation handling.

## Target commercial product — remaining product work

These are product requirements, not claims of existing implementation.

### Customer marketplace
- Public catalogue, search, categories, plugin detail pages and verified listings.
- Customer registration, sign-in, account and organisation management.
- Purchase/subscription flow, entitlements, installation instructions and plugin library.
- Version history, update controls, support, refunds and cancellation handling.

### Developer studio
- Developer onboarding and organisation profiles.
- Plugin creation from a template or natural-language brief.
- Manifest editor, source/package upload, configuration and permission declaration.
- Local test harness, validation feedback, versioning and release submission.
- Review status, release notes, usage analytics and developer earnings where commercial terms support them.

### Plugin SDK and package contract
- Canonical, versioned manifest schema.
- Plugin lifecycle hooks and typed input/output contracts.
- Adapter interfaces for Claude Code, MCP, REST/API and other supported environments.
- Authentication and secret-handling guidance.
- Permission model, compatibility declarations and migration rules.
- SDK examples, starter templates, validation CLI and automated conformance tests.

### Runtime and security
- Isolated execution for plugins that contain executable code.
- Resource/time limits, network and filesystem policy, dependency controls and secret isolation.
- Static analysis, dependency and licence checks, manifest validation and runtime policy checks.
- Signed release artefacts and verifiable provenance.
- Certification levels backed by actual test evidence, not self-declared scores.
- Audit trails, kill switch, rollback and incident response.

### Autonomous Dark Factory
The AMAYA Factory Director should orchestrate specialist jobs for research, specification, generation, testing, security, packaging, documentation, release and maintenance.

For every job it must record:
- Request, owner and tenant.
- Specification and acceptance criteria.
- Source template/parts and exact versions used.
- Generated source and package hashes.
- Test and security results.
- Cost and resource consumption.
- Approval state and approving actor.
- Release version, destination and deployment result.
- Monitoring outcome and remediation history.

The agent may autonomously research, draft, build, test, scan and prepare releases within its permissions. Publishing, charging/refunding, granting elevated permissions and destructive actions remain approval-gated unless an explicitly authorised policy says otherwise.

## Recommended delivery sequence

| Priority | Deliverable | Acceptance evidence |
|---|---|---|
| P0 | Repository and estate dependency audit | Verified source map, contracts, versions and no invented endpoints |
| P0 | Canonical plugin manifest and SDK | Schema validation, example plugin and compatibility tests |
| P0 | Marketplace MVP and customer journey | Customer can register, discover and manage a test plugin |
| P0 | Secure plugin packaging and isolated execution model | Malicious/invalid package tests fail safely; no execution in web process |
| P1 | Developer studio and publishing workflow | Developer can create, validate, submit and version a plugin |
| P1 | MCP, CLI and REST adapters | Same authorised plugin operations work through each supported interface |
| P1 | Persistence, identity and billing | Multi-instance persistence, tenant isolation and payment/entitlement tests |
| P1 | SENTRY integration | Real scan result, fail-closed release gate and evidence record |
| P2 | App Builder and parts-catalogue integration | AMAYA invokes a pinned builder capability and receives a verified receipt |
| P2 | Factory Director agent | End-to-end request-to-tested-package workflow with audit and approvals |
| P2 | Distribution, MASON and monitoring | Approved release produces version-bound assets and monitored distribution |
| P3 | Production launch | Deployed customer journey, support, recovery, security and commercial acceptance |

## Development and verification

Start by recording the current default-branch commit and baseline test results. Then inspect each integration source before changing code.

For each integration, record the exact:
- Repository and commit.
- File/module or service entry point.
- API/MCP tool and schema.
- Authentication and permission requirements.
- Test command and result.
- AMAYA-side files changed.
- Remaining blocker.

Run the repository's existing checks, then add unit, integration, browser, security, tenant-isolation, package-conformance and end-to-end tests. A passing unit suite does not establish production readiness.

## Release status

| Release gate | Status |
|---|---|
| Existing Claude marketplace package | Present; revalidate |
| Existing formation skill | Present |
| Complete standalone commercial marketplace | Not yet evidenced |
| Developer studio and SDK | Not yet evidenced |
| Secure plugin runtime | Not yet evidenced |
| MCP / REST / CLI product interfaces | Not yet evidenced |
| Customer identity and billing | Not yet evidenced |
| Estate integrations | Planned; none should be labelled connected without proof |
| Autonomous Dark Factory | Not yet evidenced |
| Production deployment and acceptance | Not yet evidenced |

**Definition of done:** a customer can use AMAYA independently to discover, acquire, install and manage a plugin; a developer can create, test, certify and submit a plugin; the authorised factory agent can carry out the production lifecycle with traceable evidence and approval gates; and compatible ATTOH applications can optionally consume AMAYA through stable, documented, versioned interfaces.

---

Maintained by AMAYA. Estate integration is optional and must never be represented as live until verified.
