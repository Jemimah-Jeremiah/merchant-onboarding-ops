# Observation recorder — Outpost partner onboarding API

An independent technical investigation into what a partner can and cannot reconstruct
from Outpost's documented onboarding API.

**Not affiliated with, endorsed by or connected to Outpost.** Every response is
synthetic. No credentials are held. Nothing here communicates with Outpost
infrastructure.

Built by Jemimah Jeremiah, December 2026 · [jemimah-jeremiah.netlify.app](https://jemimah-jeremiah.netlify.app)

---

## What this demonstrates

Outpost's partner onboarding API discards information. Reviewer comments empty out
when an application is resubmitted. `audit.submittedAt` is overwritten on each
submission. There is no transition log and no list endpoint for applications.

That is a documented property, not a bug, and it is sourced in `RESEARCH.md`.

This application makes it visible. Step through a synthetic polling sequence and watch
three things separate:

1. **What the latest API response still contains** — all a partner holds without a
   recorder.
2. **What a partner-side recorder preserves** — captured when seen, retained after it
   vanishes.
3. **What remains unrecoverable regardless** — anything that happened between two
   observations.

The third is the point. A recorder improves on the API, but polling captures *observed*
transitions, not a complete history, and the interface says so rather than implying
otherwise.

---

## Running it

Open `index.html` in any modern browser. No build step, no install, no server. It is a
single self-contained file with embedded CSS and JavaScript.

On an iPad: download the file and open it in Safari, or deploy it (below) and visit the
URL.

### Using it

| Control | Does |
|---|---|
| **Sequence** | Picks one of four synthetic polling scenarios |
| **Observe next** | Feeds the next response to the recorder |
| **Run all** | Plays the sequence to completion |
| **Reset** | Clears recorded observations from this browser |
| **Import** | Paste your own response and watch the recorder handle it |
| **Export event log** | Downloads the recorded events as JSON |
| **Recorder test suite** | Runs 56 assertions in the page |

### The four scenarios

- **Three review cycles (full loss)** — the main demonstration. Three rounds of review.
  By the end the live response carries no comments, one `submittedAt` and one review
  message, while the recorder holds three of each.
- **A cycle that happened between polls** — polling is slow and a whole review round
  completes unseen. The recorder detects it from an advancing `submittedAt` and reports
  the cycle as inferred, while stating its content cannot be recovered.
- **Duplicate and unchanged responses** — four observations produce two transitions.
  Repetition is counted, not invented into events.
- **A reviewer edits their comment** — same `id`, different message. Both versions kept.

### Things worth trying in Import

- Paste a response with a different `applicationId` — rejected; one application per
  recorder.
- Change `submittedAt` to an *earlier* time — recorded as an anomaly, no cycle inferred.
- Paste the same response twice — recorded as a duplicate, no state event written.
- Remove `applicationId` — rejected, state unchanged.
- Change `status` to something undocumented — rejected naming the seven valid values.
- Break the JSON — parse error, state unchanged.
- Edit a comment's `message` but keep its `id` — stored as a revision.
- Delete the `comments` array — the comment is marked no longer returned, and retained.

---

## Architecture

One file, three layers, no dependencies.

### Fixtures

Synthetic responses shaped from the documented schema in
`https://outpost.ai/partner-docs/api-onboarding/`. Field names, status values, comment
structure and the `audit` object follow the documentation. Fields holding their default
are omitted rather than returned as `null`, as documented.

### Recorder — pure functions, no DOM, no storage

```
validate(raw)                      -> { ok, errors[] }
record(state, raw, observedAt)     -> { state, accepted, errors[], added[] }
lostFromLive(state)                -> rows
preserved(state)                   -> rows
unrecoverable(state)               -> rows
queue(state)                       -> rows
```

`record()` never mutates the state passed in; it returns a new one. Everything the
interface shows is derived from recorded events at render time. **No history is
hardcoded** — delete the fixtures and paste your own responses and the same logic runs.

Decision rules:

| Input | Recorder writes |
|---|---|
| Identical response | Observation count only; no state event |
| Changed status | A transition, timestamped when *seen*, with the window named |
| New comment id | Captured and retained permanently |
| Comment no longer present | Marked closed-as-observed; never deleted |
| Same id, changed message | A revision; both versions held |
| `submittedAt` advanced after an observed `CHANGES_REQUESTED` | A resubmission |
| `submittedAt` advanced without one | An **inferred** cycle, flagged as unseen, with no claim about what it contained |
| `submittedAt` regressed or unparseable | A `timestamp_anomaly`. Nothing inferred, and the response does not become the baseline |
| A different `applicationId` | Rejected; one application per recorder |
| Malformed or invalid | Rejected; state untouched |

**Two baselines.** `lastResponse` is whatever arrived most recently, used for display
and inspection. `trusted` is the last chronologically sound response, and is the only
baseline used for timestamp inference. A stale or out-of-order response is kept in the
event log but does not advance `trusted` — otherwise a value already seen would read
as new on the next observation.

**Status handling.** Only `REJECTED` is final. `APPROVED` is a successful outcome you
can stop polling on, but the documentation states Outpost can move it back to
`CHANGES_REQUESTED`, so the queue shows it as reopenable rather than closed.

### Interface

Renders the recorder's output. Split view, three-category breakdown, derived queue,
raw JSON inspector on every event, JSON export. Persistence via `localStorage` under
`outpost-observation-recorder-v1`, with a labelled reset.

---

## Limitations

Stated here rather than buried, because they determine how much weight the
demonstration can carry.

- **Synthetic throughout.** No merchant, reviewer, comment or timestamp is real. The
  schema is taken from documentation; live behaviour may differ.
- **Observation is lossy.** Transitions that begin and end inside one polling interval
  leave no evidence. Inference catches only what an advancing `submittedAt` reveals.
- **Timestamps are observation times.** Not event times. Everything derived from them —
  including the queue's waiting column — is accurate to within one polling interval and
  is labelled as such.
- **`tor` only.** A `mor` application cannot be submitted through either documented
  route today, so it cannot be modelled end to end from published information. That is
  a statement about the documented API, not about Outpost's business.
- **localStorage.** Per-browser, per-device, size-limited. Correct for a demonstration,
  wrong for anything operational.
- **No network layer.** No polling scheduler, retries, backoff or reconciliation.
- **One application per recorder.** It rejects responses for any other
  `applicationId`, which is correct but means a multi-merchant view would need one
  recorder per application plus aggregation. Not built.
- **Chromium only.** See `TESTS.md`.
- **The hypothesis is unvalidated.** No partner has said they have this problem. See
  `PRODUCT.md`, particularly section 11, which argues against building it.

---

## Deployment

**Netlify Drop.** Go to `app.netlify.com/drop` and drag the folder in. Nothing to
configure.

**GitHub Pages.** Push the folder to a repository, then Settings → Pages → deploy from
branch → main → `/ (root)`.

Both serve the file as-is. There is no build step and no server-side component.

---

## Files

| File | Contains |
|---|---|
| `index.html` | The application. Self-contained. |
| `RESEARCH.md` | Source-backed findings, with three corrections marked as corrections |
| `PRODUCT.md` | Hypothesis, users, alternatives, evidence thresholds, and why Outpost might not build this |
| `TESTS.md` | 56 executed assertions, three defects found by adversarial testing, and what is not tested |
| `README.md` | This file |

Read in the order `RESEARCH.md` → `PRODUCT.md` → the application → `TESTS.md`.

---

## How this was built

Written by Jemimah Jeremiah with AI assistance, then reviewed and tested iteratively.

The research, the product reasoning and the decisions about scope are mine. Claude was
used as a working partner throughout: drafting, checking the statutory and schema
detail against primary sources, and arguing with. The implementation was developed the
same way.

What matters more than how it was written is that it was adversarially tested. Three
defects were found after the first release — cross-application contamination,
resubmission inferred from a regressing timestamp, and a stale response becoming the
comparison baseline — along with two claims the application was making that its own
research contradicted. Each is documented in `TESTS.md` with the cause, the fix and the
regression assertions that now cover it. The suite grew from 38 assertions to 56 as a
result.

That cycle is the part I would want read, more than the code.

---

## What this is not

Not a product proposal. Not a claim that Outpost needs new tooling. Not evidence that
any partner has this problem.

`PRODUCT.md` section 11 sets out, as well as I can make it, the case against building
this. My own view there is that the cheaper fix is an applications list endpoint plus
webhooks carrying status transitions, and that a partner-side console is probably not
Outpost's to build.

What survives either way is the finding: information visible at one moment cannot be
read back later. That is worth knowing before the webhook payload is designed.
