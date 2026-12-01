# Contributing to `vantages-ai` Public Repositories

Thank you for contributing to the **Vantages Applied AI** (**VOS & Acta CMS**) public governance ecosystem.

## Governance & Contribution Rules

1. **Public Repository Scope:**
   - [`vantages-ai/governance-evidence`](https://github.com/vantages-ai/governance-evidence): Open-source starter evidence template repository and GitHub Site Kit for AI deployers (`checks 7/7`).
   - [`@vantages/acta-seals`](https://vantages.app/plugins/acta-seals): Official EmDash Store registry plugin (`r_wrlaqngqttpwu6wv`) implementing **Acta Gate** and cryptographic seals.
2. **Mandatory Verification Gate Before PR Review:**
   - For `governance-evidence`: `node scripts/verify-governance-evidence.mjs` must report `7/7 PASS`.
3. **Article 14 Human Oversight & Zero Autonomous Merge:**
   - Automated bots (`@acta-remix` / `emdash-bot`) and Contributor agents (`Role.CONTRIBUTOR = 20`) never self-merge Pull Requests, publish unreviewed content, or restore revoked seals.
   - Every remediation Pull Request requires explicit human reviewer verification (`Role >= 40`) and accurate `NOT_CHECKED` negative-fact disclosures.
4. **English SSoT & Safe Claims:**
   - All public documentation and templates must use 7-bit ASCII English and include non-legal attestation notices (process attestation only, not legal certification).
