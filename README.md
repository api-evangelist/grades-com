# Grades.com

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

Grades.com is a review management platform for businesses and agencies. Its Reviews API v1 and hosted Reviews MCP server read and search reviews from Google, Facebook, Trustpilot and other review sites, draft and post replies, send review requests by email or text, report ratings and AI Reputation results, and deliver signed webhooks when a review arrives or changes. Access uses scoped secret API keys, OAuth 2.1, or a publishable key for public review data.

**Areas:** Company · Reviews · Reputation Management · Artificial Intelligence · Software-as-a-Service · Marketing · Webhooks · MCP

## Grades.com on APIs.io

Everything profiled for Grades.com is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/grades-com/](https://apis.io/providers/grades-com/)** — or go straight to one of the APIs or properties below.

### APIs (25)

- [Grades.com Account API](https://apis.io/apis/grades-com/grades-com-account-api/) — The signed-in user or the key's owner: who you are and which businesses you can reach.
- [Grades.com Agencies API](https://apis.io/apis/grades-com/grades-com-agencies-api/) — Agency accounts: client businesses, members and the agency plan.
- [Grades.com Alerts API](https://apis.io/apis/grades-com/grades-com-alerts-api/) — Alerts about new and low-rated reviews (Premium).
- [Grades.com Businesses and locations API](https://apis.io/apis/grades-com/grades-com-businesses-and-locations-api/) — Your businesses (companies, by uuid), their locations, settings and permissions. Scopes `companies:read` / `companies:write`.
- [Grades.com Competitor Map API](https://apis.io/apis/grades-com/grades-com-competitor-map-api/) — Your competitors and how you compare.
- [Grades.com Directory API](https://apis.io/apis/grades-com/grades-com-directory-api/) — The public directory at reviews.grades.com: profiles, search, rankings, and your own listing. Scope `directory:read`.
- [Grades.com Feedback API](https://apis.io/apis/grades-com/grades-com-feedback-api/) — Bug reports and feature requests you sent us.
- [Grades.com AI API](https://apis.io/apis/grades-com/grades-com-grades-com-ai-api/) — Grades.com AI: the reply and report queue (drafts, approvals), its rules and settings, connected review-site accounts, and questions to Grades.com AI.
- [Grades.com Imports API](https://apis.io/apis/grades-com/grades-com-imports-api/) — Bring your review history and customer list over from another platform (an export file from Birdeye, Podium or any CSV / Excel file): upload, check the…
- [Grades.com Integrations and exports API](https://apis.io/apis/grades-com/grades-com-integrations-and-exports-api/) — Job-done connectors, integration keys, CSV / Google Sheets / BigQuery exports, Slack and Google Chat hooks and Ask from your invoices (the email-trigger…
- [Grades.com Plan and billing API](https://apis.io/apis/grades-com/grades-com-plan-and-billing-api/) — The location's plan, trial and plan changes.
- [Grades.com Public reviews API](https://apis.io/apis/grades-com/grades-com-public-reviews-api-api/) — Reviews and the rating summary for your website, with a publishable key (`gk_pub_...`): only reviews you have not hidden, never Yelp text, cacheable, CORS open.
- [Grades.com Reports API](https://apis.io/apis/grades-com/grades-com-reports-api/) — Flat tables for reporting and BI tools (Looker Studio, Power BI, Excel). Scope `reviews:read`.
- [Grades.com Review Disputes API](https://apis.io/apis/grades-com/grades-com-review-disputes-api/) — Customer cases: unhappy reviewers you follow up with (never contacts the review site), and the business's own dispute decisions: answer a dispute's…
- [Grades.com Review Monitoring API](https://apis.io/apis/grades-com/grades-com-review-monitoring-api/) — Review pages about you found on the web and what AI assistants say about you (AI Reputation).
- [Grades.com Review pages API](https://apis.io/apis/grades-com/grades-com-review-pages-api/) — Your review page (the link you send customers) and Reviews on Grades.com.
- [Grades.com Review requests API](https://apis.io/apis/grades-com/grades-com-review-requests-api/) — Contacts, review requests and campaigns. Same message for every customer (no review gating, 16 CFR 465). Text messages: on plans that include them, only to…
- [Grades.com Review sources API](https://apis.io/apis/grades-com/grades-com-review-sources-api/) — The review sites connected to a business, source discovery and the review-site catalog.
- [Grades.com Review widgets and feeds API](https://apis.io/apis/grades-com/grades-com-review-widgets-and-feeds-api/) — Saved widgets, the Review Showcase, the AI widget summary and the RSS / Atom / JSON review feeds.
- [Grades.com Reviews API](https://apis.io/apis/grades-com/grades-com-reviews-api/) — Reviews from every connected site: list, search, history, stats, strengths, tags, flags, replies, AI reply drafts and hiding. Scopes `reviews:read` /…
- [Grades.com Social Posts API](https://apis.io/apis/grades-com/grades-com-social-posts-api/) — Ready-to-share posts made from a review, a milestone, an award or a grade.
- [Grades.com Team API](https://apis.io/apis/grades-com/grades-com-team-api/) — Members of a business and their roles.
- [Grades.com Webhooks API](https://apis.io/apis/grades-com/grades-com-webhooks-api/) — HTTPS endpoints that receive signed events (review.created, review.replied...). Scope `reviews:write`.
- [Grades.com Reviews MCP](https://apis.io/apis/grades-com/reviews-mcp/) — Hosted Model Context Protocol server over Streamable HTTP with OAuth 2.1 sign-in (or a Grades.com API key) that lets Claude, ChatGPT, Cursor and other AI…
- [Grades.com Impersonation Watch API](https://apis.io/apis/grades-com/grades-com-impersonation-watch-api/) — Hidden beta, enabled per business by Grades.com: sites that copy a business's name. Not part of the public reference.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Grades Com Webhooks](https://apis.io/asyncapis/grades-com/grades-com-webhooks/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Grades.com Agentic Access](https://apis.io/agentic-access/grades-com/grades-com-agentic-access/)

#### JSON Schema (104)

The data models the API reads and writes.

- [Billing](https://apis.io/schemas/grades-com/grades-com-billing/)
- [BillingChangePreview](https://apis.io/schemas/grades-com/grades-com-billing-change-preview/)
- [BillingChangeRequest](https://apis.io/schemas/grades-com/grades-com-billing-change-request/)
- [BillingQuote](https://apis.io/schemas/grades-com/grades-com-billing-quote/)
- [V1Agency](https://apis.io/schemas/grades-com/grades-com-v1-agency/)
- [V1AgencyBilling](https://apis.io/schemas/grades-com/grades-com-v1-agency-billing/)
- [V1AgencyClient](https://apis.io/schemas/grades-com/grades-com-v1-agency-client/)
- [V1AgencyClientInvitation](https://apis.io/schemas/grades-com/grades-com-v1-agency-client-invitation/)
- [V1AgentAction](https://apis.io/schemas/grades-com/grades-com-v1-agent-action/)
- [V1AgentPolicyCheck](https://apis.io/schemas/grades-com/grades-com-v1-agent-policy-check/)
- [V1AgentSettings](https://apis.io/schemas/grades-com/grades-com-v1-agent-settings/)
- [V1AgentSettingsUpdate](https://apis.io/schemas/grades-com/grades-com-v1-agent-settings-update/)
- [V1AiAnswer](https://apis.io/schemas/grades-com/grades-com-v1-ai-answer/)
- [V1AiPerception](https://apis.io/schemas/grades-com/grades-com-v1-ai-perception/)
- [V1AiPerceptionMeta](https://apis.io/schemas/grades-com/grades-com-v1-ai-perception-meta/)
- [V1AiQuestion](https://apis.io/schemas/grades-com/grades-com-v1-ai-question/)
- [V1AlertEvent](https://apis.io/schemas/grades-com/grades-com-v1-alert-event/)
- [V1AlertSettings](https://apis.io/schemas/grades-com/grades-com-v1-alert-settings/)
- [V1BigQueryExport](https://apis.io/schemas/grades-com/grades-com-v1-big-query-export/)
- [V1BrowserConnectAttempt](https://apis.io/schemas/grades-com/grades-com-v1-browser-connect-attempt/)
- [V1BrowserSession](https://apis.io/schemas/grades-com/grades-com-v1-browser-session/)
- [V1CelebrationPublication](https://apis.io/schemas/grades-com/grades-com-v1-celebration-publication/)
- [V1CelebrationSettings](https://apis.io/schemas/grades-com/grades-com-v1-celebration-settings/)
- [V1ChatHook](https://apis.io/schemas/grades-com/grades-com-v1-chat-hook/)
- [V1Company](https://apis.io/schemas/grades-com/grades-com-v1-company/)
- …and 79 more published on APIs.io

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Grades Com Context](https://apis.io/jsonld/grades-com/grades-com-context/)

#### Overlays (1)

OpenAPI overlays, including conversational phrasing for each operation.

- [Grades.com Reviews Api Overlay](https://apis.io/overlays/grades-com/grades-com-reviews-api-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Grades.com API Rules](https://apis.io/rules/grades-com/grades-com-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [Grades.com Authentication](https://apis.io/security/grades-com/grades-com-authentication/)
- [Grades.com Domain Security](https://apis.io/security/grades-com/grades-com-domain-security/)
- [Grades.com Vulnerability Disclosure](https://apis.io/security/grades-com/grades-com-vulnerability-disclosure/)

#### OAuth scopes (1)

The permissions the API asks for.

- [Grades.com Scopes](https://apis.io/scopes/grades-com/grades-com-scopes/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Grades.com Plans Pricing](https://apis.io/plans/grades-com/grades-com-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Grades.com Rate Limits](https://apis.io/rate-limits/grades-com/grades-com-rate-limits/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.grades.com)
- [Documentation](https://www.grades.com/developers)
- [Getting started](https://www.grades.com/developers/quickstart)
- [API reference](https://www.grades.com/developers/reference)
- [Pricing](https://www.grades.com/pricing)
- [Sign up](https://www.grades.com/register)
- [Support](https://www.grades.com/help)
- [Changelog](https://www.grades.com/whats-new)
- [Security](https://www.grades.com/security)
- [Terms of service](https://www.grades.com/terms)
- [Privacy policy](https://www.grades.com/privacy-policy)
- [GitHub](https://github.com/smart-sites)
- [Status](https://status.grades.com/)

## API Evangelist rating

**Kin Score 81.5** — exemplar · rubric 0.30.0 · scored 2026-12-24

| Facet | Score |
|---|---|
| Discoverability | 83.9 |
| Contract quality | 73.2 |
| Contract governance | 22.0 |
| Operational transparency | 78.6 |
| Developer ergonomics | 68.5 |
| Access clarity | 61.7 |

**Agent readiness 65.5** — agent-native

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | verified |
| MCP Server | — |
| Auth Clarity | served (partial credit) |
| Idempotency | verified |
| Error Semantics | verified |
| OpenAPI Examples | verified |
| Rate Limit Signal | documented (partial credit) |
| Event Surface Described | verified |
| Agent Skills | derived (partial credit) |
| Well Known Catalog | yes |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | yes |
| Delegated Identity | served (partial credit) |
| Protected Resource Metadata | verified |
| Dynamic Client Registration | yes |
| Agentic Commerce | — |
| Pagination Ratio | — |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 59.1** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/grades-com/](https://apis.io/providers/grades-com/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Grades.com: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/grades-com/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
