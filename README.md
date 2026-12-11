# IaaP Guard™

> **IaaS is what you buy. Infrastructure-as-a-Product is what you build. IaaP Guard helps teams keep building it that way.**

**Get architecture findings in your GitHub PR without maintaining another scanner.**

IaaP Guard is a hosted GitHub App for deterministic Infrastructure-as-a-Product architecture review, advisory PR-base Evidence Continuity, and trusted multi-repository product assessment—delivered directly as a pull-request Check with no workflow YAML to maintain per repository and no self-hosted scanner to operate.

## Use IaaP Guard

Install the hosted App from [github.com/apps/iaap-guard](https://github.com/apps/iaap-guard). The App may also be discovered and installed through its GitHub Marketplace presence. Marketplace is an adoption surface for the same bounded hosted App; it does not add billing, monetization, automatic-update consent, production qualification, or additional authority.

For supported pull-request events, the App publishes the `IaaP Guard / Architecture` Check with:

- an architecture conclusion and coverage score;
- normalized findings, bounded recommendations, and a structured remediation checklist;
- advisory PR-base Evidence Continuity;
- trusted multi-repository product context when reciprocal product scope is configured; and
- immutable repository and revision evidence.

The App requires only repository metadata read, contents read, pull-request read, and checks read/write permissions. It does not request repository content-write, merge, workflow-administration, customer-cloud, provisioning, remediation, exception, or risk-acceptance authority.

Read [adoption prerequisites](docs/ADOPTION-PREREQUISITES.md), [customer update lifecycle](docs/CUSTOMER-UPDATES.md), [known limits](docs/KNOWN-LIMITS.md), [environment compatibility Q&A](docs/ENVIRONMENT-COMPATIBILITY-QA.md), [production readiness and operations Q&A](docs/PRODUCTION-READINESS-QA.md), and [support guidance](docs/SUPPORT.md) before the first live evaluation or production-qualification decision.

For the minimum trusted cloud-foundation starting point, readiness gates, responsibilities, and Composite AI's bounded advisory role, use the [authoritative IaaP Bootstrap and Foundation Readiness package](https://github.com/InfrastructureProductWorks/ai-powered-infrastructure-as-a-product/tree/main/docs/bootstrap-foundation-readiness). It is upstream guidance and does not add foundation-readiness rules, cloud access, provisioning, approval, or risk-acceptance authority to Guard V1.

## Example PR walkthrough (sanitized)

The example below illustrates one sanitized pull request moving from first finding to corrected result under public ruleset `iaap-guard/v0.1.2` and scoring `coverage/v1` (illustrative synthetic example; not customer data or a production deployment claim).

1. **First finding (Commit 1):** A pull request adds low-level platform fields (`providerConfigRef` and `deletionPolicy`) directly into a consumer-facing Backstage `Template`:
   - `IaaP Guard / Architecture — FAIL` · score **`83`** · findings **`2`** (`FAIL IAP-P001` exposing implementation machinery, `FAIL IAP-P002` exposing consumer-selectable lifecycle policy)
   - Inline recommendations and a structured remediation checklist point directly to the offending lines in `templates/payments-environment/template.yaml`
   - Advisory PR-base Evidence Continuity reports **`REVIEW REQUIRED`** (`guard_material_change_detected`, `2 introduced / 0 resolved`)
2. **Corrected result (Commit 2):** The author removes the two implementation fields so the consumer contract keeps only product-level inputs (`environment`, `region`, `owner`, `costCenter`):
   - `IaaP Guard / Architecture — PASS` · score **`100`** · findings **`0`**
   - Advisory PR-base Evidence Continuity reports **`SUPPORTED`** (`no_guard_material_change_detected`, `0 introduced / 0 resolved` against the PR base)

## Composite Action retired

The former public composite Action is retired. New and current integrations should use the hosted GitHub App.

Historical commits and immutable tags remain available for users already pinned to them, but they are not the supported delivery path and do not receive current product or security updates. The current `main` branch contains neither `action.yml` nor `action.yaml`, so workflows must migrate to the hosted App instead of using `SAABOLImpactVenture/iaap-guard@main`.

## Public repository scope

This repository is the public product, adoption, interface, and assurance surface. It contains:

- installation and adoption documentation;
- public schemas and interface contracts;
- architecture and authority boundaries;
- synthetic and historical validation evidence;
- security and support policies; and
- explicit Action-retirement and hosted-App migration guidance.

The hosted evaluation engine, rule implementation, GitHub App runtime, AWS deployment assets, internal fixtures, and regression tests are maintained privately.

No Git history was rewritten during this transition. Previously published commits remain part of repository history. Current and future publication follows the [Public Publication Boundary](docs/PUBLICATION-BOUNDARY.md), which favors sanitized assurance evidence over private implementation or raw operational detail.

## Product model

Application developers should consume standard infrastructure outcomes through a storefront such as Backstage instead of assembling raw cloud ingredients.

<p align="center">
  <img src="docs/assets/showcase/iaap-drive-thru-product-model.webp" alt="Developers order standard infrastructure products while Guard evaluates the product and evidence behind them" width="1100"/>
</p>

Useful product evidence centers developer outcomes: time to provision, product health, diagnosis and restoration time, adoption, exception rate, and Developer NPS.

<p align="center">
  <img src="docs/assets/showcase/iaap-developer-outcomes.webp" alt="Measure the developer experience, not infrastructure engineering activity" width="1100"/>
</p>

## Proven evidence

- [Live multi-repository federation acceptance](https://github.com/InfrastructureProductWorks/ai-powered-infrastructure-as-a-product/blob/main/artifacts/phase-12/live-federation-acceptance.json)
- [Live PR-base Evidence Continuity acceptance](https://github.com/InfrastructureProductWorks/ai-powered-infrastructure-as-a-product/blob/main/artifacts/phase-14/live-acceptance.json)
- [Private-runtime cutover acceptance PR](https://github.com/InfrastructureProductWorks/ai-powered-infrastructure-as-a-product/pull/133), closed unmerged after PASS 100 / SUPPORTED Check Run `95901157382`
- [Current WARNING and FAIL publication probe](https://github.com/InfrastructureProductWorks/ai-powered-infrastructure-as-a-product/pull/133), closed unmerged after neutral Check Run `99733468182` and failure Check Run `99733893114`
- [Public claim-to-evidence ledger](docs/ASSURANCE-EVIDENCE.md), including explicit alarm, logging, concurrency, rollback, and adopter-validation limits

## Authority boundary

IaaP Guard provides deterministic evidence. It does not decide whether an action is legally, institutionally, operationally, security, compliance, exception, risk-acceptance, or deployment-authorized. Evidence continuity is not authorization continuity.

See [Product](docs/PRODUCT.md), [Architecture](docs/ARCHITECTURE.md), [Evidence Continuity](docs/EVIDENCE-CONTINUITY.md), and [Multi-repository products](docs/MULTI-REPOSITORY-PRODUCTS.md).

## Security

Report suspected vulnerabilities through GitHub Private Vulnerability Reporting. Do not place credentials, exploit details, private repository information, or sensitive reproduction material in a public issue. See [SECURITY.md](SECURITY.md).

## License

The public contents of this repository remain under the existing [Apache License 2.0](LICENSE). This transition does not rewrite history or change the license previously attached to published material.

## Trademarks

IaaP Guard™ is an unregistered mark claimed by Larry Cureton. `IaaP` and
Infrastructure-as-a-Product continue to be used descriptively and are not
claimed alone by this notice. See the portfolio's
[trademark and naming notice](https://github.com/InfrastructureProductWorks/ai-powered-infrastructure-as-a-product/blob/main/TRADEMARKS.md)
for the complete current product-family naming and historical-evidence rule.
No federal registration or ® symbol is claimed.
