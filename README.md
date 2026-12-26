# AMAYA Plugins

<!-- GOLD-REPO-STATUS-20261226 START -->
## Current source and activation status — 26 December 2026

**Source inspected:** `main` at [`dd2d09d6729c`](https://github.com/ATTOH-DIGITAL/amaya-plugins/tree/dd2d09d6729cc1c522bc365e12ba8dc670da1d5b); complete tracked tree: 19 paths, 3 non-vendored source files, 0 test file paths (not test execution), 10 Markdown paths. Existing historical content is retained.

**Current activation:** This is a source inventory only. Hosting and runtime execution have not been independently checked in this pass.

**Runtime/source manifests:** `package.json`  
**Deployment definitions:** No standard manifest found in the complete source tree.

| Canonical pillar path | Source evidence |
|---|---|
| P1 docs/ | present |
| P2 runtime/ | present |
| P3 snap_modules/manifest.json | present |
| P4 supabase_migrations/ | present |
| P5 scripts/bot_verify.mjs | present |

**Remaining acceptance:** Check the existing run and deployment instructions against actual tests; distinguish layout presence from runtime acceptance. This source pass does not certify every Markdown claim, deployed runtime or customer outcome.
<!-- GOLD-REPO-STATUS-20261226 END -->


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

## Existing estate assets — verified source locations

The following capabilities already exist in the estate. AMAYA's first step is to use these existing surfaces and configurations, not to commission replacements.

| Existing capability | Verified source | What AMAYA should use | Evidence / boundary |
|---|---|---|---|
| Central agent/plugin marketplace | `ATTOH-DIGITAL/sme-growth-team/_core/agents-v2/.claude-plugin/marketplace.json` | Existing Claude/Cowork marketplace and its agent/vertical plugin catalogue | The marketplace is named `brg-agents`; AMAYA's own marketplace remains separately installable. AMAYA is not currently listed in that central manifest. |
| Plugin creation and skill authoring | `_core/agents-v2/plugins/vertical-plugins/_meta/commands/new-plugin.md`, `new-skill.md`, and `_meta/skills/create-brg-plugin/SKILL.md` | Existing plugin/skill authoring workflow and validation | This already scaffolds agent-plugin and vertical-plugin structures and registers them in the central marketplace. Use it to manage existing AMAYA assets; do not create a duplicate authoring framework. |
| Agent definitions and specialist roles | `_core/agents-v2/plugins/agent-plugins/` | Existing named agents and their canonical prompts | Current main-branch tree scan: 26 agent plugin manifests and 27 agent prompt files. This is source inventory, not proof every agent is switched on. |
| Vertical skills and MCP declarations | `_core/agents-v2/plugins/vertical-plugins/` | Existing reusable skill families and declared MCP connectors | Current main-branch tree scan: 12 vertical `.mcp.json` files, 12 vertical plugin manifests and 377 `SKILL.md` files within agents-v2 (including vendored copies). |
| Managed-agent packaging | `_core/agents-v2/managed-agent-cookbooks/` | Existing agent deployment recipes where the corresponding runtime is approved | Current main-branch tree scan: 22 `agent.yaml` cookbooks. A cookbook file is not proof of a deployed managed agent. |
| Agent model routing | `_core/agents-v2/scripts/run-agent.py` and each agent's `*.runtime.json` | Existing LiteLLM task/model routing | The script describes a single draft-only LLM task dispatch. It is not, by itself, the full tool-using autonomous runtime. |
| Model gateway | `_ops/litellm-gateway/` including `config.yaml`, `README.md`, `PRODUCT-ROUTING-MAP.md` | Existing model aliases, provider routing and cost controls | Live health, credentials and active route configuration must be checked before AMAYA relies on a particular model. |
| Governed MCP execution | `_ops/mcp-tool-runner/` including `app.py`, `runner.py`, `policy.py`, `config/tool-runner.registry.json` | Existing authenticated, policy-enforced MCP execution for its approved read-only tools | The checked registry exposes only `fetch` and `accounting`; it is read-only. Do not treat it as a general plugin code-execution or publishing runtime. |
| Agent gateway and interface routing | `_core/agent-gateway/brg-agent-gateway.mjs` and its `agent-mesh.mjs` dependency | Existing gateway entry point for supported surfaces and agent/door routing | Code declares dot, onepane, voice, Telegram, phone, API and CLI surfaces. Runtime health and correct AMAYA tenant/caller binding still need a live check. |
| Existing Dark Factory orchestration | `_core/ops-control/ops/dark_factory_orchestrator.py` and `dark_factory_scoreboard.py` | Reuse only the capabilities that have passed live proof | The checked orchestrator explicitly labels its pipeline simulation-only and refuses live certification. Do not use its simulation receipt as proof of a real build, deployment or payment. |
| Product/parts catalogue | Live `builder_blocks`, `product_parts`, `partner_component_binding`, and `mv_block_substrate` in the canonical estate register | Resolve and reuse existing parts by capability description and source path | Follow `_core/system/REGISTER-HOW-TO-READ-IT.md`: `verified_by_probe is not true` means unjoined/unchecked, not unbuilt. Use `register_coverage(ARRAY[...])` and substrate evidence before declaring a gap. |
| App assembly | Existing App Builder repository and its assembler/materialiser/deployment interfaces | Use existing assembly and deployment surfaces for AMAYA packaging where the actual callable contract is verified | Do not assume a source file means a deployed endpoint; identify and call the existing interface. |
| Security assurance | Pharoah SENTRY (as supplied in the current project handoff) | Submit AMAYA packages through SENTRY's existing posture, gate and audit interfaces | SENTRY's database persistence and Cloudflare gateway deployment were identified as outstanding in its handoff. Do not mark those paths connected until live proof. |
| Creative and release distribution | Existing MASON, Packaging OS and Distribution OS | Prepare product listings, release notes, screenshots and channel-specific campaign assets | MASON prepares; publication remains behind the existing approval and publisher gates. |

### What this means for AMAYA

- The estate already has a plugin/skill marketplace pattern, plugin-authoring commands, agent definitions, vertical skill libraries, MCP declarations, a model gateway, an MCP execution gateway, an agent gateway, a parts register and a Dark Factory codebase.
- AMAYA should use those existing assets as its operating machinery. Do not create another agent fleet, model gateway, MCP runner, plugin scaffold, parts catalogue or generic orchestrator.
- The standalone AMAYA Claude marketplace package remains its own customer-facing product entry point. Its relationship to the central `brg-agents` marketplace is a registration/distribution decision, not a reason to duplicate the package.
- The existing MCP Tool Runner is read-only; the existing Dark Factory orchestrator is simulation-only. Those limitations must be respected rather than papered over with optimistic status labels.
- Any integration status must be based on a real invocation and returned evidence. If a capability is already available through an existing approved interface, configure and invoke it; do not create a replacement.

## AMAYA's existing operating control plane — use this, do not build another

The ATTOH estate already contains the AMAYA Founder OS and AMAYA Foundry consoles. These are the operating surfaces for the product and its agent-run production line.

| Existing surface | Canonical source in ATTOH-DIGITAL/sme-growth-team | Existing purpose | How AMAYA Plugins uses it |
|---|---|---|---|
| AMAYA Founder OS / command centre | _web/portal-netlify/amaya-os.html | Founder instruction form, office board, decisions/exceptions, estate view and console navigation | Use as the founder control surface for AMAYA product instructions and returned results |
| AMAYA Foundry / factory floor | _web/portal-netlify/amaya-factory.html and js/csp-inline/amaya-factory-inline.js | Eight stations: Origination, Formation, Build, Funding, Operation, Quality, Rollout and Delivery; floor telemetry and business/department work tracking | Treat the eight existing stations as AMAYA's production workflow; do not create another factory |
| AMAYA Agents console | _web/portal-netlify/amaya-agents.html and js/csp-inline/amaya-agents-inline.js | Agent roster, queue work, management team, production house, sales floor and run status | Use existing agent and queue records; do not create a new AMAYA agent fleet |
| Shared AMAYA Founder OS data loader | _web/portal-netlify/js/amaya-os-live.js | Authenticated reads through /api/founder-os-rpc, with strict response validation and explicit unavailable states | Use the existing founder session and live data contracts; never invent local status or stale fallback counts |
| Office instruction / evidence flow | _web/portal-netlify/agent-office.js, portal-brain.js and the existing office register | Founder-authenticated office reads and instruction/return evidence | Route AMAYA product work through the existing MAYA/HANNIBAL office path |
| Existing production owners | _core/agents-v2/plugins/agent-plugins/hannibal/agents/hannibal.md, mason/agents/mason.md, plus the registered specialist agents | HANNIBAL coordinates and checks delivery; MAYA returns instructions/results; MASON owns creative production and routes approved work | Reuse the current owners and their permissions. Do not invent an AMAYA Factory Director agent. |

### Operating rule

- HANNIBAL coordinates delivery; MAYA returns the result with evidence. The AMAYA Foundry page states this directly.
- Use the existing eight production stations and current office queue. Treat each station as a route through existing tools and agents, not a request to create eight services.
- Use the existing founder_os_overview / founder OS RPC and office-register data contracts. The Foundry UI already distinguishes fixed station descriptions from live telemetry.
- The agents console explicitly reports unavailable sources rather than fabricating zeros. Preserve that behaviour.
- MASON uses the existing creative applications, Packaging OS and Distribution OS. Publication remains behind the existing approval gate.
- The separate Python dark_factory_orchestrator.py found under _core/ops-control/ops/ is explicitly simulation-only and cannot certify live work. Do not confuse that simulation with the existing AMAYA Foundry console or treat its simulation receipts as production evidence.
- The existing _ops/mcp-tool-runner is a bounded read-only gateway for its approved tools; it is not the general write/publish runtime. Use the existing authorised office/agent gateway and each owning system's approved interface for actions.

### Tonight's no-build operating sequence

1. Open AMAYA Founder OS and use its existing founder-authenticated office instruction route.
2. Route the AMAYA Plugins task through the existing MAYA/HANNIBAL path and assign only already-enabled specialist capabilities.
3. Use the existing plugin authoring/marketplace assets under _core/agents-v2; keep the current AMAYA Claude marketplace package intact.
4. Use the existing App Builder/parts catalogue, SENTRY, model gateway, deployment, Packaging OS and Distribution OS only through their already-approved interfaces.
5. Check each result in the existing Foundry/Agents consoles and retain the actual source revision, run result, approval and deployment evidence.
6. If an existing connection is switched off or lacks permission, report the exact existing control/permission that needs enabling. Do not replace it with new code or another service.

**This is an activation and routing exercise, not a build programme.**

## Live estate activation evidence — 20 December 2026

Read-only checks were run against the current estate project `lwdyavegznmiyxbetfkn` and the current `sme-growth-team/main` source. This is a point-in-time operational snapshot, not a guarantee of continued health.

### AMAYA work is already present in the office registry

The existing workflow registry already contains AMAYA-related work owned by current agents:

| Existing workflow | Owner | Current registry state | Existing purpose |
|---|---|---|---|
| `office:mason:amayaholdings:content-draft` | MASON | Active | AMAYA content drafts; approval before sending |
| `office:otto:amaya:funding-match-report` | OTTO | Active | Funding match report |
| `office:sterling:amaya:tax-and-compliance-health-report` | STERLING | Active | Tax and compliance report |
| `office:zara:amaya:companies-house-compliance-register` | ZARA | Active | Companies House monitoring |
| `office:beacon:amayaholdings:traffic-and-measurement-report` | BEACON | Active | Traffic and measurement |
| `office:maya:amayaholdings:front-door-reply-drafts` | MAYA | Active | Front-door reply drafts |
| `office:reception:amayaholdings:front-door-triage-register` | RECEPTION | Active | Front-door triage |
| `office:site:outreach:amayaholdings.co.uk` | MASON | One-off | Site outreach draft |
| `office:site:page:amayaholdings.co.uk` | MASON | One-off | Site page draft |

This means AMAYA already has registered work routes through the existing office. Do not create replacement jobs or a new AMAYA agent for these functions.

### Existing control-plane state

| Control / runtime | Read-only result | Meaning |
|---|---|---|
| `founder_os_config.autonomy_master_enabled` | true | Master autonomy setting is enabled |
| `fleet_switch.enabled` | true | Fleet switch is enabled |
| `agent_office.workers_ai_ready` | true | Workers AI readiness flag has a recorded successful probe |
| `agent_runtime_binding` | 212 rows: 208 edge, 4 pg_cron | Existing runtime bindings are present |
| `agent_runtime_contract` | 96 rows, 0 complete | Runtime contracts are not fully evidenced |
| `agent_heartbeat` | 76 rows: 63 healthy, 13 degraded | Fleet is active but not entirely healthy |

### Current blockers are runtime/permission state, not missing product architecture

At the time of the check, the core office agents reported:

- HANNIBAL — degraded: portal-bridge seat expired.
- MAYA — degraded: office intake hit its budget ceiling.
- MASON — degraded: gateway timeout/network on a content-draft route.
- PERCY — degraded: gateway timeout/network on procurement review.

The runtime contracts for HANNIBAL, MAYA, MASON, OTTO and PERCY have tool registrations, but still record gaps such as unverified OS assembly links, missing tool-execution proof, and missing data/memory scopes. Tool registration alone does not grant permission.

**Therefore:** the fleet and autonomy controls are enabled and AMAYA's work routes exist, but full unattended AMAYA operation is not yet proven. The immediate work is to restore the existing HANNIBAL/MAYA/MASON routes and complete the existing agents' runtime contracts using verified permissions and evidence. This is configuration, credentials/seat health and operational acceptance — not a new software build.

### No-build acceptance for AMAYA

1. Use the existing AMAYA Founder OS and Foundry pages.
2. Keep the existing AMAYA workflow registrations and owners.
3. Restore the existing HANNIBAL, MAYA and MASON routes.
4. Verify each required agent's toolbelt, data scope, memory scope, runbook and live execution proof.
5. Route AMAYA plugin/marketplace work through existing plugin-authoring and builder capabilities.
6. Verify the security gate through SENTRY's existing interfaces.
7. Verify deployment and distribution through existing approved services.
8. Close only when the Foundry shows a real run, returned result, approval where required and deployment evidence.

No new agent, database, gateway, marketplace framework or Dark Factory orchestrator is authorised or required for this activation pass.

## AMAYA product acceptance — reuse existing implementations first

The following describes what the finished commercial product must do. It is **not** a new build list. For every item, first locate the existing working implementation anywhere in the ATTOH estate, record its canonical source and connect AMAYA to it. Mark a genuine gap only after checking the relevant repositories, live services and registered parts. Do not recreate an existing capability.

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

## No-build activation sequence

| Order | Action | Acceptance evidence |
|---|---|---|
| 1 | Find and reuse the existing implementation for each AMAYA product capability | Canonical source repository, files, service and owner recorded |
| 2 | Keep the current AMAYA marketplace package and formation skill intact | Existing Claude marketplace install and skill validation pass |
| 3 | Route AMAYA work through the existing Founder OS, Foundry and office queue | Existing MAYA/HANNIBAL instruction and returned-result path works |
| 4 | Use the existing plugin/skill authoring, App Builder and parts catalogue | An existing approved capability is discovered and invoked; no duplicate is created |
| 5 | Use SENTRY, existing authentication, data, billing and deployment services | Each existing service passes its live health and permission checks |
| 6 | Use MASON, Packaging OS and Distribution OS for approved launch assets | Version-bound campaign pack and distribution draft are returned for approval |
| 7 | Restore current degraded agent routes and complete runtime evidence | HANNIBAL, MAYA and MASON healthy; relevant runtime contracts complete and execution receipts recorded |
| 8 | Accept AMAYA as operational | Real end-to-end job, saved result, approval where required and deployment evidence |

Do not create a new agent, service, database, gateway, SDK, runtime or orchestrator during this activation pass. If a capability cannot be reached, identify the existing route, permission, credential, budget or health fault and restore it.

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
