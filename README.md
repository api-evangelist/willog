# Willog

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

Willog is a Seoul-headquartered AIoT logistics risk-management company (Business Registration No. 286-88-02459, with offices in the USA, Singapore and Japan). Its Willog Vision platform combines IoT condition-monitoring devices (Safe T1, V2 and S2), a Control Tower for warehouse, inland trucking and multi-modal shipping visibility, AI-driven Intelligence diagnostics for cargo damage, route and environment risk, and logistics-specialized insurance compensation, serving bio and pharma, fresh food, semiconductor, display and chemical supply chains. Willog publishes an Open API guide for partner integration at docs.willog.io.

**Areas:** Company · Logistics · Supply Chain · IoT · Cold Chain · Insurance · Monitoring · Korea

## Willog on APIs.io

Everything profiled for Willog is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/willog/](https://apis.io/providers/willog/)** — or go straight to one of the APIs or properties below.

### APIs (4)

- [Willog box API](https://apis.io/apis/willog/box-api/) — Willog Box shipment API: create box shipments, retrieve shipment information, mark arrival and set manual arrival times, served under /ext/* at…
- [Willog core API](https://apis.io/apis/willog/core-api/) — Willog Device and Measurement API: retrieve registered device serials, recently registered devices across customer companies, and per-device location and…
- [Willog ocean API](https://apis.io/apis/willog/ocean-api/) — Willog Ocean (international shipping) API: create ocean delivery data and container/carrier codes, record real-time arrival and update departure times,…
- [Willog vehicle API](https://apis.io/apis/willog/vehicle-api/) — Willog Vehicle API: get registered vehicles with mapped devices, their latest measurements, and save delivery trucks, served under /hub/* at…

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### JSON Schema (20)

The data models the API reads and writes.

- [GetExtV1CustomersSerialsRecentResponse](https://apis.io/schemas/willog/willog-get-ext-v1-customers-serials-recent-response/)
- [GetExtV1SerialsResponse](https://apis.io/schemas/willog/willog-get-ext-v1-serials-response/)
- [GetExtV2DevicesSerialLocationsResponse](https://apis.io/schemas/willog/willog-get-ext-v2-devices-serial-locations-response/)
- [GetExtV2DevicesSerialMeasurementsResponse](https://apis.io/schemas/willog/willog-get-ext-v2-devices-serial-measurements-response/)
- [GetHubV1VehiclesLatestMeasurementsResponse](https://apis.io/schemas/willog/willog-get-hub-v1-vehicles-latest-measurements-response/)
- [GetHubV1VehiclesResponse](https://apis.io/schemas/willog/willog-get-hub-v1-vehicles-response/)
- [PatchExtV1BoxTransportsFetchedManualArrivalTimeRequest](https://apis.io/schemas/willog/willog-patch-ext-v1-box-transports-fetched-manual-arrival-time-request/)
- [PatchExtV1BoxTransportsFetchedManualArrivalTimeResponse](https://apis.io/schemas/willog/willog-patch-ext-v1-box-transports-fetched-manual-arrival-time-response/)
- [PatchExtV1OceanReferenceNumbersReferencenumberDepartureTimeR](https://apis.io/schemas/willog/willog-patch-ext-v1-ocean-reference-numbers-referencenumber-departure-time-r/)
- [PatchExtV1OceanReferenceNumbersReferencenumberDepartureTimeR2](https://apis.io/schemas/willog/willog-patch-ext-v1-ocean-reference-numbers-referencenumber-departure-time-r2/)
- [PostExtV1BoxTransportsInfoResponse](https://apis.io/schemas/willog/willog-post-ext-v1-box-transports-info-response/)
- [PostExtV1BoxTransportsRequest](https://apis.io/schemas/willog/willog-post-ext-v1-box-transports-request/)
- [PostExtV1BoxTransportsResponse](https://apis.io/schemas/willog/willog-post-ext-v1-box-transports-response/)
- [PostExtV1BoxTransportsTransportcodeArriveResponse](https://apis.io/schemas/willog/willog-post-ext-v1-box-transports-transportcode-arrive-response/)
- [PostExtV1OceanReferenceNumbersReferencenumberArrivalResponse](https://apis.io/schemas/willog/willog-post-ext-v1-ocean-reference-numbers-referencenumber-arrival-response/)
- [PostExtV1OceanReferenceNumbersReferencenumberCarrierRequest](https://apis.io/schemas/willog/willog-post-ext-v1-ocean-reference-numbers-referencenumber-carrier-request/)
- [PostExtV1OceanReferenceNumbersRequest](https://apis.io/schemas/willog/willog-post-ext-v1-ocean-reference-numbers-request/)
- [PostExtV1OceanReferenceNumbersResponse](https://apis.io/schemas/willog/willog-post-ext-v1-ocean-reference-numbers-response/)
- [PutHubV1DeliveryTrucksRequest](https://apis.io/schemas/willog/willog-put-hub-v1-delivery-trucks-request/)
- [PutHubV1DeliveryTrucksResponse](https://apis.io/schemas/willog/willog-put-hub-v1-delivery-trucks-response/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Willog Context](https://apis.io/jsonld/willog/willog-context/)

#### Overlays (5)

OpenAPI overlays, including conversational phrasing for each operation.

- [Willog Api Overlay](https://apis.io/overlays/willog/willog-api-overlay/)
- [Willog Box Overlay](https://apis.io/overlays/willog/willog-box-overlay/)
- [Willog Core Overlay](https://apis.io/overlays/willog/willog-core-overlay/)
- [Willog Ocean Overlay](https://apis.io/overlays/willog/willog-ocean-overlay/)
- [Willog Vehicle Overlay](https://apis.io/overlays/willog/willog-vehicle-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Willog API Rules](https://apis.io/rules/willog/willog-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Willog Authentication](https://apis.io/security/willog/willog-authentication/)
- [Willog Domain Security](https://apis.io/security/willog/willog-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Willog Plans Pricing](https://apis.io/plans/willog/willog-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Willog Rate Limits](https://apis.io/rate-limits/willog/willog-rate-limits/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.willog.io/en)
- [Documentation](https://docs.willog.io/)
- [Getting started](https://docs.willog.io/docs/intro)
- [Support](https://www.willog.io/en/contact)
- [Blog](https://blog.willog.io/)
- [Privacy policy](https://www.willog.io/en/privacy)
- [GitHub](https://github.com/willog-platform)

## API Evangelist rating

**Kin Score 44.2** — developing · rubric 0.30.0 · scored 2026-12-25

| Facet | Score |
|---|---|
| Discoverability | 71.4 |
| Contract quality | 56.5 |
| Contract governance | 79.1 |
| Operational transparency | 21.9 |
| Developer ergonomics | 46.9 |
| Access clarity | 8.5 |

**Agent readiness 28.9** — agent-ready

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | — |
| Reversibility Documented | — |
| MCP Server | documented (partial credit) |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | documented (partial credit) |
| OpenAPI Examples | — |
| Rate Limit Signal | documented (partial credit) |
| Event Surface Described | — |
| Agent Skills | unknown |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | partial |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 13.2** — Insurance

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/willog/](https://apis.io/providers/willog/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Willog: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/willog/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
