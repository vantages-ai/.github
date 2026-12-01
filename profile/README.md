# Vantages Applied AI -- VOS & Acta CMS

> **Your AI can write. Only a human can publish.**  
> **A license to run AI that revokes itself -- Review Before Apply.**  
> Continuous AI governance evidence infrastructure, regulation-mapped Cookbook remediation, and self-revoking Living Passports across **EU AI Act**, **US NIST AI RMF**, and **ISO/IEC 42001**.

[![VOS Acta Showcase](https://img.shields.io/badge/VOS_Acta-Live_Showcase-f6821f?style=flat-square)](https://vantages.app/showcase)
[![Free Endpoint Scan](https://img.shields.io/badge/Free_Scan-%2Fscan-111827?style=flat-square)](https://vantages.app/scan)
[![EmDash Store Plugin](https://img.shields.io/badge/EmDash_Store-%40vantages%2Facta--seals-111827?style=flat-square)](https://vantages.app/plugins/acta-seals)
[![Live Cookbook & Bot](https://img.shields.io/badge/Cookbook-60_Recipes-111827?style=flat-square)](https://vantages.app/docs/category/recipe)

---

## Core Architecture: Single EmDash CMS Origin (`vantages.app`) + Cloudflare Edge

**Vantages Sovereign OS (VOS)** and **Acta CMS** operate from a single active **EmDash CMS** web origin at **[`https://vantages.app`](https://vantages.app)** (`Astro` + **Cloudflare Kumo UI** + `D1` + `R2` + **Workers**), supported by headless API/MCP/verifier workers (`mcp.aiacts.app`, `search.aiacts.app`, `sigil.aiacts.app`):

- **Front Door, Scanner & Diagnostics:** [`vantages.app/scan`](https://vantages.app/scan) (1-Click AI Readiness Scan), [`vantages.app/pages/evidence-review-48h`](https://vantages.app/pages/evidence-review-48h) (48h Evidence Review), and [`vantages.app/calculators`](https://vantages.app/calculators) (Interactive Governance Calculators).
- **Showcases, Registry & Remediation:** [`vantages.app/showcase`](https://vantages.app/showcase) (Living Passports & Badges), [`vantages.app/plugins/acta-seals`](https://vantages.app/plugins/acta-seals) (EmDash Store Plugin), [`vantages.app/listings`](https://vantages.app/listings) (AI Governance Catalogs), [`vantages.app/docs/category/recipe`](https://vantages.app/docs/category/recipe) (60 Cookbook Recipes), and [`vantages.app/bot`](https://vantages.app/bot) (Remediation Signal Board).
- **Verification Ledger, Courses & Enterprise:** [`vantages.app/governance`](https://vantages.app/governance) & [`vantages.app/governance/signals`](https://vantages.app/governance/signals) (Public Evidence Ledger & Signals), [`vantages.app/courses`](https://vantages.app/courses) (AI Steward Training), and [`vantages.app/enterprise`](https://vantages.app/enterprise) (Enterprise Multi-Branch Deployment).
- **Headless Backend APIs (Machine-to-Machine):** `mcp.aiacts.app`, `search.aiacts.app`, `sigil.aiacts.app` (Edge MCP, AI Search, and SVG Badge Signing). Satellite zones resolve back to canonical `https://vantages.app` edge routes.

---

## Official Public Artifacts (`Open-Source Site Kit` + `EmDash Store Wedge`)

To separate confidential Chamber operations from transparent public verification, **Vantages Applied AI** maintains one official public starter repository and one official EmDash Store registry plugin:

| Artifact | What It Is | Who It Is For | Key Capabilities |
| :--- | :--- | :--- | :--- |
| **[`vantages-ai/governance-evidence`](https://github.com/vantages-ai/governance-evidence)** *(Public Template)* | **Open-Source Evidence Dossier & GitHub Site Kit.** | **AI Deployers, CTOs, DPOs & Platform Engineers** preparing systems for Article 14 oversight and audit readiness. | `agent.json`, `gbom.json`, `.well-known/poppy.json`, EU AI Act Annex IV & Art. 9 templates, Art. 14 signoff logs, JSON Schemas, and zero-dependency **`checks 7/7`** GitHub Actions CI. |
| **[`@vantages/acta-seals`](https://vantages.app/plugins/acta-seals)** *(EmDash Store `r_wrlaqngqttpwu6wv`)* | **First-Party EmDash Registry Plugin.** | **Self-Hosted EmDash CMS & Enterprise Teams** enforcing **Acta Gate** and cryptographic seals. | `Role.CONTRIBUTOR = 20` draft-only **Acta Gate** anti-self-approval hold, `emsk_*` license & corpus hydration, Dual PQC Counter-Seal triggers, and fail-closed `VOIDED_ON_DRIFT` enforcement. |

---

## Closed-Loop Lifecycle (`Prove -> Remediate -> Enforce`)

```text
  1. PROVE (Free Endpoint Scan & 7/7 CI Gate)
     Run a diagnostic at https://vantages.app/scan
     and clone vantages-ai/governance-evidence ("Use this template") for checks 7/7.
                                      |
                                      v
  2. REMEDIATE (60 Regulation-Mapped Cookbook Recipes)
     Map missing controls (Art. 14 oversight, /.well-known/poppy.json, Annex IV)
     using the 60 Cookbook Recipes at https://vantages.app/docs/category/recipe
     and track remediation signals at https://vantages.app/bot.
                                      |
                                      v
  3. ENFORCE & KEEP PROVING (Human Oversight -> Self-Revoking Living Passport)
     Submit your dossier for 48h Evidence Review (https://vantages.app/pages/evidence-review-48h).
     Accredited Chamber review (Article 14, Role >= 40) issues a PQC-countersigned
     Living Passport & dynamic Sigil badge. Any unreviewed manifest drift switches
     fail-closed to VOIDED_ON_DRIFT until human re-review restores green status.
```

---

## Canonical 4-Tier Acta CMS Ladder (`1 EUR = 100 VOS Credits`)

1. **`Acta CMS Starter` (`0 EUR` / `100 trial credits`):**
   - Open-source [`vantages-ai/governance-evidence`](https://github.com/vantages-ai/governance-evidence) template (`checks 7/7`) + [`@vantages/acta-seals`](https://vantages.app/plugins/acta-seals) plugin (`Acta Gate` Role 20 anti-self-approval hold) + public `/scan` + 60 regulation-mapped Cookbook Recipes (`/docs/category/recipe`).
2. **`Acta CMS Room` (`850 EUR` one-time / `8,500 Credits`):**
   - Asynchronous **48h AIActs Evidence Review** (`E1..E6` docket) for direct teams at [`https://vantages.app/pages/evidence-review-48h`](https://vantages.app/pages/evidence-review-48h), including Article 14 human oversight (`Role >= 40`), explicit `NOT_CHECKED` boundary disclosure, RFC 8785 Evidence Pack, and Dual PQC Counter-Seal (`Ed25519 + NIST FIPS 204 ML-DSA-65`).
3. **`Acta CMS Chamber` (`2,485 EUR` / `90-day Pilot` / `24,850 Credits`):**
   - Exclusively for **Accredited Partner Audit & Legal Firms** (`Role 40`, W3C `did:web` Chamber identity, multi-client oversight queues, `3x` AI Steward `CERT-2` seats at `/courses`, and partner attribution).
4. **`Acta CMS Enterprise` (`4,985 EUR/yr` / `49,850 Credits`):**
   - Multi-branch organizations via Managed Multi-Branch Hosting or Self-Hosted EmDash CMS + `@vantages/acta-seals` (`emsk_ent_*` corpus hydration across listings, Cookbook recipes, Art. 4 courses, and remote PQC/MCP/`x402` APIs) at [`https://vantages.app/enterprise`](https://vantages.app/enterprise).

---

## Disclosure & Accountability

- **Works without:** External third-party wallets or mandatory public GitHub mirroring (shared `Acta Rooms` operate natively on VOS D1 with tamper-evident RFC 8785 receipts verified free of charge on [`https://vantages.app/governance`](https://vantages.app/governance)).
- **Optional:** Linking a repository created from [`vantages-ai/governance-evidence`](https://github.com/vantages-ai/governance-evidence) enables GitHub Actions `checks 7/7` tracking and automated Cookbook remediation workflows on [`https://vantages.app/bot`](https://vantages.app/bot).
- **Requires:** Explicit Article 14 human steward approval (`Role >= 40`) prior to publishing governance records, merging remediation PRs, or issuing/restoring a Living Passport seal.

> **Non-Legal Attestation Notice:** VOS supports governance, evidence, and audit-readiness workflows. It is not legal advice and does not certify compliance by itself. VOS SEALs are verifiable evidence receipts for eligible governance actions, not legal certifications or guarantees of regulatory approval. Humans remain accountable for final decisions, submissions, and legal interpretations.  
> **Stewardship:** `Ioan Ciprian Popa | Managing Partner / Chief Compliance Architect` (`hello@vantages.app`)
