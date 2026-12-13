# AMAYA Plugins

Engine: Formations and corporate services OS (ATTOH) · Skins: Incorpwise (own Stripe)

<!-- STATUS-BLOCK --> **Status** (2026-12-13, reconciled to PLAN/REPO-CONSOLIDATION.tsv row 67 and live probes; live list ATTOH-DIGITAL/brg-operations#5138)
- What it is: AMAYA Plugins: plugin marketplace (/plugin marketplace add ATTOH-DIGITAL/amaya-plugins) with UK business-formation and SME-operations skills.
- Serves: Formations and corporate services OS (Incorpwise); plan home: Distribution channel: Claude Code plugin marketplace for formation and SME skills (lead-gen to Incorpwise). Owner: Craig (ATTOH); the code is ATTOH's.
- Own site on this OS: none yet in PLAN/businesses/INDEX.md; this repo reaches customers through the door named in the plan row below.
- Live host of this repo: none yet. Route (plan row): Already deployed: GitHub-hosted marketplace.
- State: GOING LIVE. Next step: add as a channel row in partner packs; keep skills pointing to incorpwise.co.uk.
- Agents and lanes (plan row): HANNIBAL (OS assembly) + codex lane (deploy).
- DB: lwdyavegznmiyxbetfkn only; never the paused project ofcjggvruhwhaqthdwxa (CLAUDE.md doctrine, 13 Dec 2026).
- Hosting: provider-neutral (Azure Container Apps, Google Cloud Run or Cloudflare, chosen per platform, client and cell); schedules on Workers cron, Supabase pg_cron/edge or JEV; GitHub Actions is off, so checks run locally; n8n is legacy; Railway and Netlify are retired.

A Claude Code plugin marketplace from **AMAYA Holdings** — practical UK business-formation and SME-operations skills for founders and builders.

## Add the marketplace

```
/plugin marketplace add ATTOH-DIGITAL/amaya-plugins
```

Then browse and install:

```
/plugin install amaya@amaya
```

## Plugins

| Plugin | Description |
|--------|-------------|
| **amaya** | UK company formation guidance — choose the right structure, incorporate correctly, and stay compliant after day one. |

## Principles

- **Genuinely useful, public-safe.** Every skill is accurate general guidance — no internal strategy, no credentials, no telemetry, no network calls. Just Markdown.
- **Information, not advice.** Verify current fees, thresholds, and deadlines on GOV.UK; check your own situation with a qualified professional.

## Develop / test locally

```
claude --plugin-dir ./plugins/amaya
claude plugin validate
```

---
Maintained by [AMAYA Holdings](https://amayaholdings.co.uk).

## Office agents

<!-- office-agents-section: generated 2026-10-28 from register reads (builder_blocks, product_parts) and this repo's git tree; ledger task d5583ba1-530c-4a55-b38f-fd19563cb83a -->

**Owner agent:** UNASSIGNED (no register row, checked 2026-10-28)

**How to call** (entries below are files that exist in this repo; no hosted URL is claimed here):

- Verify entry: `node scripts/bot_verify.mjs` (pillar check) and `npm test` (smoke checks, `scripts/test-runner.mjs`, added in this PR)
- Note: `plugin_manifest_auditor.mjs` is declared as the manifest's primary_module but is not on disk in this repo.
- Note: no callable module, function, worker or workflow exists in this repo tree yet; only the verify entry above is callable.

Example call:

```bash
node scripts/bot_verify.mjs
```
