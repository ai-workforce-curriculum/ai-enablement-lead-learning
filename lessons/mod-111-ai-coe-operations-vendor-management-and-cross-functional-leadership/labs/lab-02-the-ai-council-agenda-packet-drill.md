# Lab 02 — The AI Council Agenda Packet Drill

**Duration:** 60–75 minutes
**Format:** guided solo authoring — draft the Week-4 AI council agenda packet for one quarter against a simulated set of operating inputs: a ten-minute operating-loop read, two policy-stack asks, two risk-register escalations, one vendor certification lapse call, and one catalog deprecation ask — each item framed as a specific decision ask the council can sign rather than as a status to receive
**Grounding chapters:** [05 — The Quarterly Cross-Functional Operating Ritual](../05-the-quarterly-cross-functional-operating-ritual.md) (Surface 1 — The AI Council, its standing agenda, and Failure Mode 1 — the council becomes a status meeting). Direct source material from [Chapter 03](../03-operational-instruments-decision-log-status-report-risk-register.md) (the three instruments the packet reads from and writes back to) and [Chapter 04](../04-vendor-and-external-partner-management.md) (the vendor portfolio page the packet carries). Passing references to [Chapter 02](../02-the-service-catalog-as-the-coes-public-interface.md) for the service-catalog slot the deprecation ask targets.

## Objective

Build the sentence-level muscle of the **council-decision ask** — the specific shape each item on the AI council's standing agenda has to take if the surface is going to produce signed decision-log entries rather than acknowledged status updates. Chapter 05's Failure Mode 1 is specifically "the council becomes a status meeting" *because the lead brings a read without an ask*; the drill is the rehearsal against exactly that drift.

The lab's specific target is the shape of each packet item: not the slide, not the paragraph, but the sentence that turns an operating-loop input into a decision the council can sign in minutes. A packet of seven items in a 90-minute session averages twelve minutes per item — and the first eight-to-ten minutes of the session are the operating-loop read, which compresses the remaining items to roughly ten minutes each. A council item that cannot be signed in ten minutes is an item that has not been drafted as a decision ask.

This lab is not a full quarterly ritual plan. Exercise 03 (quarterly operating ritual plan) carries the four-surface sequence, the sequenced dates, and the distribution lists for each surface. This lab is one layer below — the packet-drafting muscle for one of the four surfaces (Surface 1, the AI council), on the specific week of the quarter when the council convenes (Week 4). The exercise authors the ritual; the lab authors the week-4 packet the ritual's first surface runs on.

## Prerequisites

- [Chapter 05](../05-the-quarterly-cross-functional-operating-ritual.md) read end-to-end, especially:
  - *Surface 1 — The AI Council (quarterly, 90 minutes)* — attendees, the standing agenda's seven items with timings, and the surface's purpose.
  - *Sequence and interlock across the ritual* — specifically why the council meets in Week 4 and not Week 12.
  - *Three ritual failure modes — Failure mode 1 — The council becomes a status meeting* — the diagnosis and the correction (compress the operating-loop read; bring specific decision asks on the remaining six items).
- [Chapter 03](../03-operational-instruments-decision-log-status-report-risk-register.md) re-read for the decision-log entry shape the council's output will take.
- [Chapter 04](../04-vendor-and-external-partner-management.md) re-read for the quarterly portfolio review's output page (the vendor-portfolio item on the council's standing agenda).
- A single Markdown file.
- A timer.
- (Optional) Exercise 01's service catalog and Exercise 02's vendor portfolio in hand — the slots and vendors the packet will cite are then specific to your chosen organisation rather than generic.

## Setup

Create `ai-council-week-4-packet.md` with this skeleton:

```markdown
# AI Council — Week 4 Packet — Q<N> <YYYY>

**Chair:** `head-of-ai-governance` (level 60).
**Attendees:** enablement lead (me), `senior-ai-governance-architect` (level 50),
  `ai-risk-engineer` (level 25), `ai-governance-analyst` (level 15), industry counsel
  where applicable (list by BU), CAIO observer seat (if present).
**Duration:** 90 minutes. **Format:** in person for council quorum; hybrid for observers.

---

## Agenda in minutes

- 00:00–00:10 — Item 1: Operating-loop read (lead).
- 00:10–00:20 — Item 2: Service-catalog review (lead).
- 00:20–00:35 — Item 3: Risk-register escalations (lead with risk-engineer).
- 00:35–00:55 — Item 4: Policy stack re-read (lead with architect).
- 00:55–01:10 — Item 5: Vendor-portfolio review (lead with ops analyst).
- 01:10–01:20 — Item 6: Incident patterns (lead with risk-engineer).
- 01:20–01:30 — Item 7: Next-quarter preview (lead).

---

## Item 1 — Operating-loop read (10 minutes)
<ten-minute script, misses-first>

## Item 2 — Service-catalog review (10 minutes)
<slot-by-slot read with one specific deprecation ask>

## Item 3 — Risk-register escalations (15 minutes)
<two escalation asks, each shaped as a council decision>

## Item 4 — Policy stack re-read (20 minutes)
<two policy asks, each shaped as a council decision>

## Item 5 — Vendor-portfolio review (15 minutes)
<quarterly portfolio page with one specific certification lapse ask>

## Item 6 — Incident patterns (10 minutes)
<quarter's incidents, fold-back status, open after-action items — read, not decision>

## Item 7 — Next-quarter preview (10 minutes)
<two-to-three-line signal of focus; not commitment>

---

## Appendix A — Draft decision-log entries the council is expected to sign

<three to five draft entries at Chapter 03 full shape>

---

## Appendix B — Debrief
<entries>
```

Set your timer to 65 minutes. Treat the final 10 as debrief-and-margin.

## The quarter's raw inputs

Pick the organisation you used in Exercise 01 — or, if you skipped Exercise 01, one of the four sample organisations the module's exercises use (consultancy, health system, bank, ed-tech). The seven inputs below are the raw signal the operating loop has produced over the quarter's first three weeks; they are the *source material* the packet converts into council-shaped asks. The drill is specifically about the conversion.

### Input 1 — Operating-loop evidence from Weeks 1–3

> 14 status reports since the quarter opened (one per week this quarter and 11 from the prior quarter's final two weeks that still cite open items). Three at-risk items have run across all three weeks without closure: (a) first-contact-resolution rollout in the service team has outcome movement but a policy gap on the policy-grounded-Q&A surface; (b) HR partnership on L&D delivery is behind; (c) the regulated-BU Copilot adoption metric missed Q(last) target by 4 points. Seventeen in-flight items; four blocked items; 23 decision-log entries this quarter so far.

### Input 2 — Service-catalog monthly deep dive (prior month)

> The Outcome Measurement slot's ad-hoc read SLA is set at 10 business days; actual median response is 14 business days; slot staffing is the ops analyst alone. The slot's demand has grown 40% over two quarters. The Incident Support slot has handled 2 incidents this quarter with the SLAs met. The Pilot Design and Operation slot has delivered the pilot charter SLA in all five pilots this quarter. A dormant slot has been flagged: a "custom-tool training session" subslot inside Training and Enablement has not been requested in two consecutive quarters.

### Input 3 — Risk-register escalations

> Four items on the register have crossed thresholds that per Chapter 03 escalate to the AI council as program-level risks: (a) the three-team documentation signal pattern from last quarter is now a five-team signal — risk of program-level training gap; (b) Vendor X SOC 2 renewal remains unconfirmed with 30 days to gate (down from 40 last Thursday); (c) the HR partnership blocked status has not resolved in six weeks — program-level risk to L&D delivery; (d) the regulated-BU scorecard miss's correction plan is tracking but the plan's third checkpoint is at risk.

### Input 4 — Policy stack signals

> The policy-grounded-Q&A surface in the service-team rollout has surfaced a specific data-handling SOP gap — operators cannot route a specific class of question without ambiguity, and the SOP is silent. The governance co-author path estimates 12 business days once scope is signed. Separately, the industry-flavour counsel for the regulated BU has flagged that the new regulator guidance from last quarter changes what the organisation's intake questionnaire has to carry — a policy stack edit is proposed but not yet signed.

### Input 5 — Vendor portfolio quarterly review (output from Chapter 04's review)

> Three vendor decisions have come out of this quarter's portfolio review: (a) the training-production agency's "field-signal openness" criterion is at risk — the last two field-report cycles were not folded into the role-based-playbook revisions and the evidence surface is bare; (b) the primary tooling vendor is 28 months into a 36-month contract; field evidence warrants a mid-contract re-selection (Chapter 04 Failure Mode 1 discipline); (c) a boutique AI expert consulted on the regulated-BU rollout did not file a conflict declaration — Chapter 04 archetype-4 criterion. The portfolio review is now the council's input.

### Input 6 — Incident patterns (prior quarter's fold-back)

> Two incidents in the prior quarter are now fold-back-complete per mod-109. One after-action item is open: a champion-community signal pattern that should have triggered the incident path two weeks earlier than it did; a routing-rule update to the community charter is proposed but has not yet been published.

### Input 7 — Next-quarter signals

> Two initiatives are expected to land in the next quarter: (a) the regulated-BU's industry-flavour rollout extends into a second BU with overlapping regulator exposure; (b) a commissioning brief for an internal sales-ops planning agent is at the three-stage-selection's extend gate and may move to pilot. Both are routine but worth signalling.

---

## Step 1 — Minutes 0–5: ground the ask shape (5 min)

Write at the top of your file the operative sentence from Chapter 05's Failure Mode 1 verbatim:

```markdown
> A council meeting that cannot produce 4–8 decision-log entries is a council meeting
> whose structure is being misused.
```

Below the quote, write a short list — one to two bullets — in your own words naming what distinguishes a "decision ask" from a "status report" item. The ground is Chapter 05's standing-agenda write-up: a council item is a decision ask when a reader can tell, in one sentence, *what is being asked of the council* and *what the council's decision will cause to happen in the operating loop*. A council item is a status report when a reader can only read what happened and cannot name what decision the item would produce.

**Checkpoint 1:**

- [ ] Chapter 05 Failure Mode 1 quote present verbatim.
- [ ] One-to-two bullet distinction in your own words.
- [ ] Time on the clock still under 5 minutes.

---

## Step 2 — Minutes 5–20: draft the ten-minute operating-loop read (15 min)

Fill in **Item 1** in the packet. The ten minutes is deliberately tight — Chapter 05 is explicit that the operating-loop read is a floor, not a ceiling, and that letting it swell into the rest of the agenda is the specific drift the council's failure mode is named for.

Required shape for the ten-minute script:

1. **One-minute opening** — one sentence naming where the quarter sits against the standing scorecard pattern. "Three at-risk items have run across the quarter's first three weeks; two are closed-condition-reached; one is on the council's escalation agenda today."
2. **Four minutes misses-first** — the at-risk and blocked items from the status reports, each named with its surface and the review date. Not a recap of each week — a consolidated read of the quarter's first three weeks.
3. **Two minutes in flight** — the top three to five in-flight items with the specific gates they are approaching.
4. **Two minutes decisions and risk delta** — the quarter's 23 decision-log entries at category-rollup, not line-by-line; the register's delta count and the two most consequential new openings.
5. **One minute hand-off** — the sentence that hands to Item 2 (service-catalog review). "That is the operating-loop read. The service-catalog review is the first item where the council has a specific ask, which is the deprecation call on the custom-tool training subslot."

The script is in prose, not bullets. Prose is the discipline that keeps the read to ten minutes; bullets expand to fill the time.

**Checkpoint 2:**

- [ ] Item 1 is roughly 400–600 words — a readable ten-minute script.
- [ ] At-risk and blocked items come before in-flight.
- [ ] The read ends with the sentence that hands to Item 2 and names Item 2's specific ask.
- [ ] No in-flight item takes more than one sentence.

---

## Step 3 — Minutes 20–35: draft the six council asks (15 min)

Write **Items 2 through 7** as decision asks at the specific shape Chapter 05 and Chapter 03 call for. Discipline per item:

**Item 2 — Service-catalog review: one deprecation ask.** Name the specific slot or subslot (the custom-tool-training subslot from Input 2), the specific deprecation criterion met (zero demand for two consecutive quarters, per Chapter 02), and the specific ask: "Council signs deprecation of the custom-tool-training subslot inside Training and Enablement; service catalog revision published in next week's Friday external face; staffing reallocated to the Outcome Measurement slot per Item 3's escalation." One paragraph.

**Item 3 — Risk-register escalations: two asks.** From Input 3, pick the two strongest candidates for council-level program-risk ruling. The three-team-now-five-team documentation signal (program-level training gap) and the Outcome Measurement slot staffing (operating-loop risk crossing the staffing threshold) are the natural pair. Each ask names: the risk's current signal, the categorical likelihood/impact read, the escalation threshold crossed, and the specific ruling requested — a mitigation authorisation, a staffing decision, an escalation to Surface 2 (the exec review) or Surface 4 (the functional-partnership renewal). One paragraph per ask.

**Item 4 — Policy stack re-read: two asks.** From Input 4, draft the two policy-stack decisions: (a) the service-team data-handling SOP scope sign-off (not the SOP itself — the scope the governance co-author will produce the SOP against, with a 12-business-day commitment); (b) the intake-questionnaire edit the regulator-guidance change requires. Each ask names what the council is signing specifically, who authors, what the review date is, and what cross-references into mod-103 the edit touches. One paragraph per ask.

**Item 5 — Vendor-portfolio review: one lapse ask.** From Input 5, draft the training-production agency's move to "under review" status per Chapter 04's three-state discipline. The ask names the specific criterion at risk (field-signal openness), the specific evidence that is missing, the remediation deadline, and the quarterly portfolio review's finding. One paragraph.

**Item 6 — Incident patterns: not a decision ask.** This item is read, not signed. Draft the ten-minute read: two incidents fold-back-complete, one after-action item open (the champion-community routing-rule update), the specific after-action status. If the council has a follow-up question that becomes a decision, log it; otherwise the item reads and closes.

**Item 7 — Next-quarter preview: not a commitment.** Two-to-three lines. The two initiatives from Input 7 as signals of focus. Chapter 05 is explicit: a signal of focus, not a commitment the lead will be measured against on Monday.

**Writing discipline across the six items:**

- Each ask opens with the ask ("Council signs deprecation of..." / "Council rules on escalation of..." / "Council signs the scope of..." / "Council confirms the move to under-review status of..."), not with the context. Chapter 05's Failure Mode 1 is the lead leading with context and running out of time for the ask.
- Every ask names the specific operating-loop consequence the council's sign-off will cause. "Catalog revision published in next week's Friday external face" is specific; "we will update the catalog" is not.
- Every ask names the cross-reference the decision-log entry (Appendix A) will carry into the other instruments (status report, risk register, vendor portfolio).
- Items 6 and 7 are the only non-decision items on the standing agenda. Everything else is a specific ask.

**Checkpoint 3:**

- [ ] Item 2 opens with "Council signs deprecation of..." (or the equivalent ask verb).
- [ ] Items 3, 4, and 5 contain a total of five decision asks (two + two + one).
- [ ] Each ask names the specific operating-loop consequence the sign-off will cause.
- [ ] Items 6 and 7 are not phrased as asks.
- [ ] No ask exceeds one paragraph.

---

## Step 4 — Minutes 35–55: draft Appendix A's decision-log entries (20 min)

Open **Appendix A**. Draft three to five of the council's expected decision-log entries at full Chapter 03 shape. The entries are not yet signed — this is the pre-council draft the chair and the lead walk into the session with — but each entry is at the full shape a signed entry would take.

Pick three to five from the six asks in Items 2–5:

- The custom-tool-training subslot deprecation (Item 2).
- The program-level training gap escalation ruling (Item 3a).
- The Outcome Measurement slot staffing authorisation (Item 3b).
- The service-team data-handling SOP scope sign-off (Item 4a).
- The intake-questionnaire edit sign-off (Item 4b).
- The training-production agency's move to under-review status (Item 5).

For each entry, include every required field from Chapter 03:

- Decision ID.
- Date (the council's Week-4 date).
- Author (`head-of-ai-governance` chairs; the council is the decision author for council-signed entries).
- Scope.
- Decision (one sentence).
- Why (two to four sentences).
- Dissent (named; if anticipated — "architect dissent likely on scope of SOP coverage; position will be recorded" — flag ahead; if no dissent is anticipated, write "no dissent surfaced" explicitly).
- Review date.
- Cross-references.

Two disciplines specific to council entries:

- The author field is the council (chaired by `head-of-ai-governance`), not the lead. The lead drafted the ask; the council signs. The log entry attributes the decision to the surface it was made on.
- The dissent field is especially non-optional for council entries because the council is a multi-party surface. A pre-council packet whose dissent field is empty on every draft entry is a packet that has not thought about what the architect, the risk engineer, or the industry counsel is likely to disagree with. Writing the anticipated dissent into the draft is the discipline that keeps the council session itself short — the dissent has already been surfaced in writing and the session confirms rather than discovers it.

**Checkpoint 4:**

- [ ] Three to five draft entries at full Chapter 03 shape.
- [ ] Every entry's author field is the council (chair + co-signers), not the lead alone.
- [ ] Every entry has a non-empty dissent field with the specific anticipated dissenter named by role (if any).
- [ ] Every entry has a review date.
- [ ] Every entry carries at least one cross-reference into the status report, the risk register, the service catalog, the vendor portfolio, or the policy stack.

---

## Step 5 — Minutes 55–65: red-team the packet against Failure Mode 1 (10 min)

Open **Appendix B**. Read the packet start to finish and answer four red-team prompts, one to two sentences each.

```markdown
## Debrief — red-teaming against Failure Mode 1

1. **If the chair compresses the operating-loop read to five minutes instead of ten, which item do you expand into the recovered five, and which specific decision does the extra time let the council sign that it otherwise would not?**
   <answer>

2. **Which of the six decision asks is most likely to collapse into a status update under council pressure ("tell us more about the context first")? Which sentence in your Item is the leak surface?**
   <answer>

3. **Which Appendix A entry's dissent field is weakest — the specific anticipated dissenter is vague ("someone might object") rather than named by role and position?**
   <answer>

4. **If the council runs out of time and only three of the six decision asks are signed in the session, which three do you prioritise and what specific operating-loop consequence does each cause in the week after?**
   <answer>
```

**Checkpoint 5:**

- [ ] All four prompts answered.
- [ ] Prompt 1 names a specific item and a specific decision (not "I would spend more time on policy").
- [ ] Prompt 2 names a specific sentence from your own writing (quoted or paraphrased).
- [ ] Prompt 3 names a specific entry and a specific dissenter-by-role (not "the architect might object to something").
- [ ] Prompt 4 names three specific operating-loop consequences for the three prioritised asks.

---

## Deliverable

- `ai-council-week-4-packet.md` — one file with:
  - A header naming the chair, the attendees, and the duration.
  - A minute-indexed agenda.
  - Items 1–7 at full shape.
  - Appendix A with three to five draft decision-log entries at Chapter 03 full shape.
  - Appendix B with the four-prompt red-team debrief.

## Expected output shape

Roughly 3.5–5 pages of Markdown. Item 1 (operating-loop read) runs ~400–600 words; Items 2–5 run one paragraph each with the ask shape, totalling 400–700 words; Items 6–7 are brief; Appendix A carries three to five full-shape decision entries (the bulk of the page count); Appendix B is terse. If the file is running past six pages, Items 2–5 have probably absorbed context that belongs in the operating-loop read or in the referenced status-report archive — Chapter 05's packet-shape discipline is that each ask is one paragraph.

## Checkpoint — self-evaluation

- [ ] Item 1 is a ten-minute script in prose, misses-first, with a specific hand-off sentence to Item 2.
- [ ] Items 2–5 contain a total of six specific decision asks (one + two + two + one), each opening with the ask verb and naming the operating-loop consequence of the sign-off.
- [ ] Items 6 and 7 are not phrased as asks.
- [ ] Appendix A has three to five full-shape decision-log entries, each attributed to the council as author, each with a non-empty dissent field.
- [ ] No ask exceeds one paragraph in the agenda write-up.
- [ ] The packet is defensible as a surface that can produce 4–8 decision-log entries in a 90-minute session (Chapter 05's lower-and-upper-bound discipline).
- [ ] At least one cross-reference from a council ask to a Chapter 04 vendor-portfolio decision, a Chapter 03 risk-register item, a Chapter 02 service-catalog slot, or a mod-103 policy-stack artefact.
- [ ] `<!-- needs-research: ... -->` is used wherever an organisational fact (specific SOC 2 attestation dates, specific regulator-guidance sections, specific internal SOP IDs) is missing. No invented facts.

## Common failure modes

- **Operating-loop read swells to 25 minutes and the rest of the agenda collapses.** The report is dense, interesting, and the lead is comfortable in it. Chapter 05's Failure Mode 1 is this exact pattern: the lead is bringing a read without an ask, and the council's structure is being misused. The correction is to compress the read to ten minutes in prose and to lead each remaining item with its decision ask verb — "Council signs...", "Council rules on...", "Council confirms..." — so the session's shape is signing decisions, not receiving status.
- **Asks phrased as status updates.** "We have a documentation gap across five teams" is a status update; "Council rules on escalation of the five-team documentation signal as a program-level training gap, with a specific authorisation for the ops analyst to spend eight hours on next week's cross-team documentation pass and a review date two weeks out" is a decision ask. The ask verb and the specific operating-loop consequence are the two sentence-level markers.
- **Dissent anticipated as a generic "someone might push back."** The council is a multi-party surface; the pre-packet draft is strong only when the anticipated dissenter is named by role and the specific position is captured. "The architect may dissent on the SOP's scope specifically on the policy-grounded-Q&A surface's coverage of PHI-adjacent data" is a strong anticipated dissent; "some pushback expected" is the drift toward the empty dissent field that Chapter 03 Drift 1 names as a quiet failure.
- **Service-catalog ask adds a slot rather than deprecating one.** The temptation under council pressure is to name a new slot the council can sign off on; the chapter's discipline is the opposite — a deprecation is harder politically than an addition, and the council is the surface where politically hard calls are made. A packet with only additions is a packet that has not done the hard work the council exists for.
- **Incident patterns (Item 6) absorbed by a decision ask.** The temptation is to turn the open after-action item into a decision ask to fill the slot. Chapter 05 is explicit that Item 6 is a read; if the council has a specific question that turns into a decision, log it, but do not pre-shape the item as an ask. The read is the specific surface's purpose.
- **Next-quarter preview (Item 7) hardens into a commitment.** "The regulated-BU rollout will land in Q(next) Week 8" is a commitment the Monday triage will be measured against. Chapter 05 is explicit: Item 7 is a signal of focus. If the lead needs the council to commit on a specific landing date, that is a decision ask for a future council session, not a preview.
- **Appendix A entries' author field says "the enablement lead."** Council-signed entries are council-authored; the lead drafted the ask, the council signed. The author field reflects the signing surface, not the drafting surface. Chapter 03's required field is explicit.
- **The packet cites generic surfaces for cross-references.** "Policy stack" is a surface; "mod-103 Chapter 05's data-handling SOP, specifically Section N" is a cross-reference. Chapter 03's interlock is strong only when the citations are specific.
- **Six decision asks become seven or eight.** More asks is not better; the council cannot sign more than 4–8 entries per session and the packet that over-stuffs the agenda is a packet that produces status items (what did not get signed) rather than decisions (what did). If more than six asks are candidate-ready, prioritise ruthlessly and route the rest to the next council session's draft agenda.

## What this lab prepares you for

The AI council is the surface where the operating loop's hardest calls are signed. Chapter 05 names the specific failure the surface drifts into — a status meeting — and names the specific correction: compress the operating-loop read, bring specific decision asks on every other item. The packet is the written surface of the correction. Running the drill once on a simulated quarter's inputs is the cheapest way to build the muscle before live Week-4 councils require it under the compound pressure of an unsigned vendor renewal above the delegated ceiling, a policy edit with industry-counsel friction, and a scorecard miss whose correction plan is about to slip. The ask verb, the one-paragraph ask shape, the author-field discipline on council entries, and the anticipated-dissent discipline are the specific instincts the drill builds; once they are automatic, the council session itself is short, the decisions are signed cleanly, and the quarter's operating depth is set in Week 4 rather than discovered in Week 12.
