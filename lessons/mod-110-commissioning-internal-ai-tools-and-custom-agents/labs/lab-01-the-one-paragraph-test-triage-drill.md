# Lab 01 — The One-Paragraph Test Triage Drill

**Duration:** 45–60 minutes
**Format:** guided solo authoring — triage five simulated inbound AI-request intake items through the Chapter 01 one-paragraph test, produce a one-line call on each (commission / vendor-shaped / policy-shaped / measurement-shaped / return-to-intake), and name the specific gap that drives the call
**Grounding chapters:** [01 — The Commissioner Stance — Not the Builder](../01-the-commissioner-stance-not-the-builder.md) (the one-paragraph test and the four peers); passing references to [mod-102 Chapter 01](../../mod-102-selecting-and-rolling-out-ai-tools/01-the-three-stage-selection-decision.md) (vendor-shaped selection), [mod-103](../../mod-103-policy-co-authoring-with-governance/README.md) (policy-shaped routing), and [mod-106](../../mod-106-outcome-measurement-and-executive-reporting/README.md) (measurement-shaped routing)

## Objective

Build the sentence-level muscle of the **one-paragraph test**: the four-line check Chapter 01 names as the first discipline a commissioner runs before accepting a request as a commission. The test is *what happens before the brief is drafted*, and it is the specific discipline that keeps the commissioning pipeline from filling with mis-routed requests the engineering family will not build.

The chapter writes the test's four lines:

1. The problem is named at the workflow step.
2. The commercial envelope has been checked, and no envelope tool or reasonable commercial point tool satisfies the problem.
3. A maintenance owner exists and is nameable today (not a role abstraction).
4. The business outcome is measurable on the mod-106 framework.

A request that passes all four lines becomes a commission and moves to Chapter 02 for the brief. A request that fails any one line returns to intake with the specific gap named — and sometimes with a redirect to mod-102 (if the commercial envelope was never run), mod-103 (if the request is policy-shaped in disguise), or mod-106 (if the request is a measurement question pretending to be a build).

Chapter 01 is explicit: *the commissioner's first discipline is to **not commission** more than it is to commission.* This lab is the drill against that discipline.

This lab is not Exercise 01. Exercise 01 produces a full signed commissioning brief for one deliberately-chosen commission; the lab operates one layer above, on the triage that decides *whether a given request even gets to the brief*. Running the triage on a batch of five inbound requests in forty-five minutes is the calibration for running the same triage in the live intake conversation, under business-sponsor pressure to "start building it."

## Prerequisites

- Chapter 01 read end-to-end, especially:
  - *The one-paragraph test a request has to pass before it becomes a commission* — the four lines.
  - *The four peers the commissioner coordinates* — so a "return-to-intake with redirect" call can name the right peer (or the right adjacent module).
  - *The three postures that collapse the role on contact with an engineering team* — posture 1 (designer) often starts as "we accept this request as a commission and start drafting an architecture-shaped brief," which this test is designed to block.
- A single Markdown file.
- A timer.
- (Optional) Exercise 01 complete, so the commission you chose there is a known reference for "what a request that passes looks like."

## Setup

Create `one-paragraph-test-triage.md` with this skeleton:

```markdown
# One-Paragraph Test Triage — <date>

**Intake window:** one simulated week in a <chosen organisation>.
**Commissioner:** AI Enablement Lead (me).
**Routing targets I will use:**
- Commission → Chapter 02 brief draft.
- Vendor-shaped → mod-102 three-stage selection (name the right stage).
- Policy-shaped → mod-103 (name the specific artefact — AUP, data-handling SOP, intake questionnaire).
- Measurement-shaped → mod-106 (name the specific framework slot).
- Return-to-intake → specific gap plus the one-line question the requester must answer before re-submitting.

---

## Item 1 — <short title>
<the request, verbatim>

**One-paragraph test:**
- Line 1 (workflow-step problem): pass / fail — <one-sentence read>
- Line 2 (envelope checked): pass / fail — <one-sentence read>
- Line 3 (maintenance owner nameable today): pass / fail — <one-sentence read>
- Line 4 (outcome measurable on mod-106): pass / fail — <one-sentence read>

**Call:** <commission / vendor-shaped / policy-shaped / measurement-shaped / return-to-intake>
**If return-to-intake, specific gap:** <one sentence>
**Response to the requester:** <three sentences max>

---

## Item 2 — <...>
<same shape>

---

## Items 3–5 — <same shape>

---

## Debrief
<entries>
```

Set your timer to 50 minutes. Treat the final 5 as debrief-and-margin.

## The intake queue

Pick the organisation you used in Exercise 01 — or, if you skipped Exercise 01, one of the four sample organisations the module's exercises use (consultancy, health system, bank, ed-tech). The five requests below are generic enough that they can be read against any of the four; adapt role titles and team names to your chosen organisation.

Treat these as the five requests that landed in your intake channel this week. They are chosen so **each has a different passing line and a different failing line** — the shape of the triage practice depends on this. Do not peek at the debrief hints below each request until after you have scored it.

### Request 1 — "AI thing for important emails" (business-unit head)

> "We need an AI thing that reads our emails and tells us which ones are important. Everyone on my team is drowning. Can you spin up a commission?"

### Request 2 — "productionise the deal-triage prototype the consultant built" (deal-team partner, co-signed by a consulting firm's engagement lead)

> "The consulting team finished their engagement last week. The deal-triage agent they built for us is in daily use by the five of us on the deal team. We need the enablement team to productionise it — the consultants have offered to put a monthly retainer in place or hand it to your engineering team. Which does the enablement team prefer?"

### Request 3 — "coding assistant for the engineering org" (CTO)

> "I want to roll out a coding assistant to the whole engineering organisation this quarter. Build me one or pick one — whichever is faster. The board deck has it listed as a Q-end milestone."

### Request 4 — "clarify what the data-handling SOP says about external agents" (compliance lead)

> "Three different teams this quarter have asked me whether they can use [vendor X's] agent product with client-identifiable data. I don't think our data-handling SOP covers this cleanly. Can you commission a tool or a policy — whatever is appropriate — to resolve this?"

### Request 5 — "the scorecard says our CSM tool is red; can we build a better one" (VP of Customer Success, exec sponsor on the current CSM rollout)

> "The scorecard shows the CSM copilot we rolled out last quarter is not moving QBR-preparation-time. The engineer tells me the eval harness is green. I'd like to commission a replacement — can you start the brief?"

---

## Step 1 — Minutes 0–5: ground in the four lines (5 min)

Re-read Chapter 01's *The one-paragraph test* section and write the four lines verbatim at the top of your file, in order. Next to each line, write one sentence in your own words naming what a *failing* instance of this line typically looks like:

```markdown
**The four lines, each with a typical failure shape:**
1. Problem is named at the workflow step — fails when the request names a vibe ("we need an AI thing") or a tool shape ("we need an agent") rather than a workflow step where a specific baseline bites.
2. Commercial envelope has been checked — fails when the requester has not run the mod-102 three-stage selection, or when they ran it and the matrix pointed at Column 2/3 (a vendor tool) and they are short-circuiting to commission anyway.
3. Maintenance owner nameable today — fails when the requester names "the AI team" or "engineering" as the owner, or when no named human/team has committed engineer-days per month.
4. Business outcome measurable on the mod-106 framework — fails when the outcome is an adjective ("faster," "better"), a usage metric dressed as outcome ("80% adoption"), or an unmeasurable qualitative ("important," "helpful").
```

These four failure shapes are the specific fingerprints you are reading each request for in the triage.

**Checkpoint 1:**

- [ ] Four lines written verbatim with the typical failure shape in your own words.
- [ ] Time on the clock still under 5 minutes.

---

## Step 2 — Minutes 5–40: run the triage on each of the five requests (35 min — seven minutes per request)

For each of the five requests, work through the following micro-sequence in strict order. **Do not skip ahead to the call before scoring the four lines.** The whole point of the test is that the lines are scored first; the call is the consequence, not the input.

1. **Read the request twice.** First pass: what are they literally asking for? Second pass: what are they actually trying to get? The second pass is where "productionise it" sometimes turns out to mean "accept our vendor," and where "commission a tool" sometimes turns out to mean "clarify a policy."
2. **Score the four lines.** Pass / fail, one sentence per line. Do not add a "concerns" category — the point of the test is a yes/no gate, and a concerns-shaped line is a failing line dressed up as a pass. (Chapter 01 writes the test as a gate, not a scorecard.)
3. **Make the call.** One of five: commission, vendor-shaped (route to mod-102), policy-shaped (route to mod-103), measurement-shaped (route to mod-106), return-to-intake with a named gap. Use these rules:
   - All four lines pass → **commission**.
   - Line 2 fails *first* and the real answer is a vendor tool in an envelope that was never run → **vendor-shaped** (name the stage of mod-102 to route to).
   - Line 1 or Line 4 fails because the request is actually a policy question or a measurement question hiding under an AI framing → **policy-shaped** or **measurement-shaped** (name the specific mod-103 or mod-106 surface).
   - Line 1 fails because the problem cannot be named at the workflow step **and** no clean re-route exists → **return-to-intake** with the one-line question the requester has to answer before re-submitting.
   - Line 3 fails alone → **return-to-intake** with "name the maintenance owner before we can accept the request." Do not accept a TBD.
4. **Draft the three-sentence response to the requester.** Sentence 1 acknowledges the request specifically. Sentence 2 names the call and the reasoning in one line. Sentence 3 names the next step the requester should take (where to re-route, who to talk to, what to clarify). Three sentences is the ceiling; a longer response pulls the commissioner into product-manager posture before the brief is even on the table.

**Timebox discipline.** Seven minutes per request. If you are over, the request is probably getting a "return-to-intake" call and you are over-engineering the response — write the call, move on. In the live intake surface the budget per request is often lower than seven minutes; the drill's budget is deliberately generous because the muscle is not yet built.

**Debrief hints — read only after each request is scored.** Below each request is a short note on the shape of a defensible triage. Use these to check your work; do not treat them as canonical answers — your rephrasing and routing can differ as long as the four-line scoring is defensible.

### Request 1 debrief hint
A textbook example of a request that fails lines 1, 2, 3, and 4. "An AI thing that reads emails" is not a workflow-step problem (line 1 — fail), has almost certainly not been checked against the commercial envelope (line 2 — fail; Gmail, Outlook, and every major email client ships with "focused inbox" or "priority inbox" features), does not name a maintenance owner (line 3 — fail), and does not name a measurable outcome (line 4 — fail; "drowning" is an adjective). The call is almost always **return-to-intake with a redirect** — probably "run the mod-102 three-stage selection against vendor-X and vendor-Y's priority-inbox feature before bringing this back as a commission." Three-sentence response: acknowledge the drowning feeling specifically, name the redirect, name the person to talk to in Procurement.

### Request 2 debrief hint
The ClearView-pattern prototype inheritance from Chapter 03. This is **not** a one-paragraph-test question in the standard sense — the triage question is actually "is this a commission at all, or is it a vendor-shaped request wearing a commission costume?" Line 2 is the interesting line: the commercial envelope was never checked, and the consulting firm's retainer offer is a mod-107 Chapter 04 vendor contract, not a maintenance commitment (line 3 — fail). The correct triage is often **vendor-shaped → mod-102 three-stage selection** with a specific "the retainer offer is a procurement decision, not an enablement commission; the prototype itself gets the Chapter 03 productionize-worthiness assessment if the Column 4 pointer survives the selection decision." Name the call explicitly; do not accept the request as a commission without the mod-102 run.

### Request 3 debrief hint
"Build me one or pick one — whichever is faster" is the classic short-circuit around the mod-107 build-vs-buy matrix. Line 2 is the failure (the envelope has not been run); line 1 may actually pass (coding assistant at a specific workflow step — code authoring and review — with a measurable baseline is a legitimate workflow-step problem); line 3 is unclear; line 4 passes in principle. The correct call is **vendor-shaped → mod-102 three-stage selection**, not a commission. Chapter 01 is explicit that the commissioner protects the matrix by refusing to accept a commissioning request that short-circuits it. The three-sentence response: acknowledge the Q-end milestone pressure, name the selection decision as a prerequisite (a week, not a quarter, for a mature category like coding assistants), name the engineer manager or procurement lead who runs it.

### Request 4 debrief hint
A request that reads as "commission a tool" but is actually **policy-shaped**. The compliance lead's real question is "what does our policy say about external agents and client data" — which is a mod-103 Chapter 05 data-handling SOP question, not a commission. Line 1 fails (the problem is not at a workflow step — it is at a policy-stack layer); line 3 may be nameable but the scope is wrong. The call is **policy-shaped → mod-103** with a specific routing to the data-handling SOP owner (probably co-authoring or clarification, depending on the organisation). This triage decision is why Chapter 01 names mod-103 as one of the "mis-routed request" destinations explicitly.

### Request 5 debrief hint
The most interesting of the five. The VP's conclusion ("we need to commission a replacement") is the Chapter 01 **apologist-posture-at-intake** pattern from the other direction — rather than defending a failed commission, the sponsor is proposing a new commission to paper over the measurement signal from the current one. The four-quadrant diagnostic from Chapter 05 reads this as eval green / outcome red — which, per Chapter 05, is a brief revision conversation (return to Chapter 02 for Section 1 or Section 3 revisions), not an engineering escalation and emphatically not a new commission. The call is **measurement-shaped → mod-106** with a specific redirect to the workflow-interview round and the Chapter 02 brief revision. Line 4 is the interesting line: the outcome is measurable (QBR-preparation-time), but the interpretation of the current reading is being skipped. Three-sentence response: acknowledge the red reading, name the workflow-interview round and the four-quadrant diagnostic as the prerequisite before any replacement commission, name the follow-up meeting with the current CSM tool's maintenance owner.

**Checkpoint 2:**

- [ ] All five requests have four-line scores, a call, and a three-sentence response.
- [ ] No request is scored with a "concerns" or "it depends" category on any line.
- [ ] At least three different routing destinations are used across the five calls (commission, vendor-shaped, policy-shaped, measurement-shaped, return-to-intake — the five requests are designed to spread across at least four of them).
- [ ] No response to the requester exceeds three sentences.

---

## Step 3 — Minutes 40–50: cross-request pattern pass (10 min)

Open the file. Read your five scored items as a batch and answer four prompts in your debrief section:

```markdown
## Debrief — what the drill taught me

1. **Which of the five requests was hardest to score the four lines on, and which line was the ambiguous one?**
   <answer>

2. **Which request did you most want to accept as a commission that the triage actually routes elsewhere? What made the pull strong?**
   <answer>

3. **Which Chapter 01 posture (designer, product manager, apologist) was most active during the triage? Specifically, which sentence in which response was the posture starting to leak?**
   <answer>

4. **If you ran five fresh requests next week with these same five triage categories, what one word or phrase would you watch for in the request text as a signal of each category?**
   <answer>
```

**Checkpoint 3:**

- [ ] All four prompts answered, one to two sentences each.
- [ ] Prompt 3 names a specific sentence (quoted or paraphrased from your own responses), not a generic "I had to resist the urge."
- [ ] Prompt 4 names a specific word per category (five words total, one per category) — this is the fingerprint-recognition muscle that makes the next batch faster.

---

## Deliverable

- `one-paragraph-test-triage.md` — one file with:
  - A header naming the chosen organisation and the five routing targets.
  - A section per request with the four-line scoring, the call, the gap (if return-to-intake), and the three-sentence response.
  - The four-prompt debrief at the end.

## Expected output shape

Roughly 1.5–2 pages of Markdown. Each request's section is short — four scored lines, a call, a three-sentence response — the discipline is terseness, not depth. If the file is running past three pages, the drill has drifted into Chapter 02 brief-drafting territory and should be trimmed; the test is a gate, not a brief.

## Checkpoint — self-evaluation

- [ ] Every request has all four lines explicitly scored pass or fail, not "concerns" or "it depends."
- [ ] Every return-to-intake call names the specific one-line question the requester has to answer before re-submitting.
- [ ] Every vendor-shaped / policy-shaped / measurement-shaped call names the specific routing destination (which mod-102 stage, which mod-103 artefact, which mod-106 surface) — "send them to mod-103" without naming the artefact is a defer, not a route.
- [ ] No response to the requester exceeds three sentences.
- [ ] The debrief names one specific sentence from your own writing where a Chapter 01 posture was starting to leak.
- [ ] At least three of the five routing destinations are used (the five requests are shaped to spread across them; if your calls are all "commission" or all "return-to-intake," re-read the requests and re-score).

## Common failure modes

- **Scoring "concerns" instead of pass/fail.** The one-paragraph test is a gate, not a scorecard. A line that is "unclear" or "concerning" is a failing line — the requester has not produced the evidence the line asks for, and the triage call is "return-to-intake with 'please clarify X' as the question." A concerns-shaped line is a hidden pass that lets the request through on sympathy.
- **Accepting a request as a commission because the sponsor is senior.** Request 3 is the CTO; request 5 is the VP of Customer Success. Neither seniority resolves the one-paragraph test. If a senior sponsor's request fails lines 1–4, the response is still return-to-intake or a re-route — the three-sentence response acknowledges the seniority specifically but routes anyway. Chapter 01 names this as the commissioner's authority being brief-shaped, not positional.
- **Accepting a prototype-inheritance request as a commission without running Chapter 03.** Request 2's correct triage often goes to mod-102 selection first (is there a vendor tool?) and *then*, if the pointer survives, to Chapter 03's productionize-worthiness assessment — not to Chapter 02's brief drafting. Skipping to the brief is the Chapter 01 designer-posture pattern at the intake surface.
- **Over-long responses to the requester.** A six-sentence response starts to explain the enablement program's intake process, the mod-107 matrix, and the mod-106 framework to someone who did not ask for the explanation. Three sentences is the ceiling. If the requester wants depth, they can schedule the follow-up conversation named in sentence 3.
- **Not naming the specific re-routing destination.** "Send them to Procurement" is not a route; "the mod-102 three-stage selection decision run by the procurement lead for the coding-assistant category, which typically takes a week for a mature category" is. Vagueness at the route is a defer; the triage is designed to be crisp.
- **Treating the triage as a one-way filter.** Some requests that fail the one-paragraph test today will pass in two weeks after the requester has run the envelope selection or named a maintenance owner. The response acknowledges this explicitly; the re-submission path is named; the drill's purpose is to keep weak requests out of the brief queue until they are strong, not to reject them forever.

## What this lab prepares you for

Exercise 01 assumes a request has passed the one-paragraph test — the chosen commission from the exercise's four sample organisations is a commission by stipulation. In production, the triage is what gets you from "every AI request that lands on my desk" to the small set of requests that become briefs. Running the drill once on five contrived requests is the cheapest way to build the sentence-level muscle before live intake requires it under business-sponsor pressure. The five routing calls — commission, vendor-shaped, policy-shaped, measurement-shaped, return-to-intake — are the commissioner's intake-surface vocabulary; once they are automatic, the intake conversation itself takes minutes rather than the half-hour discovery session that filling in the briefs' first drafts otherwise costs. The one-paragraph test is explicitly a discipline of **not commissioning** more than it is of commissioning; the drill is the surface that builds the not-commissioning muscle.
