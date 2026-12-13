# TESTS.md

Executed test results for the observation recorder.

**Run:** 13 December 2026 (second release, after adversarial testing)
**Environment:** Chromium (headless, Playwright), loading `index.html` from the local
filesystem. The suite is also runnable in the page itself under "Recorder test suite".
**Result:** **56 of 56 assertions passed. No JavaScript errors in any run.**

These are results of tests that were actually executed, not expected outcomes.

---

## 0. Defects found after the first release

The first release passed all 38 of its own assertions. Independent adversarial testing
then found two reproducible failures that the suite did not cover. Both were real
defects in the recorder, not in the tests.

### Defect 1 — cross-application contamination

**Symptom.** Importing a response for application B after recording application A
merged the two histories: A's comments were marked no longer returned, and B's
different `submittedAt` was read as a resubmission of A.

**Cause.** `record()` never compared `raw.applicationId` against the application the
recorder was already holding. Every response was treated as the same application.

**Fix.** State now carries an `applicationId`, set on the first accepted observation.
A response for a different application is rejected with a message naming both ids, and
state is returned untouched. One application per recorder; reset to change it.

**Covered by** regression assertions 39–43.

### Defect 2 — resubmission inferred from a regressing timestamp

**Symptom.** Importing an *earlier* `submittedAt` produced a phantom inferred review
cycle.

**Cause.** The check was `audit.submittedAt !== prevSub` — inequality, not chronology.
Any change in either direction counted as an advance.

**Fix.** Both values are now parsed as dates and compared chronologically. Three
outcomes are distinguished: **advancing** (a resubmission, or an inferred cycle if no
`CHANGES_REQUESTED` was observed), **unchanged** (nothing written), and **regressing or
unparseable** (recorded as a `timestamp_anomaly` that infers nothing and is not added
to the retained list). A regressing timestamp is most likely a stale or out-of-order
response, which is exactly the condition under which a false inference would be worst.

**Covered by** regression assertions 44–48.

### Defect 3 — a stale response became the comparison baseline

Found in a second round of adversarial testing, after Defect 2 was fixed.

**Symptom.** Three responses for the same application with `submittedAt` of 10:00,
09:00 and 10:00. The second correctly produced an anomaly. The third produced a
**false inferred review cycle**, even though 10:00 had already been seen.

**Cause.** The fix for Defect 2 compared against `lastResponse`, which is set on every
accepted observation including anomalous ones. So the stale 09:00 response became the
baseline, and the subsequent 10:00 read as an advance.

**Fix.** State now holds two things rather than one. `lastResponse` is whatever arrived
most recently, used for display, status diffing and inspection. `trusted` is the last
response that was chronologically sound, and is the **only** baseline used for
timestamp inference. An anomalous response is retained in the event log and shown in
the interface, but `trusted` does not advance to it.

**Verified against the reported sequence:**

| Observation | `submittedAt` | Events written |
|---|---|---|
| 1 | 10:00 | `observation`, `transition` |
| 2 | 09:00 | `observation`, `timestamp_anomaly` |
| 3 | 10:00 | `observation` only |

Final state: trusted baseline 10:00, latest received 10:00, one retained
`submittedAt` value. No inferred cycle, no resubmission, no duplicate retention.

**Covered by** regression assertions 52–56.

### Two claims corrected at the same time

- **`APPROVED` was treated as terminal**, contradicting RESEARCH.md §3, which records
  that Outpost can move an application back to `CHANGES_REQUESTED`. The queue now
  distinguishes `final` (REJECTED only) from `successOutcome`, and flags APPROVED as
  reopenable. Assertions 49–50.
- **An inferred missed cycle asserted that comments existed.** It cannot know that. A
  cycle may have closed with a review message and no comments at all. The wording now
  says a cycle completed and that whether anything was left, and what it said, is
  unknown. Assertion 51.

### Five original assertions were also repaired

Assertions using placeholder strings such as `"t1"` and `"t2"` as timestamps began
failing once chronological comparison was introduced, because those strings are not
parseable dates. The recorder was behaving correctly; the assertions were weak. They
now use real ISO timestamps. One assertion checking `queue().terminal` was rewritten
against the corrected `final` / `successOutcome` fields.

---

## 1. Unit assertions — 56/56 passed

The suite exercises `validate()`, `record()`, `lostFromLive()`, `preserved()`,
`unrecoverable()` and `queue()`. It runs against the same functions the interface
uses; nothing is stubbed and no history is hardcoded.

### Input validation — 6 assertions

| # | Assertion | Result |
|---|---|---|
| 1 | Rejects a non-object | PASS |
| 2 | Rejects a response with no `applicationId` | PASS |
| 3 | Rejects a status outside the seven documented values | PASS |
| 4 | Rejects `comments` that is not an array | PASS |
| 5 | A rejected response leaves state untouched | PASS |
| 6 | Accepts a response missing optional fields | PASS |

Assertion 6 matters: the documentation states that fields holding their default value
are omitted rather than returned as `null`, so a missing key is normal and must not be
treated as an error.

### Recording mechanics — 7 assertions

| # | Assertion | Result |
|---|---|---|
| 7 | `record()` does not mutate the state passed in | PASS |
| 8 | First observation writes a transition from `null` | PASS |
| 9 | An identical response writes no transition | PASS |
| 10 | An identical response still counts as an observation | PASS |
| 11 | Identical responses are flagged as such | PASS |
| 12 | A status change writes exactly one transition | PASS |
| 13 | A transition carries its observation window, not an event time | PASS |

Assertion 13 is the one guarding against the central dishonesty this project is trying
to avoid: a recorded transition must never present itself as knowing when the change
actually happened.

### Comment handling — 5 assertions

| # | Assertion | Result |
|---|---|---|
| 14 | A new comment is captured | PASS |
| 15 | A comment that disappears is retained | PASS |
| 16 | A disappearing comment emits `comment_gone` | PASS |
| 17 | An edited comment keeps both versions | PASS |
| 18 | A reappearing comment is not duplicated | PASS |

### Timestamp and cycle inference — 5 assertions

| # | Assertion | Result |
|---|---|---|
| 19 | A changed `submittedAt` after an observed `CHANGES_REQUESTED` is a resubmission | PASS |
| 20 | A changed `submittedAt` without one infers a missed cycle | PASS |
| 21 | Overwritten `submittedAt` values are all retained | PASS |
| 22 | Distinct review messages are all retained | PASS |
| 23 | A repeated review message is not stored twice | PASS |

Assertion 20 is the most interesting behaviour in the recorder. A `submittedAt` that
advances proves a resubmission occurred. If no `CHANGES_REQUESTED` was observed in
between, a review cycle happened entirely between two polls. The recorder reports the
cycle as inferred and states that its comments cannot be recovered, rather than either
hiding the gap or pretending to fill it.

### Derivation — 6 assertions

| # | Assertion | Result |
|---|---|---|
| 24 | `lostFromLive` reports a comment absent from the latest response | PASS |
| 25 | `lostFromLive` reports an overwritten `submittedAt` | PASS |
| 26 | `unrecoverable` always names the transition-time limit | PASS |
| 27 | `unrecoverable` names an inferred missed cycle | PASS |
| 28 | `queue` attributes `CHANGES_REQUESTED` to the partner | PASS |
| 29 | `queue` attributes `IN_REVIEW` to Outpost | PASS |

### Queue behaviour — 3 assertions

| # | Assertion | Result |
|---|---|---|
| 30 | Waiting time is marked approximate | PASS |
| 31 | Observed review cycles are counted | PASS |
| 32 | A terminal status is recognised | PASS |

### End-to-end sequences — 6 assertions

| # | Assertion | Result |
|---|---|---|
| 33 | Three-cycle sequence: 3 comments held, 0 in the live response | PASS |
| 34 | Three-cycle sequence: 3 distinct `submittedAt` values retained | PASS |
| 35 | Missed-window sequence: 1 cycle inferred | PASS |
| 36 | Missed-window sequence: 0 comments held, correctly | PASS |
| 37 | Duplicates sequence: 4 observations, 2 transitions | PASS |
| 38 | Revised-comment sequence: 1 comment, 1 revision | PASS |

Assertion 36 is a negative result worth stating plainly. In the missed-window
sequence the recorder holds **no comments at all**, because none were ever visible
when it polled. It correctly reports that a cycle occurred and does not claim to know
whether any comments were left. A recorder that invented them here would be worse than
useless.

### Regressions and corrections — 13 assertions

| # | Assertion | Result |
|---|---|---|
| 39 | Rejects a response for a different `applicationId` | PASS |
| 40 | A cross-application import leaves state untouched | PASS |
| 41 | A cross-application import does not close the first application's comments | PASS |
| 42 | A cross-application import emits no resubmission or inferred cycle | PASS |
| 43 | The first observation scopes the recorder to its `applicationId` | PASS |
| 44 | A regressing `submittedAt` does not infer a review cycle | PASS |
| 45 | A regressing `submittedAt` is recorded as an anomaly | PASS |
| 46 | A regressing `submittedAt` is not added to the retained list | PASS |
| 47 | An unparseable `submittedAt` infers nothing | PASS |
| 48 | An advancing `submittedAt` still infers a cycle | PASS |
| 49 | `APPROVED` is not treated as final | PASS |
| 50 | `REJECTED` is final | PASS |
| 51 | An inferred cycle does not assert that comments existed | PASS |

Assertion 48 matters as much as 44: the fix had to stop false inferences without
breaking the true one.

### Trusted baseline — 5 assertions

| # | Assertion | Result |
|---|---|---|
| 52 | 10:00 then 09:00 then 10:00 yields one anomaly and no inferred cycle | PASS |
| 53 | An anomalous response does not become the trusted baseline | PASS |
| 54 | A stale response is still retained in the event log | PASS |
| 55 | A genuine advance after an anomaly is still inferred | PASS |
| 56 | The trusted baseline is set on the first observation | PASS |

Assertion 53 checks both halves of the separation: after a stale response, `trusted`
still holds 10:00 while `lastResponse` holds 09:00. Assertion 55 is the counterpart to
52 — an anomaly must not make the recorder deaf to a later genuine advance.

---

## 2. Interface behaviour — executed in Chromium

| Check | Observed |
|---|---|
| Full sequence runs to completion | 7 of 7 observations |
| Events generated | 22 events from 7 observations |
| Latest response ends with `"comments": []` | Confirmed |
| "Lost from the live response" populated | 7 items |
| "Preserved by the recorder" populated | 5 items |
| "Not reliably recoverable" populated | 3 items |
| Persistence across page reload | State survived; 22 events, 7 observations |
| Malformed JSON paste | Rejected with a parse error; state unchanged |
| Undocumented status `PENDING` | Rejected naming the seven documented values; state unchanged |
| Duplicate response | Recorded as a duplicate observation; no state event written |
| Reset | Cleared to 0 of 7; localStorage entry removed |
| Missed-window scenario | "unseen review cycle" surfaced; queue shows an inferred cycle |
| Mobile viewport, 390px with touch | Full sequence ran; layout held |
| JavaScript errors | None in any run |

### Adversarial cases reproduced in the interface

Both reported defects were reproduced through the import panel after the fix, to
confirm the behaviour a user would actually see.

| Case | Observed |
|---|---|
| Import a response with a different `applicationId` | Rejected, naming both ids. Event count unchanged. "Lost from the live response" panel unchanged. |
| Import a `submittedAt` earlier than the one held | Recorded as `observation, transition, timestamp_anomaly`. No inferred cycle. Anomaly shown as "anomaly, nothing inferred". |
| `APPROVED` in the queue | Shown as "Approved — can be reopened by Outpost", with a footnote that only REJECTED is final. |
| Attribution and document links | Name, portfolio link and links to RESEARCH, PRODUCT and TESTS present in the header and footer. |
| Synthetic-data caution | Present above the import field. |

---

## 3. What is not tested

- **Nothing is tested against Outpost.** No credentials, no sandbox. Every response is
  synthetic and shaped from published documentation. If the real API differs from its
  documentation, these tests would not detect it.
- **No real polling.** Observations are stepped manually or pasted. There is no
  scheduler, no retry logic and no network layer, so none of that is exercised.
- **No concurrency.** Single application, single browser tab. Nothing tests two
  writers, tab synchronisation or storage conflicts.
- **No volume testing.** The longest sequence is seven observations. Behaviour with
  thousands of events in localStorage is untested, and localStorage would be the wrong
  store at that size.
- **No accessibility audit.** Semantic HTML and keyboard operability were considered,
  but no screen reader testing or automated audit was run.
- **No cross-browser testing.** Chromium only. Safari and Firefox are untested, which
  matters because the intended review device is an iPad.

---

## 4. Known limitations in the logic itself

0. **Status and comment diffing still use the latest response, not the trusted
   baseline.** The separation introduced for Defect 3 applies to timestamp inference
   only, which is what was reported. A stale response carrying an older status would
   still be recorded as a backwards transition, and comments missing from it would
   still be marked no longer returned. That is arguably the honest record of what was
   observed, but it is a known asymmetry and is not covered by tests.
1. **Scoped to one application.** The recorder holds one `applicationId` at a time and
   rejects responses for any other. That is the correct behaviour given what it
   derives, but it means a partner view across many merchants would need one recorder
   per application plus an aggregation layer. Not built.
2. **Observation time is not event time.** Every timestamp the recorder holds is when
   something was *seen*. The real transition happened somewhere in the preceding
   interval. The interface says so in three places; the data model cannot fix it.
3. **Inference has a floor.** A missed cycle is detected only when `submittedAt`
   advances. A cycle that opened and closed without changing `submittedAt` would be
   entirely invisible, and the recorder would not know to say so.
4. **Comment identity is assumed stable.** The documentation says comment `id` is
   stable, so revision detection relies on it. If ids were reissued, a revision would
   read as a new comment.
5. **No reconciliation.** A real implementation would periodically re-fetch and
   reconcile against its own record. This does not.
6. **localStorage is per-browser and per-device.** Fine for a demonstration, wrong for
   anything operational.

---

## 5. Reproducing these results

Open `index.html` in a browser, expand "Recorder test suite", and press "Run tests".
The suite runs in the page against the same logic the interface uses. All 56
assertions should pass; any failure is reported with its name.

Headless, with Playwright:

```js
const out = await page.evaluate(() => window.__recorder.runTests());
console.log(`${out.passed} / ${out.total}`);
```

`window.__recorder` exposes `record`, `validate`, `emptyState`, `lostFromLive`,
`preserved`, `unrecoverable`, `queue`, `runTests` and the scenario fixtures, so the
logic can be exercised without the interface.
