# RESEARCH.md

Independent research into Outpost's Partner Onboarding API, carried out before any
implementation. Every factual claim below is drawn from Outpost's published
documentation and cited. Where I have inferred something rather than read it, it is
marked as an assumption.

**Researcher:** Jemimah Jeremiah
**Date:** 12 December 2026
**Status:** No Outpost partner credentials held. Nothing here has been tested against
a live or sandbox Outpost environment.

---

## 1. Sources

| Source | URL | Read |
|---|---|---|
| Merchant docs — Get started | https://outpost.ai/docs/ | 12 Dec 2026 |
| Partner docs — API Onboarding | https://outpost.ai/partner-docs/api-onboarding/ | 12 Dec 2026 |

The API Onboarding page is the primary source for everything below. It is
substantially more detailed than most published partner APIs, including explicit
notes on where the design catches people out.

---

## 2. What Outpost provides

Outpost is a modular system for payments, tax, invoicing and compliance across
borders. A partner turns on the modules it needs and composes them into a
region-specific Solution. The partner keeps its own product and checkout; Outpost
handles collection, tax calculation and remittance, invoicing and reporting.

Two product codes exist today:

- `tor` — Tax of Record. Outpost calculates, files and remits sales tax and VAT.
- `mor` — Merchant of Record. Outpost becomes the seller of record.

There are two onboarding routes. **Hosted Onboarding** hands the merchant to an
Outpost-hosted form. **API Onboarding** keeps the merchant inside the partner's
product and has the partner call Outpost server to server. This research concerns
the API route.

### The data model

A **merchant** is the business being onboarded. It carries an Outpost `merchantId`
and the partner's own `reference`. An **application** is a request to activate one
product for that merchant in a set of regions. A merchant has at most one
application.

### The flow

| Step | Call | Resulting status |
|---|---|---|
| 1 | `POST /partner/api/onboarding/initiate` | `DRAFT` |
| 2 | `PATCH /partner/api/onboarding/applications/{applicationId}` | stays `DRAFT` |
| 3 | `POST /partner/api/onboarding/applications/{applicationId}/submit` | `IN_REVIEW` |
| 4 | `GET /partner/api/onboarding/applications/{applicationId}` (poll) | outcome |

Base URL `https://api.outpostanywhere.com`. Auth is OAuth2 `client_credentials`
against `https://access.outpostanywhere.com/oauth2/token`, with the token sent as a
Bearer token. Tokens are scoped to one partner.

### Status lifecycle

Seven statuses: `DRAFT`, `IN_REVIEW`, `CHANGES_REQUESTED`, `APPROVED`,
`SIGNED_BY_MERCHANT`, `SIGNED_BY_OUTPOST`, `REJECTED`.

Writes are permitted only in `DRAFT` and `CHANGES_REQUESTED`. Every other status
answers `409 invalid_status` to both `PATCH` and `submit`.

Three statuses mean the merchant is through and polling can stop: `APPROVED`,
`SIGNED_BY_MERCHANT` and `SIGNED_BY_OUTPOST`. Of these, **`APPROVED` is not terminal**
— the documentation states Outpost can move an application back to
`CHANGES_REQUESTED`, so an approval read once should be re-read before being relied on
much later. **`REJECTED` is the only status described as final.**

This distinction is easy to collapse and the proof of concept initially did collapse
it, treating all four as terminal. It now separates "a successful outcome you can stop
polling on" from "final".

### Requirements

Completeness is checked once, at submit. A `400 incomplete_application` names every
outstanding key at once rather than stopping at the first, and a *rejected* submit
changes nothing.

**Correction to an earlier draft of this document.** I previously described submitting
early as a safe way to ask what is outstanding. That is wrong. Submit only leaves the
application untouched when it fails. If the application happens to be complete, the
same call transitions it to `IN_REVIEW`, where it becomes read-only and answers `409`
to any further write. Submit is a state-changing operation that sometimes returns
validation information, not a validation endpoint. Any use of it to check completeness
has to be initiated deliberately by a person who accepts that outcome.

A `tor` application needs `selectedRegions`, `businessDescription`, `checkoutUrl`,
`legalRepresentative`, and the company keys.

A `mor` application needs those plus six KYB keys: `parties`,
`documents[CERTIFICATE_OF_INCORPORATION]`, `documents[ARTICLES_OF_ASSOCIATION]`,
`documents[SHAREHOLDER_REGISTER]`, `payoutBanking`, `regulatoryDisclosures`.

---

## 3. Findings that matter for product design

These are the five things I would want to know before designing anything on top of
this API. Each is stated in Outpost's own documentation.

### 3.1 `requiredFields` does not list everything that is required

The application response carries a `requiredFields` array. The documentation says
plainly that it is a fixed list which "does not carry `selectedRegions`,
`businessDescription`, `checkoutUrl` or the six KYB keys a `mor` application needs,
so to learn what is still outstanding, call submit and read the 400."

It is also "the same on every response whatever the product, and it stays the same
as you fill the application in."

**Implication.** A partner that builds a completeness indicator from `requiredFields`
will show a checklist that is both incomplete and static. The only mechanism that
reports the true outstanding set is submit, and submit is not safe to call
speculatively (see above). So a partner is left with three options: maintain its own
copy of the requirement rules, derived from documentation that may change; expose an
explicit "check completeness now, accepting this may send it for review" action; or
simply submit and handle whichever of the two outcomes arrives. None is good.

### 3.2 A `mor` application cannot be submitted today

The documentation states that no endpoint in the partner API accepts any of the six
KYB keys yet, "and the hosted flow has no way to supply them either, so today a `mor`
application can be created and filled in but not submitted."

**Implication, stated carefully.** Neither *documented* route can complete a `mor`
application today. That is a statement about the published API and hosted flow, not
about Outpost's business. Outpost plainly does onboard Merchant of Record customers,
and almost certainly does so through operational processes that are not documented
here — direct collection of KYB material, internal tooling, or a route offered to
partners on request. I have no visibility into any of that and make no claim about it.

For this project the practical consequence is narrow: scope to `tor`, because that is
the flow I can model end to end from published information.

### 3.3 Reviewer comments are transient

`comments` is "filled only while the status is `CHANGES_REQUESTED` or `REJECTED`, and
only with comments a reviewer has left open. Empty in every other status, and empty
again once you resubmit." Resolved notes drop off the list as the reviewer closes
them.

**Implication.** The history of what was raised is not retained by Outpost in a form
the partner can read back. Once an application is resubmitted, the record of why it
was sent back is gone unless the partner stored it. A partner that wants to know
which issues recur across merchants has to capture comments at the moment they
appear.

### 3.4 There is no event history, only five timestamps

The `audit` object carries `createdAt`, `updatedAt`, `submittedAt`, `reviewedAt` and
`reviewMessage`. There is no log of status transitions.

**Implication.** "How long has this application been waiting, and on whom" cannot be
answered from the API for an application that has been through more than one review
cycle. `submittedAt` is overwritten on resubmission. A partner that wants cycle-time
figures has to derive them from its own polling record.

This is the strongest justification for partner-side tooling, and it is why the
project records its own observations rather than reading them back from Outpost.

**Important qualification.** A partner-side record built from polling captures
*observed* transitions, not a complete history. At a cadence of minutes, any state
change that begins and ends between two polls is invisible: a reviewer who opens a
comment and closes it, or an application that moves through a status and out of it,
leaves no trace. Observed time is also not event time — a transition is recorded when
it was *seen*, which is somewhere between zero and one polling interval after it
happened. Anything built on this must distinguish the two and show the uncertainty
rather than presenting observation timestamps as fact.

### 3.5 No webhooks; polling is the only mechanism

"Webhooks are on the roadmap; until they land, polling is how you learn the outcome."
The recommended cadence is "minutes rather than seconds".

**Implication.** The partner owns the polling schedule, and therefore owns the
latency between a reviewer acting and anyone noticing. That latency is invisible
unless someone measures it.

### 3.6 Smaller sharp edges

- The requirement key is `checkoutUrl` but the request field is `storeUrls`. Outpost
  flags this itself as the thing that catches people out.
- `selectedRegions`, `legalRepresentative` and `contacts` replace rather than merge.
  Sending `contacts` with only one of the two clears the other.
- `company` must always be sent whole. Partial company objects are rejected.
- A merchant belonging to another partner returns `404`, never `403`, deliberately.
- `submit` is not idempotent. A second call during `IN_REVIEW` returns `409`, which
  should be read as "already submitted" rather than retried.
- Region ids are UUIDs that differ between environments and must be looked up.

---

## 4. Does a partner-side console add anything?

This is the question worth answering honestly before building, because the risk is
rebuilding something Outpost already does.

**What Outpost already provides.** The current state of any single application,
including its status, the open reviewer comments, and five timestamps. That is enough
for a partner to handle one merchant at a time.

**What it does not provide.** Anything across applications, and anything over time.
Specifically:

| Question | Answerable from the API alone? |
|---|---|
| What is the status of application X? | Yes |
| What is blocking application X right now? | Partly — via submit's 400 and open comments |
| Which of my applications need action? | No. There is no list endpoint for applications |
| How long has X been waiting, and on whom? | No, for anything past the first cycle |
| Which issues recur across merchants? | No. Comments are not retained |

`GET /partner/api/merchants` lists merchants, not applications, and returns only `id`
and `reference`. To build a queue, a partner must hold its own list of
`applicationId` values and poll each one.

**Conclusion.** A partner-side console is not duplication, because the three
questions it answers are structurally unavailable from the API. The value is in
recording events the API does not retain, not in re-presenting state the API already
gives you.

**What this does not establish.** Whether any partner actually finds exception
resolution slow, whether avoidable delay is material, or what it would be worth to
fix. Those are the assumptions, below.

---

## 5. Assumptions

Stated so they can be challenged rather than buried.

1. **Partners onboard enough merchants for a queue to be useful.** A partner with
   three merchants does not need one. This is unvalidated; I have no data on partner
   volumes.
2. **Exception resolution involves avoidable delay.** The hypothesis is that time is
   lost between a reviewer requesting changes and a partner acting. Plausible given
   polling and transient comments, but not evidenced.
3. **An operations specialist is the user.** Inferred from Outpost's note that "an ops
   manager reviews the application" and from the partner-side work being operational.
   I have not interviewed anyone in this role.
4. **Recurring issues exist.** The value of retaining comments assumes the same
   problems come up repeatedly. Unverified.
5. **`tor` is the right scope.** Follows from 3.2.

---

## 6. Open questions

Things I could not answer from the documentation and would ask in an interview.

- Is there a sandbox environment, and are region ids stable within it?
- What is a realistic review turnaround, and does it vary by region or GMV tier?
- How often does an application go round more than once?
- Are there rate limits on the partner API? The page has a "Limits" section, but it
  covers immutability constraints rather than request limits.
- When webhooks land, which events will they carry? If they carry status transitions,
  finding 3.4 weakens considerably.
- Is the `mor` KYB gap a sequencing decision or a deliberate hosted-only flow?

---

## 7. Product opportunities identified

Ranked by how well the documentation supports them.

1. **Exception queue with derived ageing.** Strongest. Directly addresses 3.3, 3.4
   and the absence of an applications list.
2. **Recurring-issue analysis from captured comments.** Strong. Only possible if
   comments are captured as they appear.
3. **Polling scheduler with backoff.** Useful but closer to infrastructure than
   product.
4. **`mor` readiness tracker.** Premature until the KYB endpoints exist.

**Dropped from scope: submit-as-completeness-check.** An earlier draft proposed using
a rejected submit to drive a live checklist, since `requiredFields` cannot be relied
on. That is withdrawn following the correction in 3.1: submit is state-changing, and
a complete application transitions to `IN_REVIEW` rather than returning a checklist.
A product that calls it speculatively would occasionally send applications for review
without anyone intending it. The finding stands and is worth reporting to Outpost;
building on it does not.

**Final scope of this proof of concept: opportunity 1 only** — recording observations
so that information the API discards is retained, with the groundwork for 2.

---

## 8. Honest limitations of this research

- Desk research only. No partner credentials, no sandbox access, no conversations
  with Outpost or with any partner.
- Two documentation pages read in full. The merchant-side API reference, Tax of
  Record and Payments pages were not reviewed, as they fall outside onboarding.
- Documentation describes intended behaviour. Actual behaviour may differ.
- No claim is made here about Outpost's internal processes, review times, partner
  satisfaction or commercial performance.
