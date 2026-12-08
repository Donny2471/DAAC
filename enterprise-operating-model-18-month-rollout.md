# Enterprise Data Product Operating Model — 18-Month Rollout Framework

**Status:** Proposed implementation skeleton; not an approved baseline  
**Prepared:** December 7, 2026  
**Purpose:** Integrate milestone sequencing and operating-model implementation into the existing published 18-month ROM without replacing approved plan content.

## Executive intent

**Establish locally. Validate through delivery. Scale enterprise-wide.** The objective is not to spend 18 months designing an operating model. Establish its minimum viable form early, exercise it with prioritized data products, correct real-world handoff and accountability gaps, and progressively institutionalize it across participating domains.

The ROM funds an **enterprise operating capability**, not merely a data product engineering backlog. Individual products test whether enterprise governance, information architecture, domain ownership, operational integration and assurance function together.

## Planning assumptions

- A candidate product backlog already exists; prioritize it for business decision value, readiness, risk and capacity to test operating-model handoffs.
- Start with one bounded, willing domain/use case; scale only after evidence of repeatability.
- Data engineering capacity exists separately from the core enablement staffing, but delivery availability and other dependencies still require confirmation.
- Enterprise Architecture defines and maintains cross-domain information relationships, architectural requirements, boundaries and interoperability expectations. Engineering collaborates with domain/source owners to map technical sources, fields and attributes.
- Domain/source owners remain accountable for source information quality and correction. Product, platform and engineering responsibilities must be explicitly agreed with the Data & Analytics organization.
- Governance is federated, with decision rights, escalation and exceptions established explicitly. This does not require a single physical platform or consolidated data store.
- Timeline and domain counts are **provisional planning assumptions**, not commitments.

## Five-phase rollout

| Phase | Window | Key implementation work | Milestone / exit evidence |
| --- | --- | --- | --- |
| **1. Mobilize and align** | Months 1–2 | Confirm sponsor and pilot domain; agree role/decision-rights boundaries; prioritize backlog; define handoffs, escalation, minimum standards and lifecycle gates. | **M1: Operating model v1 approved for pilot** — named accountable roles, initial backlog, decision matrix, workflow and pilot criteria. |
| **2. Localize and operationalize** | Months 3–5 | Apply the model in one bounded domain; define product scope, source ownership, architecture, quality, engineering intake, support and acceptance. | **M2: First pilot reaches operational acceptance**, or documented release-ready state if a tracked external blocker prevents production. |
| **3. Validate and refine** | Months 6–8 | Run additional backlog item(s); observe governance decisions, handoff breakdowns, quality issues, time delays and exceptions; refine templates and decision rights. | **M3: Operating model v2 repeatable** — second execution demonstrates accepted intake, handoffs, delivery and assurance. |
| **4. Expand across domains** | Months 9–12 | Onboard additional ready domains, reuse patterns, test cross-domain interoperability, formalize federated participation. | **M4: Multi-domain adoption demonstrated** — approximately 2–3 participating domains only where readiness and sponsorship permit. |
| **5. Institutionalize and scale** | Months 13–18 | Embed processes in standing governance, support, product management and assurance; establish routine measures, backlog and onboarding process. | **M5: Sustainable enterprise operating capability** — repeatable onboarding, accountable ownership, operational measures and a continuing roadmap. |

**Exit-gate rule:** Report milestone completion on objective evidence, not simply on elapsed months. Track delays from security, source readiness, domain staffing or platform approvals as dependencies.

## Six foundational workstreams

| Workstream | Establish first | Prove and scale |
| --- | --- | --- |
| **Governance and decision rights** | Sponsor, domain authority, review/approval rights, escalation and exceptions | Record decisions in pilots; embed with existing governance bodies |
| **Roles and handoffs** | RACI/decision matrix and responsible owner for each lifecycle transition | Capture transition evidence; publish a reusable domain onboarding package |
| **Intake and prioritization** | Initial backlog and selection criteria tied to decisions/outcomes | Run regular portfolio intake and outcome reviews |
| **Architecture and standards** | Business capability → process → decision → information need → data domain/product → source traceability; interoperability patterns | Exercise cross-domain mappings and standards with governed deviations |
| **Delivery and operations** | Engineering intake, definition of ready/done, production acceptance and support ownership | Integrate deployment, change, incident and product operations into existing practices |
| **Assurance and improvement** | Quality/service indicators, provenance, acceptance criteria and review cadence | Measure operational fitness, defects, adoption and improvement decisions |

## Operating lifecycle and handoffs

Use the established management sequence **Direct → Define → Operate → Assure → Improve**. It is an operating-model lifecycle, not a substitute for an ODPS status model.

1. **Direct:** Establish the business outcome and decision, consumer, sponsor, accountable owner, priority and product direction.
2. **Define:** Agree boundaries, information relationships, source qualification, requirements, interoperability, ownership, service/quality expectations and acceptance criteria.
3. **Operate:** Execute engineering delivery, implementation, deployment, support, change and access processes.
4. **Assure:** Observe data quality, service, provenance, control evidence and consumer fitness for use.
5. **Improve:** Review outcomes and exceptions; approve remediation, enhancements, reuse, replacement or retirement.

| Transition | Essential decision | Minimum evidence |
| --- | --- | --- |
| Intake → Definition | Whose decision is supported and who accepts scope? | Problem/decision, consumer, priority, named owner |
| Definition → Engineering | Is the specification buildable and testable? | Requirements, contract, source map, architecture decisions, acceptance examples |
| Engineering → Operations | Can this product be safely supported and consumed? | Version/release, operations owner, support model, access, tests, consumer acceptance |
| Operations → Assurance | How will fitness and reliability be observed? | Quality/service measures, provenance, operational monitoring and review cadence |
| Assurance → Improvement | Who decides and funds changes or exceptions? | Outcome review, documented decision, owner and updated backlog |

## Staffing ROM alignment

| Role | Estimated allocation | Principal responsibility |
| --- | ---: | --- |
| Enterprise/Data Architect | **0.6 FTE** | Operating-model architecture, information relationships, boundaries, interoperability, architectural decisions and standards |
| Systems Engineer | **1.0 FTE** | Operational workflow integration, technical handoffs and reusable implementation mechanisms |
| Data Analyst | **0.5 FTE** | Backlog and requirement detail, source qualification, measurement and acceptance support |
| Data Product Manager | **Ramp to 1.0 FTE** | Intake, prioritization, ownership coordination, lifecycle orchestration, consumers and adoption |
| Data Engineers | **Existing bench; not included above** | Build, test, deploy and maintain technical product implementations |

The defined core allocation is **2.1 FTE before the product-manager ramp**, and **3.1 FTE once that role reaches 1.0 FTE**, exclusive of the existing engineering bench. Confirm the ramp profile before calculating time-phased labor cost. Domain owners, stewards, governance authorities, platform/service owners and risk/control reviewers also need designated participation; their effort is not implicitly covered by this central ROM.

## First 90-day mobilization

**Days 1–30 — Align and select:** Confirm sponsor and accountable pilot domain. Review initial backlog by decision value, feasibility, source readiness and learning potential. Identify existing policy, governance and engineering touchpoints. Draft decision matrix and lifecycle handoff checklist.

**Days 31–60 — Establish and initiate:** Ratify minimum viable responsibilities and review paths. Agree pilot acceptance criteria, source engagement and support model. Enter detailed definition with the first product; log disputed ownership and unresolved decisions.

**Days 61–90 — Exercise and measure:** Execute the first real definition-to-engineering handoffs. Record review delays, source blockers, decision ownership and acceptance evidence. Revise the model based on observed friction.

**Months 4–8:** Complete the initial pilot as dependencies permit; repeat lifecycle execution; publish model v2 and a domain onboarding kit.

**Months 9–18:** Onboard ready domains selectively, institutionalize service/quality assurance and governance, and maintain a funded next-wave backlog.

## Suggested milestone scorecard

| Gate | Required evidence |
| --- | --- |
| Month 2 | Governance boundaries, decision rights, lifecycle handoffs and prioritized pilot backlog |
| Month 5 | First complete product lifecycle exercised; production acceptance or documented blocking dependency |
| Month 8 | Repeatable onboarding, definition, engineering, acceptance and assurance process demonstrated |
| Month 12 | Multiple domains onboarded; cross-domain decisions/interoperability tested |
| Month 18 | Ongoing governance, product operations, quality assurance, metrics and forward roadmap established |

## Adoption and effectiveness metrics

Prefer operating-model effectiveness over product volume:

- Percentage of active products with accountable product/domain owner and identified accepting consumer.
- Percentage of lifecycle handoffs with the required approval and evidence.
- Lead time from intake to accepted definition, and from definition to operational acceptance.
- Handoff rework, delayed decisions, exceptions and root causes.
- Percentage of production products with owner, service/quality targets, operational monitoring and review cadence.
- Participating domains completing onboarding and sustaining their responsibilities without exceptional intervention.

Raw pipeline or data product count is a supplementary throughput indicator, **not the primary measure of operating-model success**.

## Key dependencies and risks

| Dependency | Risk | Mitigation |
| --- | --- | --- |
| EA / Data & Analytics / domain responsibility boundaries | Approval conflict and stalled delivery | Document decision rights and escalation at mobilization |
| Missing domain/source owners | Weak source quality and ongoing accountability | Require named participants for pilot entry and operational acceptance |
| Backlog emphasizes build volume | Delivery outputs without repeatable governance | Prioritize explicit decisions, consumers and observable outcomes |
| Source, access and security readiness | Production delay | Qualify early; separate release readiness from external approval |
| Product manager ramp or domain effort unconfirmed | Coordination capacity gaps | Time-phase staffing and secure domain commitments |
| One-off designs and exception proliferation | Inability to scale | Publish reusable patterns and governed deviations |
| Delivery-only metrics | No evidence of continued fitness | Institute outcome, quality and operations reviews |

## Scope boundaries for the 18-month ROM

**Credibly promise:** operating model v1, a real pilot, evidence-backed refinement, repeatability, selective domain adoption and an ongoing federated operating capability.

**Do not promise without separate validation:** universal enterprise adoption, full source remediation, enterprise-wide semantic harmonization, forced platform consolidation, a guaranteed number of production data products or dates that depend on unapproved source/security prerequisites.

## Integration instructions for the existing published plan and work AI

**Treat this file as proposed implementation input, not the authoritative ROM.**

1. Locate the existing published 18-month operating-model and cost/ROM artifacts.
2. **Preserve** approved scope, staffing estimates, backlog items, costing formulas, lifecycle definitions and decisions.
3. Incorporate the five implementation phases, six workstreams, milestone gates and measurable exit criteria where they complement the existing plan.
4. Reconcile all role names and decision rights against the current RACI and governance boundary discussions; mark unresolved items **TBD**, not approved.
5. Connect each implementation milestone to Direct → Define → Operate → Assure → Improve and to concrete product lifecycle evidence.
6. Treat proposed dates and domain counts as assumptions to confirm, not fixed deliverables.
7. Trace work to funded roles or explicitly committed domain participation; avoid double-counting the engineering bench.
8. Identify contradictions, missing dependencies, approval requests and any changes to estimates for human review **before** editing the authoritative plan.

## Presentation-ready leadership message

> **Establish Locally. Validate Through Delivery. Scale Enterprise-Wide.**  
> Over 18 months, we will establish a federated operating model through controlled adoption: begin with a prioritized product backlog and clear accountability, prove the lifecycle with actual delivery, improve governance and handoffs based on evidence, then scale the repeatable process across participating domains. The investment is for a sustainable enterprise operating capability—not merely a stream of data product builds.
