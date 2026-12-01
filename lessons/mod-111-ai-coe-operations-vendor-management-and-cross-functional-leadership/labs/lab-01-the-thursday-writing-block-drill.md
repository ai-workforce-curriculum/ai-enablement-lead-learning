# Lab 01 — The Thursday Writing Block Drill

**Duration:** 60–75 minutes
**Format:** guided solo authoring — convert a simulated week's raw operating evidence into the week's three written instruments (a misses-first weekly status report, three to five decision-log entries, and a risk-register delta) in a single Thursday-shaped block, then debrief against the Chapter 01 Failure-Mode-2 signal
**Grounding chapters:** [01 — The CoE at Steady State](../01-the-coe-at-steady-state.md) (the Monday–Thursday–Friday loop, the three weekly questions, the three failure modes), [03 — Operational Instruments](../03-operational-instruments-decision-log-status-report-risk-register.md) (the required fields and discipline of each of the three instruments, the misses-first discipline, and the two drifts). Passing references to [Chapter 02](../02-the-service-catalog-as-the-coes-public-interface.md) for the six catalog slots the in-flight items cite into, and [mod-106 Chapter 02](../../mod-106-outcome-measurement-and-executive-reporting/02-authoring-the-executive-scorecard-weekly-monthly-quarterly.md) for the misses-first discipline's upstream source.

## Objective

Build the sentence-level muscle of the **Thursday writing block** — the single hour-plus of each week where the lead converts Monday-through-Wednesday's raw operating evidence into the three written artefacts that make the CoE's week legible and survivable past the lead's tenure. Chapter 01 names Thursday as the forcing function of the operating loop; Chapter 03 names the three instruments the forcing function produces.

The lab's specific target is the drift Chapter 01 flags as the quiet failure mode of the loop: *the decision log stops being written*. The drill is the rehearsal against exactly that drift — producing, in a timed 60–75-minute block, the three artefacts that Friday's external face depends on, from a messy week's inputs that resemble the ones the live loop actually produces.

This lab is not Exercise 01. Exercise 01 produces the service catalog, the intake form, and the Monday-triage routing rules — the *interface* the week operates against. This lab exercises the *outputs* the week produces inside that interface: the Friday-afternoon status report, the week's decision-log entries, and the risk-register delta that keeps the register forward-looking. The exercise builds the catalog; the lab builds the writing muscle that the catalog's SLAs ride on.

## Prerequisites

- [Chapter 01](../01-the-coe-at-steady-state.md) read end-to-end, especially:
  - *The three questions a CoE at steady state has to answer every week* — what is in flight, what is blocked, what is at risk.
  - *The weekly operating loop — Thursday — Status writing and risk-register review* — what the Thursday block is for.
  - *When the loop breaks — the three diagnosable failure modes* — specifically Failure Mode 2 (the decision log stops being written).
- [Chapter 03](../03-operational-instruments-decision-log-status-report-risk-register.md) read end-to-end, especially:
  - *The decision log — required fields per entry* and *an example entry* — the specific shape every log entry carries.
  - *The weekly status report — required sections* and *the misses-first discipline* — the section order, the discipline of at-risk-and-blocked preceding in-flight.
  - *The risk register — the register's weekly cadence* — the close / age / escalate / open loop the Thursday block runs on the register.
  - *The two drifts to watch for* — the log turning into a project tracker and the register tracking only what has already happened.
- A single Markdown file.
- A timer.
- (Optional) Exercise 01 complete, so the chosen organisation's service catalog slots are a known reference for the in-flight items' slot citations.

## Setup

Create `thursday-writing-block.md` with this skeleton:

```markdown
# Thursday Writing Block — <date>, Week <N>

**Lead:** <me>.
**Chosen organisation:** <one of the four sample orgs from Exercise 01, or your own>.
**Distribution list for Friday's status report:** exec sponsor, AI council chair
  (`head-of-ai-governance`), CAIO if present, named BU heads, named functional partners.

---

## Part 1 — The weekly status report (drafted first — the discipline is misses-first)

**Header:** <date>, <lead>, <distribution list>.

### At risk (drafted first, misses-first discipline)
<lines>

### Blocked
<lines>

### In flight
<lines>

### Decisions this week
<decision IDs with one-line titles>

### Risk register delta
<new / closed / re-aged>

### Next week preview
<signal of focus, not commitment>

---

## Part 2 — Decision-log entries this week (3–5 full entries)

### DEC-<YYYY>-Q<N>-<nnn>
<full shape per Chapter 03 example entry>

### DEC-<YYYY>-Q<N>-<nnn>
<full shape>

### (continue for 3–5 entries)

---

## Part 3 — Risk register delta (closed + re-aged + opened)

### Closed this week
<entries with one-line closure notes>

### Re-aged this week
<entries with current-signal update>

### Opened this week
<entries with full shape per Chapter 03 required fields>

---

## Part 4 — Debrief
<entries>
```

Set your timer to 65 minutes. Treat the final 10 as debrief-and-margin.

## The week's raw inputs

Pick the organisation you used in Exercise 01 — or, if you skipped Exercise 01, one of the four sample organisations the module's exercises use (consultancy, health system, bank, ed-tech). The nine inputs below are the raw signal the operating loop has produced across Monday–Wednesday; they are deliberately scrambled across the three instruments — some belong on the status report, some on the decision log, some on the risk register, some on more than one, and at least one belongs on none of the three. Reading the right instrument for each is part of the drill.

Treat the inputs as the Thursday-morning pile on your desk; the drill is to produce the three artefacts by Friday's external-face deadline.

### Input 1 — Monday triage notes (routing)
> *From Monday 09:30–10:15 triage:* (a) The policy-grounded-Q&A rollout for the service team moves to Pilot Design after re-check; new sponsor J. Fuentes named; target next-touch date set. (b) A Tool Selection request from Finance for a commercial-contracts-review copilot returned with baseline gap named — "we don't yet have a baseline on how long review currently takes." (c) A new Tool Selection request from HR accepted, routed to the slot owner with 15-business-day SLA on initial triage.

### Input 2 — Wednesday pilot check-in
> *From the Copilot service-team pilot's week-5 check-in:* Outcome moving on first-contact resolution (+6pp, confidence interval [+3, +9]) but the pilot surfaced a policy gap — no data-handling SOP covers the policy-grounded-Q&A surface. Rollout artefact set cannot be signed with Section 4 open. Governance co-author bandwidth confirms the SOP produces in ~12 business days. Go-live slips from 2026-11-20 to 2026-12-10.

### Input 3 — Vendor response (Tuesday email)
> *From Tuesday, Vendor X (primary tooling, archetype 1):* SOC 2 renewal confirmation deferred one more cycle. Vendor counterpart promises "by Q1 close." The renewal gate on the vendor portfolio review is 40 days out. No specific deliverable attached.

### Input 4 — Scorecard rollup (Wednesday)
> *From the monthly scorecard rollup:* The Copilot adoption metric in the regulated BU missed Q3 target by 4 points. The miss is already on last month's scorecard; the question-this-week is whether the correction plan the scorecard committed to is tracking.

### Input 5 — Field report from the champion community
> *From one of the community-of-practice weekly posts* (routed through the ops analyst): Three teams in different functions are all asking the same question about the new "guardrail-trigger evidence" field in the triage copilot's logs; the lift seems to be documentation, not product.

### Input 6 — Partner stand-up note
> *From the Wednesday stand-up with the training-production agency (archetype 2):* The agency has not folded the last two weeks of field reports into the role-based-playbook revision. The certification criterion "field-signal openness" is at risk of lapsing at the next quarterly review in 6 weeks.

### Input 7 — Slack thread, exec sponsor
> *Between Tuesday 16:42 and 17:05:* The exec sponsor asks if the CoE can do a "quick look" at a candidate internal commission — a sales-ops planning agent. The sponsor's framing is "just an hour of your time." No intake form has been filed; no baseline stated.

### Input 8 — Operations analyst email (Wednesday)
> *From the ops analyst:* Four items on the risk register have crossed the 60-day-open mark with no current-signal update. Two of them read like past-tense items that may have already happened; one is a vendor-renewal item (overlaps Input 3); one is an HR-partnership item from last quarter that may also be past-tense.

### Input 9 — Intake queue depth note
> *From the ops analyst's dashboard:* The Outcome Measurement slot has 11 requests in queue — queue depth at the slot-staffing-conversation threshold (your Exercise 01 catalog named the specific threshold; use 8 if you skipped).

---

## Step 1 — Minutes 0–5: ground the misses-first discipline (5 min)

Write at the top of your file the three weekly questions from Chapter 01 verbatim, in the order Chapter 03's status report requires them to be answered — **at risk first, blocked second, in flight third**:

```markdown
**The three weekly questions in misses-first order:**
1. What is at risk? — items on the scorecard, the risk register, or the incident queue whose current trajectory does not get to the expected outcome without intervention.
2. What is blocked? — items that cannot move without a decision, a resource, a vendor response, or a cross-functional alignment call.
3. What is in flight? — the portfolio of tool selections, pilots, rollouts, incidents, commissions, and policy edits under active CoE work this week.
```

Write one sentence beneath the three questions naming *why* the order matters, in your own words. (The chapter's answer: the CoE's week is credible when the hardest items are visible first, not buried under a wall of green-check "proceeding as planned" entries.)

**Checkpoint 1:**

- [ ] Three questions written verbatim in the misses-first order.
- [ ] One sentence in your own words explaining why the order matters.
- [ ] Time on the clock still under 5 minutes.

---

## Step 2 — Minutes 5–25: route each input to the right instrument (20 min)

Before writing any artefact, triage the nine inputs into the three instruments. Open a scratch block and tag each input with the instrument(s) it feeds. The drill's specific discipline is that an input can appear on more than one instrument *only if each entry is distinct* (a routing decision from Monday is a decision-log entry *and* a "decisions this week" one-liner on the status report — the same ID cross-referenced from two surfaces, not two new entries).

Use this routing table verbatim and fill in your reads:

```markdown
| Input | Status report section(s) | Decision log entry? | Risk register action |
|---|---|---|---|
| Input 1a — policy-grounded-Q&A re-slot | In flight | DEC — routing | — |
| Input 1b — Finance request returned | — (reference only) | DEC — return with gap | — |
| Input 1c — HR request accepted | In flight | DEC — routing | — |
| Input 2 — Copilot pilot slip | At risk + Decisions | DEC — slip decision | — (or open new if slip creates new risk) |
| Input 3 — Vendor X SOC 2 renewal deferral | At risk or Blocked | — (not yet a decision) | Re-age or open |
| Input 4 — Scorecard miss | — (already on last month) | — | Has this already happened? |
| Input 5 — Three-team documentation signal | Risk register delta or Next week preview | — | Open as program-level risk? |
| Input 6 — Agency fold-back lapse risk | At risk | — (no decision yet) | Open |
| Input 7 — Exec sponsor "quick look" | Blocked (if accepted off-catalog) or none | DEC — honour as slot entry | — |
| Input 8 — 4 register items past 60 days | — | DEC — close / escalate as the Thursday re-read concludes | Close / escalate / re-age |
| Input 9 — Outcome Measurement queue depth | At risk | DEC — staffing escalation? | Open or escalate |
```

The table is the draft; your reading of each cell is the muscle. Chapter 03's Drift 1 is the log turning into a project tracker — a Tuesday–Wednesday delivery update is *not* a decision. Chapter 03's Drift 2 is the register tracking only what has already happened — Input 4 and the two past-tense items in Input 8 are the specific test. If you are tempted to open "the scorecard missed" as a risk register entry, re-read Drift 2.

**Checkpoint 2:**

- [ ] Each of the nine inputs has a routing read on all three instrument columns.
- [ ] At least one input is read as "past-tense — route elsewhere, do not open as a risk" (Chapter 03 Drift 2 discipline).
- [ ] At least one input is read as "status item, not a decision" (Chapter 03 Drift 1 discipline).
- [ ] The exec sponsor's "quick look" (Input 7) is treated as a slot entry logged with the shadow-pattern flag per Chapter 02's anti-pattern 2, not absorbed off-catalog.

---

## Step 3 — Minutes 25–40: draft the weekly status report (15 min)

Write the status report first, misses-first, in the file's **Part 1** block. Discipline:

- **Header** names date, lead, distribution list. One line each.
- **At risk** comes first. Four to six lines; each line names the ask, the specific risk trajectory, the mitigation under way, the review date. If at-risk is longer than six lines, the scorecard discipline is drifting (Chapter 03).
- **Blocked** second. One to four lines; each line names the ask, the specific blocker, the surface the blocker lives on, the specific action requested. If blocked is longer than four lines, the operating loop is in trouble (Chapter 03).
- **In flight** third. 10–20 lines; one line per active engagement with the slot, the ask, the owner, the current gate, the next milestone.
- **Decisions this week** — a list of decision IDs with one-line titles, and a one-line why on the two or three most consequential. The full-shape entries live in Part 2; the status report cites the IDs.
- **Risk register delta** — new / closed / re-aged counts plus one line per new or closed item.
- **Next week preview** — two to four lines. Signal of focus, not commitment.

**Writing discipline for the at-risk and blocked sections specifically:**

- Each line starts with the item (what is at risk / blocked), not with the mitigation. "First-contact-resolution rollout — SOP gap, go-live slipping from 2026-11-20 to 2026-12-10, mod-103 Ch 05 path producing SOP in ~12 business days" is the shape; "we are working with governance on a policy SOP" is not.
- Blocked items name the specific action requested by name: "Vendor X counterpart to confirm SOC 2 renewal date by 2026-12-15" rather than "awaiting vendor response."
- At-risk items name the review date. A missing review date is the first drift toward the risk register's wallpaper mode.

The report is Markdown, not slides. It should run roughly one page printed; if it has run past a page and a half, the misses-first discipline is being inverted into a kitchen-sink.

**Checkpoint 3:**

- [ ] At risk, blocked, in flight in that order (not in flight first).
- [ ] At risk has at least one line sourced from the misses column of the scorecard discipline (Input 4's correction plan tracking, not the past-tense miss itself).
- [ ] Blocked names a specific surface and a specific action per item.
- [ ] No in-flight line is longer than one line.
- [ ] Next week preview is a signal, not a commitment.

---

## Step 4 — Minutes 40–55: draft three to five decision-log entries (15 min)

Open **Part 2**. Pick three to five entries from the Thursday-read's decision candidates (routing calls from Input 1, the slip decision from Input 2, the exec sponsor's "quick look" honoured as a slot entry from Input 7, the risk-register closures and escalations from Input 8). Write each at full shape per Chapter 03's example entry.

For each entry, include every required field:

- Decision ID (`DEC-YYYY-QN-nnn`).
- Date.
- Author.
- Scope (service-catalog slot or "cross-slot").
- Decision (one sentence).
- Why (two to four sentences; name the evidence and the reasoning; name the specific authorising surface for exec-sponsored decisions).
- Dissent (who dissented and on what grounds — the field is *not optional*; if no dissent, say "no dissent surfaced" explicitly rather than omitting the field).
- Review date (if time-sensitive).
- Cross-references (rollout artefact set, risk register IDs, policy-stack citations).

**Discipline check as you write:**

- A decision whose why-field is "because the exec sponsor said so" is a legitimate decision only if the sponsor's name and the authorising surface are recorded (council vote, budget-approval memo, signed one-on-one). A decision with a hand-waved why is a future-audit failure.
- A decision whose dissent field is missing is a decision whose dissent was not surfaced — not the same as a decision with no dissent.
- Monday triage's routing calls are legitimate log entries; Tuesday–Wednesday's slot delivery is not. Resist the pull to log every in-flight item (Chapter 03 Drift 1).

A log of eight entries in one week should raise a flag — Chapter 03 warns that more than ten per week is probably the log drifting into project-tracker shape. Three to five is a healthy band for the drill.

**Checkpoint 4:**

- [ ] Three to five decision entries at full shape.
- [ ] Every entry has a non-empty dissent field (either a named dissenter or "no dissent surfaced").
- [ ] Every time-sensitive entry has a review date.
- [ ] At least one entry is a routing call from Monday (Input 1a / 1b / 1c).
- [ ] At least one entry carries a specific cross-reference to another instrument (a risk register ID, a rollout artefact bundle, a policy-stack citation).
- [ ] No entry logs a Tuesday–Wednesday delivery activity as a decision.

---

## Step 5 — Minutes 55–65: risk register delta (10 min)

Open **Part 3**. Run the Thursday cadence Chapter 03 names — close what can close, age what has not moved, escalate what has crossed its threshold, open what is new.

Specifically for the drill:

- **Close** the two past-tense items from Input 8 using Chapter 03's Drift 2 correction. Each closure has a one-line closure note and a cross-reference to the surface the item was routed to (scorecard miss → scorecard; HR partnership → status report's blocked section plus the partnership-renewal surface at Surface 4 of Chapter 05).
- **Re-age** Input 3 (Vendor X SOC 2) with a current signal: the vendor counterpart's "by Q1 close" promise, the specific renewal gate date, the categorical likelihood/impact read. Age goes up because no evidence has moved.
- **Open** at least one new entry from the week's evidence. Candidates: Input 5 (three-team documentation signal → potential program-level risk if the pattern repeats, with a specific closure condition like "documentation revision shipped and uptake measured"), Input 6 (agency fold-back at risk of certification lapse — enablement-operating risk, lead-owned), Input 9 (Outcome Measurement slot queue depth at threshold — enablement-operating risk; opens a staffing-conversation ask).
- **Enforce the two-category structure:** every open or re-aged item is either enablement-operating (lead owns) or program-level (co-owned with `head-of-ai-governance`, routed to the AI council). Not three categories; not "and sometimes both." Chapter 03 is explicit.
- **Enforce the closure-condition shape:** "Vendor X SOC 2 renewed, filed, and dated" is a closure condition; "we are more comfortable now" is not.

**Checkpoint 5:**

- [ ] At least one past-tense item closed with a cross-reference to the surface it routed to.
- [ ] At least one re-aged item with a specific current signal (not "no change").
- [ ] At least one new item opened with a specific closure condition.
- [ ] Every entry is tagged enablement-operating or program-level.
- [ ] No "wish list" entries (no "we wish we had more training capacity" items — Chapter 03 is explicit these are not risks).

---

## Step 6 — Minutes 65–75: debrief (10 min)

Open **Part 4**. Answer four prompts, one to two sentences each.

```markdown
## Debrief — what the drill taught me

1. **Which input was hardest to route to the right instrument, and which drift from Chapter 03 did you most want to commit (log-as-project-tracker or register-as-rearview-mirror)?**
   <answer>

2. **Which decision-log entry was tempting to leave the dissent field empty on? What specific disagreement was hidden under "no dissent surfaced" that should have been named?**
   <answer>

3. **In the misses-first order, was there a moment you wanted to surface the biggest "in flight" win first to balance the at-risk section? Which sentence specifically?**
   <answer>

4. **If the Thursday block were eaten by Monday–Wednesday leakage next week, what specific earlier-week fix would you make first — a slot that is under-scoped (Chapter 02), a BU demand that is unstaffed (Chapter 01), or a partner stand-up that is running long (Chapter 01)?**
   <answer>
```

**Checkpoint 6:**

- [ ] All four prompts answered.
- [ ] Prompt 2 names a specific entry and a specific hidden disagreement, not a generic "I should have included dissent."
- [ ] Prompt 3 names a specific sentence (quoted or paraphrased), not a generic "I was tempted to lead with wins."
- [ ] Prompt 4 names a specific slot, BU, or partner — not "something earlier in the week."

---

## Deliverable

- `thursday-writing-block.md` — one file with:
  - A header naming the chosen organisation and the distribution list.
  - Part 1 — the weekly status report at full shape, misses-first.
  - Part 2 — three to five decision-log entries at full shape.
  - Part 3 — the risk register delta (closed / re-aged / opened).
  - Part 4 — the four-prompt debrief.

## Expected output shape

Roughly 2.5–3.5 pages of Markdown. The status report runs to roughly one page; the decision-log entries carry most of the remaining depth; the register delta is terse; the debrief is four short answers. If the file is running past four pages, the status report has probably absorbed the depth that should live in the log entries — Chapter 03's instrument separation is the specific discipline being tested.

## Checkpoint — self-evaluation

- [ ] The status report's section order is at-risk → blocked → in-flight → decisions → register delta → preview, with no deviation.
- [ ] Every at-risk line has a review date; every blocked line names a specific surface and a specific action by name.
- [ ] Every decision-log entry has a non-empty dissent field.
- [ ] Every time-sensitive log entry has a review date.
- [ ] The register has at least one closure (past-tense item routed elsewhere), at least one re-age with a specific current signal, and at least one new item with a specific closure condition.
- [ ] No in-flight engagement appears as a decision-log entry (Chapter 03 Drift 1 discipline).
- [ ] No past-tense event appears as an open risk register item (Chapter 03 Drift 2 discipline).
- [ ] The exec sponsor's "quick look" (Input 7) is honoured as a slot entry and flagged in the shadow-pattern column of the scorecard misses, not absorbed off-catalog (Chapter 02 anti-pattern 2).
- [ ] At least one artefact cross-references another (a status-report line cites a decision ID, a decision entry cites a risk ID, a register item cites a status-report section).
- [ ] The debrief names a specific earlier-week fix a Thursday collapse would require (prompt 4), not a generic "protect the block."

## Common failure modes

- **Status report leads with wins.** The in-flight section comes first and the at-risk section is truncated or appended "for context." Chapter 03's misses-first discipline is specifically for keeping the reader at the hard parts. The CoE's week is credible when the hardest items are visible first; a report whose first page is green is a report whose reader has learned to stop reading after the first page.
- **Decision log fills with Tuesday–Wednesday delivery updates.** "The Copilot pilot is in its fifth week" is a status-report line, not a decision. Chapter 03 Drift 1 is the log turning into a project tracker; the correction is enforcing the decision-only discipline. An entry without a committed decision is a status item, not a log entry.
- **Risk register holds past-tense items.** The scorecard miss from Input 4 is already past-tense — it is an incident surface or a scorecard misses-column item, not an open risk. Chapter 03 Drift 2 is the register tracking only what has already happened; the correction is the Thursday question *"has this already happened?"* for every open item, with a routing to the appropriate surface and a closure.
- **Dissent field quietly omitted on every entry.** The decision log's dissent field is not optional — a missing field is "the dissent was not surfaced," which is not the same as "no dissent existed." The discipline is to write "no dissent surfaced" explicitly when none was named, so that a future reader can tell the difference between "the lead missed the dissent" and "no one objected."
- **Blocked section names generic surfaces.** "Awaiting Procurement" is not a blocked line; "Vendor X counterpart to confirm SOC 2 renewal date by 2026-12-15" is. The status report is not a request for help — if the lead needs help, the ask is named with the specific surface and the specific action, so the reader can see the ask without decoding it.
- **Exec sponsor's "quick look" absorbed off-catalog.** The temptation under Chapter 02 anti-pattern 2 is to honour the exec's seniority by making their request off-catalog work. The correction is to honour the request *as a slot entry* and flag the shadow pattern in the misses column — the exec's right-to-ask is not in question; the catalog's job is to produce the artefact bundle the exec actually needs.
- **Over-long at-risk or blocked sections.** If at-risk is longer than six lines or blocked longer than four, Chapter 03 names the specific diagnosis — the scorecard discipline is drifting or the operating loop is in trouble. The correction is at the operating-loop level (slot scope, BU demand, partner stand-up), not in the report's language.
- **Register entries with mushy closure conditions.** "The vendor will be in better shape by then" is not a closure condition. Chapter 03's example is specific: "Vendor X SOC 2 renewed, filed, and dated." The specific shape is what lets the register churn each week; a mushy closure condition is an item that cannot be closed and therefore ossifies.

## What this lab prepares you for

The Thursday writing block is the single lever that keeps the operating loop from collapsing into firefighting. Chapter 01 names the failure mode specifically: when Monday–Wednesday reactions eat the Thursday block, the decision log stops being written and the register becomes wallpaper; the loop has not technically broken, but it has stopped operating. Chapter 03 names the three instruments as the written surface of the loop — the memory, the weekly movement, and the forward agenda. Running the drill once on a simulated week's inputs is the cheapest way to build the muscle before live Thursdays require it under the compound pressure of an unplanned incident, an exec one-on-one slipping into the block, or a pilot slip arriving at 15:00. The misses-first shape, the three-instrument separation, and the dissent discipline are the specific instincts the drill builds; once they are automatic, the Thursday block takes an hour rather than three, and Friday's external face lands on time.
