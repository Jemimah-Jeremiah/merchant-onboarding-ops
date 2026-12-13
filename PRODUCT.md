# PRODUCT.md

Merchant Onboarding Exception Console — a partner-side proof of concept.

**Author:** Jemimah Jeremiah · 12 December 2026
**Status:** Unvalidated hypothesis. No user research conducted. No partner
credentials held. Everything below rests on published documentation plus reasoning
that is stated so it can be attacked.

---

## 1. The honest summary, first

A partner integrating with Outpost's onboarding API cannot reconstruct what happened
to an application once it has been through more than one review cycle. Reviewer
comments empty out on resubmission. `submittedAt` is overwritten. There is no
transition log and no list endpoint for applications.

That is a real, documented property of the API.

**It is not, by itself, a reason to build anything.** An API gap becomes a product
only if someone is losing something they would pay to stop losing, and I have no
evidence that anyone is. Section 6 sets out what would change my mind, and section 11
sets out the reasons this is probably not Outpost's problem to solve.

---

## 2. Target user and operational context

**Who.** An operations specialist at a platform or payment provider that onboards
merchants to Outpost through the partner API. Not an engineer — the engineer built
the integration and moved on. This person owns activation: getting merchants live.

**Inferred, not observed.** I have not spoken to anyone in this role. The inference
comes from two things: Outpost's own description of "an ops manager" reviewing
applications on their side, and the fact that partner-side chasing is operational
work rather than engineering work. If the real user turns out to be a support
engineer, or an account manager, or nobody in particular because it is absorbed into
someone's week, most of this document needs rewriting.

**What their day plausibly looks like.** They hold a set of merchants part-way
through activation. Some are waiting on Outpost. Some are waiting on the merchant to
supply something. Some are stuck for a reason nobody has noticed. Their job is to
know which is which and act on the ones they can move.

**What the API gives them for this.** The current state of one application, if they
know its `applicationId`. There is no endpoint that lists applications.

---

## 3. What is specifically unavailable

Drawn from RESEARCH.md §3. Each row is a question an activation owner would plausibly
ask.

| Question | Available from the documented API? |
|---|---|
| What is the status of this application? | Yes |
| What is open on it right now? | Yes, while `CHANGES_REQUESTED` or `REJECTED` |
| Which of my applications need action? | No. No list endpoint for applications |
| Why was it sent back last time? | No. `comments` empties on resubmit |
| How long has it been waiting, and on whom? | No. `submittedAt` is overwritten; no transition log |
| Does this issue keep happening across merchants? | No. Nothing is retained |

The first two are well served. The last four are structurally unavailable, not
missing by oversight.

---

## 4. Problem hypothesis

> **Hypothesis.** Because the API does not retain application history, partners
> operating at volume lose time on exception resolution: work is repeated, context is
> reconstructed by hand, and applications sit unnoticed between review cycles.
> Capturing observations partner-side would shorten activation without weakening any
> compliance control.

**This is a hypothesis. It is not an established customer problem.**

### Commercial relevance, if true

Activation delay sits directly on revenue for both sides. A merchant not yet live is
not transacting, so the partner earns nothing and Outpost earns nothing. Unlike most
internal-tooling problems, delay here is a shared cost.

Three qualifiers I would hold myself to:

1. **Magnitude is unknown.** If Outpost's review takes days and partner response
   takes hours, then partner-side delay is a small share of total activation time and
   fixing it moves almost nothing. I have no data on either figure.
2. **Volume dependency.** A partner with five merchants in flight does not need a
   queue. The value is a function of concurrent applications and I do not know the
   distribution.
3. **The counterfactual may already be fine.** See section 5.

---

## 5. Existing alternatives

The most important section, because the likeliest outcome of this research is that
the problem is already solved and I would be rebuilding something.

**Partners logging API responses themselves.** Any competent engineering team already
stores what it receives. If a partner persists each polled response, it has the raw
material for everything this product does. The gap is not capture, it is that nobody
has turned the log into a view anyone looks at — and that is a much weaker problem,
because it is a day of internal work rather than an unmet need.

**Spreadsheets and chase lists.** The usual answer. Someone maintains a list of
merchants and chases them. Works to a point, degrades with volume, and does not
preserve reviewer comments.

**Outpost's Partner Portal.** Referenced in the docs as the source of credentials. I
do not know what else it shows. If it already presents an application list with
history, most of this is redundant and I would want to know before writing any code.
**This is the single biggest open question and I could not resolve it from public
documentation.**

**Doing nothing.** Chasing by memory and inbox. Entirely viable at low volume.

**Waiting for webhooks.** Outpost's docs say webhooks are on the roadmap. If they
carry status transitions, the *capture* problem largely goes away: a partner learns
of a change when it happens rather than up to one polling interval later.

**But webhooks do not remove the need for persistence.** Delivery is typically
at-least-once, which means duplicates. Endpoints go down, so deliveries are missed
and retried, which means out-of-order arrival. A partner still has to deduplicate by
event id, order by event time rather than arrival time, reconcile against the API
when it suspects a gap, and replay its own log when something downstream needs
rebuilding. None of that works without a durable record.

So webhooks change what feeds the recorder, not whether one is needed. What they do
change is the *quality* of the record: event time becomes known rather than inferred,
and the unobservable windows in section 9 shrink toward zero. That is a significant
improvement, and it weakens the polling-specific parts of this argument without
removing the underlying one.

---

## 6. What evidence would justify building it

Falsifiable, and ordered by how much it would move me.

The figures below are **illustrative decision criteria, not evidence-based
thresholds.** I have no data on partner volumes, review turnaround or response times,
so the numbers are placeholders chosen to make the criteria concrete and arguable.
Anyone with real data should replace them, and may well find the right thresholds are
an order of magnitude different.

| Evidence | Would justify |
|---|---|
| Partners with many concurrent applications (say >20) report reconstructing context by hand | Strongly |
| A measured gap between a reviewer acting and a partner responding, persistently large (say >24h) | Strongly |
| The same comment categories recur across merchants at material frequency | Moderately — supports the recurring-issue view |
| Partners ask Outpost for an applications list endpoint | Moderately |
| Partner Portal confirmed not to show application history | Necessary, not sufficient |

**What would kill it:**

- Webhooks shipping with transition events in the next two quarters.
- Partner Portal already showing this.
- Median applications-in-flight per partner low enough that a queue adds nothing.
- Review turnaround dominating total activation time, making partner-side delay
  immaterial.

I would want the first two answered before writing production code. Neither is
answerable from outside.

---

## 7. Requirements, prioritised

**P0 — the demonstration**

1. Replay a documented-shape application response sequence across multiple review
   cycles.
2. Record each observed response as an event, with observation time recorded as
   observation time.
3. Preserve reviewer comments at the moment they appear, including after they
   disappear from the live response.
4. Show, side by side, what the latest API response contains and what the recorder
   has retained.
5. Derive an exception queue from recorded observations: what needs action, what is
   blocking, who holds it, how long it has been observed waiting.

**P1**

6. Let the user inspect the raw synthetic response behind any recorded event.
7. Show recurrence of comment targets across applications.
8. Mark explicitly where observation may be incomplete.

**P2**

9. Distinguish time awaiting merchant action from time awaiting review, where the
   observed events support it.

### Non-goals

Not a merchant onboarding application. Not authentication or user management. Not a
simulated compliance function. Not a general dashboard. Not `mor` support. Not a
real Outpost integration — no credentials are held and nothing here talks to Outpost
infrastructure. Not a claim that any partner has this problem.

---

## 8. Success metrics

**For the proof of concept,** which is an argument rather than a product:

- A reader can state, unprompted, what the latest API response has lost.
- A reader can distinguish observed time from event time without being told.
- The cost of the gap is visible without any invented figure.

**For a real product,** if evidence in section 6 appeared:

- Median time from reviewer action to partner response.
- Proportion of applications needing more than two review cycles.
- Share of comments falling into recurring categories.
- Whether anyone opens it twice.

All derived from recorded events. No projected figures, because I have nothing to
project from.

---

## 9. Limitations

- **Hypothesis unvalidated.** No interviews, no partners, no data.
- **Synthetic throughout.** Every response is invented to match the documented
  schema. No merchant, reviewer or comment is real.
- **Observation is lossy.** A polling record captures what was seen. Transitions that
  begin and end between polls are invisible, and timestamps are observation times,
  not event times. The product makes this visible rather than papering over it.
- **Documentation is not behaviour.** Everything rests on two published pages. Live
  behaviour may differ.
- **No Partner Portal visibility.** The most important competing alternative is one I
  cannot see.
- **Built in a day, by one person, as an application exercise.** That is a real
  constraint on how far the thinking has been tested.

---

## 10. What this demonstrates even if the hypothesis is wrong

Stated plainly because the hypothesis may well be wrong.

The proof of concept shows a specific, documented property of the API — that
information visible at one moment is unrecoverable later — in a form that can be
seen rather than argued. That is useful to Outpost regardless of whether anyone
builds tooling on top of it, because it is an input to the webhook design and to
whatever the Partner Portal shows.

---

## 11. Reasons Outpost might reasonably not build this

The strongest arguments against, made as well as I can make them.

1. **It is the partner's problem, not Outpost's.** Partner-side operational tooling
   is the partner's to build. Outpost's job is a clean API, and arguably the right
   fix is an applications list endpoint plus webhooks — far less work than a console,
   and it leaves partners to build what suits them.

2. **Webhooks remove most of the *polling-specific* case.** They are already on the
   roadmap. Shipping them with transition events would mean a partner learns of a
   change when it happens, with a known event time, which closes the unobservable
   windows this proof of concept has to work around.

   **To be consistent with section 5, which I was not in an earlier draft:** webhooks
   do not remove the need for a durable record. At-least-once delivery produces
   duplicates, retries produce out-of-order arrival, and a partner still has to
   deduplicate, order by event time, reconcile when it suspects a gap, and replay its
   own log. What webhooks change is the *quality* of the record, not whether one is
   needed.

   The honest version of this objection is therefore narrower than I first wrote it:
   webhooks would make the polling-based mechanism demonstrated here obsolete, while
   leaving the underlying argument for persistence standing. That is still a reason to
   wait before building anything on polling.

3. **It may simply not be near the top of the roadmap.** There is no applications
   list endpoint. I previously read that as evidence of low demand, which was not a
   safe inference: an absent feature is equally consistent with engineering priority,
   with the Partner Portal already covering it internally, with resource constraints
   at a company shipping a lot of surface area, or with it being scheduled behind
   webhooks. The absence tells us the feature is not there. It does not tell us why,
   and I have no way to find out from outside.

4. **It competes for attention with onboarding `mor` at all.** Merchant of Record
   cannot be completed through either documented route today. Against that, retaining
   comment history on `tor` applications is a small thing.

5. **It optimises a step that may not be the bottleneck.** If review turnaround
   dominates activation time, partner-side response speed is noise.

6. **Someone has to maintain it.** A console that polls, records and derives is a
   stateful system with its own failure modes. That is a real operating cost against
   an unproven benefit.

**My own view.** On balance I would not build this as a product on current evidence.
I would ship an applications list endpoint and webhooks carrying status transitions,
which addresses the same gap more cheaply and leaves partners to build their own
view. What I would keep from this exercise is the finding itself, because it is worth
knowing about before the webhook payload is designed.

The proof of concept exists to make that finding legible, not to argue for the
product.

---

## 12. Status of the proof of concept

**Built and tested.** 13 December 2026.

The P0 requirements in section 7 are implemented in `index.html`: replay, an
observation recorder, comment preservation, the split view and a derived exception
queue. P1 items 6 and 8 are implemented (raw JSON inspector, explicit marking of
incomplete observation). P1 item 7 and P2 item 9 are not.

**51 of 51 assertions passed** on the final run. See `TESTS.md` for the executed
results, including 13 regression tests covering two defects found by adversarial
testing after the first release:

- **Cross-application contamination.** The recorder did not check `applicationId`, so
  importing a second application's response merged the two histories, closed the first
  application's comments and emitted a false resubmission. Now rejected without
  touching state.
- **Regressing timestamps.** Resubmission was inferred from `submittedAt` being
  *different* rather than *later*, so an earlier timestamp produced a phantom review
  cycle. Now compared chronologically, with regressing and unparseable values recorded
  as anomalies that infer nothing.

Two claims the application was making have also been corrected: `APPROVED` is no
longer treated as terminal, since the documentation states Outpost can reopen it; and
an inferred missed cycle no longer asserts that reviewer comments existed, because
their existence and content are unknown.
