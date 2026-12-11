# Shippeo

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

Shippeo is a real-time transportation and multimodal supply-chain visibility platform, giving shippers, carriers, and logistics teams predictive and real-time information for all their deliveries across road, rail, sea, and air. Through its developer portal (developers.shippeo.com) Shippeo exposes REST APIs and webhooks so TMS, ERP, and control-tower systems can submit transport orders (tours) for tracking, feed GPS positions, retrieve predictive ETAs, statuses, and milestone events, and subscribe to real-time "Events-out" notifications. API access is enterprise and customer-provisioned - applications and OAuth2 client IDs are created in the portal after contracting with Shippeo.

**Areas:** Supply Chain · Transportation Visibility · Real-Time Visibility · Logistics · Shipment Tracking · ETA · Freight · Supply Chain Visibility · Software-as-a-Service

## Shippeo on APIs.io

Everything profiled for Shippeo is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/shippeo/](https://apis.io/providers/shippeo/)** — or go straight to one of the APIs or properties below.

### APIs (4)

- [Shippeo ETA and Status API](https://apis.io/apis/shippeo/shippeo-eta-and-status-api/) — Retrieve predictive ETAs, statuses, and milestone events (Events-out, pull).
- [Shippeo Event Subscriptions API](https://apis.io/apis/shippeo/shippeo-event-subscriptions-api/) — Manage webhook subscriptions for real-time Events-out notifications.
- [Shippeo Positions API](https://apis.io/apis/shippeo/shippeo-positions-api/) — Feed and retrieve geolocation positions for tracked transports.
- [Shippeo Transport Orders API](https://apis.io/apis/shippeo/shippeo-transport-orders-api/) — Submit and manage transport orders (tours) for real-time tracking.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Shippeo Webhooks](https://apis.io/asyncapis/shippeo/shippeo-webhooks/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Shippeo Agentic Access](https://apis.io/agentic-access/shippeo/shippeo-agentic-access/)

#### JSON Schema (7)

The data models the API reads and writes.

- [Eta](https://apis.io/schemas/shippeo/shippeo-eta/)
- [EventSubscription](https://apis.io/schemas/shippeo/shippeo-event-subscription/)
- [EventSubscriptionInput](https://apis.io/schemas/shippeo/shippeo-event-subscription-input/)
- [Position](https://apis.io/schemas/shippeo/shippeo-position/)
- [PositionInput](https://apis.io/schemas/shippeo/shippeo-position-input/)
- [TransportOrder](https://apis.io/schemas/shippeo/shippeo-transport-order/)
- [TransportOrderInput](https://apis.io/schemas/shippeo/shippeo-transport-order-input/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Shippeo Context](https://apis.io/jsonld/shippeo/shippeo-context/)

#### Collections (5)

Postman and Open Collection request collections.

- [Shippeo Real-Time Transportation Visibility API](https://apis.io/collections/shippeo/open-shippeo/)
- [Shippeo Real-Time Transportation Visibility ETA and Status API](https://apis.io/collections/shippeo/open-shippeo-eta-and-status-api/)
- [Shippeo Real-Time Transportation Visibility ETA and Status Event Subscriptions API](https://apis.io/collections/shippeo/open-shippeo-event-subscriptions-api/)
- [Shippeo Real-Time Transportation Visibility ETA and Status Positions API](https://apis.io/collections/shippeo/open-shippeo-positions-api/)
- [Shippeo Real-Time Transportation Visibility ETA and Status Transport Orders API](https://apis.io/collections/shippeo/open-shippeo-transport-orders-api/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Shippeo API Rules](https://apis.io/rules/shippeo/shippeo-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Shippeo Authentication](https://apis.io/security/shippeo/shippeo-authentication/)
- [Shippeo Domain Security](https://apis.io/security/shippeo/shippeo-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Shippeo Plans Pricing](https://apis.io/plans/shippeo/shippeo-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Shippeo Rate Limits](https://apis.io/rate-limits/shippeo/shippeo-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Shippeo Finops](https://apis.io/finops/shippeo/shippeo-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.shippeo.com)
- [Documentation](https://developers.shippeo.com)
- [Sign up](https://developers.shippeo.com)
- [Terms of service](https://www.shippeo.com/legal-documents/terms-of-use)
- [Privacy policy](https://www.shippeo.com/legal-documents/privacy-policy)
- [GitHub](https://github.com/shippeo)
- [Status](https://shippeo.statuspage.io)

## API Evangelist rating

**Kin Score 26.9** — thin · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 73.2 |
| Contract quality | 55.0 |
| Contract governance | 13.6 |
| Operational transparency | 21.4 |
| Developer ergonomics | 13.1 |
| Access clarity | 4.3 |

**Agent readiness 27.9** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | — |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | verified |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | — |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 5.9** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/shippeo/](https://apis.io/providers/shippeo/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Shippeo: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/shippeo/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
