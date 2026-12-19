# AMAYA Plugins

Engine: Formations and corporate services OS (ATTOH) · Skins: Incorpwise (own Stripe)
Station: 3 REACH & CLOSE · Platform: Formations and corporate services OS · OS: Formations and corporate services OS
State: BUILT not deployed (no live URL for this repo; nothing probed)
Runs on: none (no deploy target found in repo) · DB: lwdyavegznmiyxbetfkn (never ofcjggvruhwhaqthdwxa)
Owner: ATTOH 100%

What it does: AMAYA Plugins: plugin marketplace (/plugin marketplace add ATTOH-DIGITAL/amaya-plugins) with UK business-formation and SME-operations skills.
Why it exists: first commit 9e91b7e on 2026-06-07: "feat(amaya): clean AMAYA plugin marketplace + uk-company-formation skill" (WHY-EACH-SYSTEM-20261213)
Don't rebuild: this repo's own code (top folders: `docs/`, `plugins/`, `runtime/`, `scripts/`, `snap_modules/`, `supabase_migrations/`); check builder_blocks and Related before building anything like it
Related: none recorded in REPO-REGISTER or ONE-HOME-MAP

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


## Status and next step

- Next step: add as a channel row in partner packs; keep skills pointing to incorpwise.co.uk.
- Agents and lanes: HANNIBAL (OS assembly) + codex lane (deploy).
- Own site on this OS: none yet in PLAN/businesses/INDEX.md; this repo reaches customers through the door named in the plan row below.
- Earlier plan host (probed 2026-12-13: not serving the app): none yet. Route (plan row): Already deployed: GitHub-hosted marketplace.
