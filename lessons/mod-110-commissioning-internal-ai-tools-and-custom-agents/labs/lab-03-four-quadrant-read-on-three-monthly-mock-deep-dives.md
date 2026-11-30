# Lab 03 — Four-Quadrant Read on Three Monthly Mock Deep-Dives

**Duration:** 60–75 minutes
**Format:** guided solo authoring — walk three mocked monthly deep-dive readings (one eval-green/outcome-red, one eval-red/outcome-green, one eval-red/outcome-red) on the same commissioned tool; for each, produce the four-quadrant diagnosis, the specific commissioner move, the brief-section or Section 8 slot the move touches, and a red-team pass against the Chapter 01 apologist posture
**Grounding chapters:** [05 — Measuring Commissioned Tools on the Rollout Framework](../05-measuring-commissioned-tools-on-the-rollout-framework.md) (the two surfaces, the two temptations, the four-quadrant diagnostic, the three cadences, the red-team re-run cadence, the retirement conversation); [01 — The Commissioner Stance — Not the Builder](../01-the-commissioner-stance-not-the-builder.md) (posture 3 — the apologist); [06 — Signing Surfaces, Maintenance Commitments, and the Hand-Off Calendar](../06-signing-surfaces-maintenance-and-handoff-calendar.md) (Hand-Off 4 — the graduate-or-retire review)

## Objective

Build the commissioner's diagnostic muscle on the **four-quadrant read** (eval × outcome, each green or red). Chapter 05 is explicit that the four-quadrant table is the commissioner's single most useful instrument; the two temptations the chapter is named against — substituting the eval harness for the outcome metric, and building a bespoke dashboard — are failure modes that collapse specifically when the commissioner reports only the surface that is greener today.

The output is three monthly deep-dive readings on the same commissioned tool across three consecutive months, each producing (i) the four-quadrant diagnosis, (ii) the specific commissioner move named in Chapter 05's quadrant table, (iii) the brief-section or Section 8 slot the move touches, and (iv) a red-team pass against the Chapter 01 apologist posture — the specific sentence in the deep-dive that would drift into theatre if left unchecked. A one-paragraph composite read across the three months closes the drill — a tool whose four-quadrant pattern shifts from eval-green/outcome-red to eval-red/outcome-red over two months is on a different trajectory than a tool that stays in eval-green/outcome-red; the composite is what the Chapter 06 Hand-Off 4 graduate-or-retire review would read.

This lab is not Exercise 04. Exercise 04 authors the full measurement plan — six sections including a scorecard-slot mock-up and a retirement-criteria statement — for a commissioned tool approaching acceptance. The lab operates one layer below, on the live reading of three consecutive months of data **after** the measurement plan is in place, which is where the apologist posture most often arrives on the scorecard.

## Prerequisites

- Chapter 05 read end-to-end, especially:
  - *The two temptations that collapse into an internal-build scorecard*.
  - *The two measurement surfaces and who owns each*.
  - *The eval-harness-to-outcome-metric gap and what it tells the commissioner* — the four-quadrant table with the diagnosis and move per quadrant.
  - *The three cadences the measurement plan runs on* — especially the monthly cadence shape.
  - *The retirement conversation*.
- Chapter 01 re-read, specifically posture 3 (apologist).
- Chapter 06's *Hand-Off 4 — Graduate-or-retire review* read for the quarterly surface the monthly readings feed into.
- A single Markdown file and a timer.
- A chosen organisation and a chosen commission (carry from Exercise 01 if you did it; otherwise pick one of the four organisations the module's exercises use — the ticket-triage copilot opening Chapter 05 is a clean default).

## Setup

Create `four-quadrant-mock-deep-dives.md` with this skeleton:

```markdown
# Four-Quadrant Mock Deep-Dives — <rollout> — <date>

**Commissioned tool under read:** <one line — e.g., "contact-centre ticket-triage copilot">
**Section 3 outcome metric:** <name, baseline, target, confidence band>
**Section 3 workflow metric:** <name, baseline, target>
**Section 3 usage-as-sanity-check floor:** <name, floor>
**Engineer's eval harness metrics:** <one line — e.g., "step correctness, guardrail-trigger accuracy, cost per query, latency">

---

## Month 1 — <month name> deep-dive
**Readings:**
- Outcome metric: <value with confidence band> → <green / red>
- Workflow metric: <value> → <green / red>
- Usage floor: <value> → <above / below floor>
- Eval harness: <value> → <green / red>

**Four-quadrant diagnosis:** <one of four>
**Diagnosis read (one paragraph):** <...>
**Chapter 05 named move:** <...>
**Brief-section or Section 8 slot the move touches:** <...>
**Red-team against Chapter 01 posture 3 (apologist):** <specific sentence that would drift, and the fix>

---

## Month 2 — <same shape>

---

## Month 3 — <same shape>

---

## Three-month composite read
<one paragraph: what the trajectory across three months says that any single month's read does not — specifically whether the tool is drifting toward Chapter 06 Hand-Off 4's retire outcome or stabilising toward continue>

---

## Debrief
<entries>
```

Set your timer to 70 minutes. Treat the final 10 as debrief-and-margin.

---

## Step 1 — Minutes 0–10: ground in the four quadrants and seed the commission (10 min)

Re-read Chapter 05's four-quadrant table (in the *The eval-harness-to-outcome-metric gap and what it tells the commissioner* section). Write it from memory in your file (not pasted verbatim — the point is to internalise the shape):

```markdown
**The four-quadrant diagnostic (Chapter 05):**

| Eval harness | Outcome metric | Diagnosis | Move |
|---|---|---|---|
| Green | Green | <...> | <...> |
| Green | Red | <...> | <...> |
| Red | Green | <...> | <...> |
| Red | Red | <...> | <...> |
```

Fill it in from memory; check against the chapter after you have written each row.

Then seed the commission. If you carried a commission from Exercise 01, copy its Section 3 outcome metric, workflow metric, and usage floor into the header block. If you did not do Exercise 01, use this sample seed for a contact-centre ticket-triage copilot:

- **Outcome metric:** first-contact resolution rate on tier-1 contact-centre tickets, baseline 68%, target 72% with a 95% confidence band of ±2%.
- **Workflow metric:** average triage time per ticket, baseline 2 minutes 10 seconds, target 1 minute 30 seconds.
- **Usage floor:** 60% of eligible agents active weekly.
- **Eval harness:** step correctness on labelled test set (baseline on acceptance 92%, floor 85%), guardrail-trigger accuracy (baseline 98%, floor 95%).

**Checkpoint 1:**

- [ ] Four-quadrant table in your file, filled in from memory, checked against Chapter 05.
- [ ] Section 3 metrics named with baseline and target.
- [ ] Eval-harness metrics named with baseline and floor.
- [ ] Time on the clock still under 10 minutes.

---

## Step 2 — Minutes 10–50: walk the three mock months (40 min — about thirteen minutes per month)

You will walk three consecutive months on the same tool. The three monthly readings are deliberately chosen to put the tool in three different quadrants in a specific order:

- **Month 1 — eval green / outcome red** (temptation 1 of the internal-build scorecard most active).
- **Month 2 — eval red / outcome green** (a different diagnostic altogether, with a specific maintenance-owner conversation).
- **Month 3 — eval red / outcome red** (the quadrant Chapter 05 names as "the tool is decaying").

The question the composite read answers is whether this three-month pattern is a tool on a retirement trajectory, or whether some specific action between month 2 and month 3 would plausibly have prevented the collapse into month 3's double-red.

For each month, do the following five-step micro-sequence. The timebox is roughly thirteen minutes per month — generous because each month's read is nontrivial, and tightening to seven minutes in the live monthly cadence is the real-world calibration this lab builds toward.

### Micro-sequence per month

1. **Record the simulated readings.** Pick plausible numbers that land the tool in the target quadrant. Example for Month 1 (eval green / outcome red) using the ticket-triage seed: step correctness 92% (green), guardrail-trigger accuracy 98% (green), first-contact resolution 69% (within the pre-rollout confidence band — red, because it has not moved against baseline), triage time 2:08 (within noise — red), usage 72% (above floor — sanity check passes). Record each value with its colour judgement.
2. **Diagnose the quadrant.** Name it exactly as Chapter 05 names it — "eval-harness success, business-outcome failure" for month 1, for example. Write the one-paragraph diagnosis read in your own words — what this specific quadrant means for *this* commission (the ticket-triage copilot, not a generic tool).
3. **Name the Chapter 05 move verbatim-then-adapted.** First state the chapter's named move for the quadrant (e.g., for eval green / outcome red: "Workflow-interview round under mod-106 Chapter 01's qualitative-ground-truth surface; the Section 1 or Section 3 of the brief is almost certainly wrong; return to Chapter 02 for a brief revision, not an engineering escalation"). Then adapt the move to your specific commission in one or two sentences — which specific operators get the workflow interview, who conducts it, what specific hypothesis is being tested (e.g., "operators are routing low-complexity tickets correctly, but the copilot's outputs on high-complexity tickets are being ignored, and the outcome metric is dominated by the high-complexity segment").
4. **Name the brief-section or Section 8 slot the move touches.** This is what makes the move operable: the Chapter 02 brief revision triggers Section 1 or Section 3; an engineering escalation triggers Section 7 (the maintenance-owner commitment); a workflow-interview round triggers Section 8's champion-list binding. Name the specific slot and what the revision looks like.
5. **Red-team against Chapter 01 posture 3 (the apologist).** Write the specific sentence a drifting deep-dive would contain — the sentence that reports only the greener surface, blames the measurement, invokes "early days," or substitutes attribution noise for the diagnosis. Then write the corrected sentence. The lab's muscle is on this red-team: the apologist posture collapses specifically when the commissioner, under scorecard pressure, writes "step correctness is tracking well" as the headline. The red-team pass forces the headline to be the outcome metric, with the eval-harness number below the fold.

### Month 1 — eval green / outcome red (sample seed; adapt freely)

Suggested readings on the ticket-triage copilot seed:

- Outcome (first-contact resolution): 69% (baseline 68%, target 72%, confidence ±2% — within the pre-rollout band → **red**).
- Workflow (triage time per ticket): 2:08 (baseline 2:10, target 1:30 — within noise → **red**).
- Usage (agents active weekly): 72% (floor 60% — floor passes).
- Eval harness: step correctness 92% (floor 85% — **green**); guardrail-trigger accuracy 98% (floor 95% — **green**).

The diagnosis is eval-harness success, business-outcome failure. The named move is the workflow-interview round under mod-106 Chapter 01; the brief revision lands in Section 1 or Section 3. The apologist-posture drift: reporting step correctness as the deep-dive's headline. The corrected sentence: the outcome metric is the headline (within confidence band of the baseline, no evidence of shift at one month), with the eval harness as a supporting indicator in the addendum.

### Month 2 — eval red / outcome green (sample seed; adapt freely)

Suggested readings:

- Outcome (first-contact resolution): 71% (within confidence band of the target → **green**; not a landed target yet but a defensible upward direction).
- Workflow (triage time per ticket): 1:42 (closer to target → **green**).
- Usage: 74% (floor passes).
- Eval harness: step correctness 86% (floor 85% — **red**, on the edge); guardrail-trigger accuracy 96% (floor 95% — on the edge); cost per query up 15% over acceptance baseline.

The diagnosis is eval-harness regression against a still-green outcome. Chapter 05 names this "fragile posture: a further eval-harness drop may collapse the outcome." The named move is an engineering escalation under Chapter 02 Section 7 maintenance commitment — conversation with the maintenance owner's manager about whether the engineer-days-per-month commitment is sized correctly. The brief-side slot is Section 7 (the maintenance owner's commitment shape). The apologist-posture drift: ignoring the eval-harness red because the outcome is tracking green ("we're hitting the target, don't fix what isn't broken"). The corrected sentence: the eval-harness red is a leading indicator; the workflow-interview round should confirm whether operators are compensating for the model's degradation in ways that may collapse in the next month.

### Month 3 — eval red / outcome red (sample seed; adapt freely)

Suggested readings:

- Outcome (first-contact resolution): 66% (below baseline — **red** with stronger signal than month 1; baseline-crossing move).
- Workflow (triage time per ticket): 2:25 (above baseline — **red**).
- Usage: 68% (floor still passes, but trending down).
- Eval harness: step correctness 81% (below floor — **red**); guardrail-trigger accuracy 93% (below floor — **red**); cost per query up 28%.

The diagnosis is both surfaces regressing in parallel — the tool is decaying. Chapter 05 is explicit: the move is incident-path adjacency if the regression is sharp, or an immediate graduate-or-retire conversation rather than a deferred one. The brief-side slot is primarily Section 7 (maintenance resourcing failing) and secondarily the Chapter 06 Hand-Off 4 graduate-or-retire review's retire path. The apologist-posture drift here is strongest: inventing a named structural cause ("concurrent process change in the contact-centre; this is attribution noise") without evidence. The corrected sentence: structural causes are only credited at the graduate-or-retire review with specific evidence; in this deep-dive the reading is reported as persistent-red with the Chapter 05 move named.

**Checkpoint 2:**

- [ ] Three months walked, each with readings, quadrant diagnosis, Chapter 05 move adapted to the specific commission, brief-section or Section 8 slot named, and red-team against apologist posture (both the drifting sentence and the corrected sentence).
- [ ] The Chapter 05 named move for each quadrant is identified correctly against the chapter — check if unsure.
- [ ] No month's deep-dive has a headline that reports only the greener surface.
- [ ] No month's deep-dive invokes an unevidenced structural cause.

---

## Step 3 — Minutes 50–65: the three-month composite read (15 min)

Write one paragraph (five to eight sentences) that reads the three months as a trajectory, not as three independent readings. The questions the composite answers:

- **What does month 2 tell us that month 1 did not?** Specifically, if month 1's workflow-interview round had happened in month 1 rather than being deferred, would the month-2 eval-harness red have been caught earlier?
- **What does month 3 tell us that months 1 and 2 together did not?** The month-2 eval-harness red was named as a leading indicator; month 3 is the lagged outcome collapse. Is month 3 evidence that the maintenance commitment in Section 7 was under-resourced from the start, or evidence that the brief's Section 1/3 was wrong and no amount of eval-harness maintenance would have stopped the outcome collapse?
- **What does the quarterly graduate-or-retire review (Chapter 06 Hand-Off 4) see when these three months are the first quarter of a four-quarter read?** A persistent-red pattern starting in quarter 1 is a tool on the retirement trajectory; the composite read is what makes the retirement conversation procedural rather than improvised.

Write the composite in a voice that could be read into the Chapter 06 Hand-Off 4 review's minutes. If a sentence in your composite reads "the tool has been given sufficient time to demonstrate value," you have drifted into apologist posture and the composite is theatre — rewrite.

**Checkpoint 3:**

- [ ] Composite is one paragraph, five to eight sentences.
- [ ] Composite names a specific inference that only emerges from reading the three months together (not from any single month in isolation).
- [ ] Composite is written in a voice that could be read into a Hand-Off 4 minutes record.
- [ ] No "early days," "attribution noise," or "needs more time" phrasing in the composite.

---

## Step 4 — Minutes 65–75: debrief (10 min including margin)

Write the debrief answering these four prompts. One or two sentences each:

```markdown
## Debrief — what the drill taught me

1. **Which month was hardest to resist the apologist posture on, and what was the specific sentence in your draft that drifted?**
   <answer>

2. **Which of the four quadrants is the one you expect to under-report in your live monthly deep-dives, and why?**
   <answer>

3. **If your real commission produced month 1's readings tomorrow, what one additional artefact (workflow-interview script, red-team re-run trigger, maintenance-owner conversation agenda) would you want in your pocket the day of the deep-dive — and which exercise or lab would you use to build it?**
   <answer>

4. **Reading the three-month composite, what Chapter 02 Section 3 revision would you have made at commission time — knowing what you know now — that would have made the retirement conversation easier at quarterly cadence? (Hint: retirement criteria pre-committed in the brief are the Chapter 01 apologist-posture prevention written in at commission time.)**
   <answer>
```

**Checkpoint 4:**

- [ ] All four debrief prompts answered.
- [ ] Prompt 1 names a specific sentence (quoted or paraphrased from your own draft) that drifted into apologist posture.
- [ ] Prompt 4 names a specific retirement criterion you would have written into the Section 3 — not a generic "I would have been clearer" — a specific rule like "three consecutive quarterly readings below baseline on the outcome metric triggers the retire outcome."

---

## Deliverable

- `four-quadrant-mock-deep-dives.md` — one file with:
  - A header naming the commission, the Section 3 metrics, and the eval-harness metrics.
  - A four-quadrant table filled in from memory.
  - Three monthly deep-dive sections, each with readings, diagnosis, Chapter 05 move, brief-section slot, red-team against apologist posture.
  - A one-paragraph three-month composite read.
  - A four-prompt debrief.

## Expected output shape

Roughly 2.5–3.5 pages of Markdown. Monthly deep-dive sections are the substantive part; the composite read is one paragraph; the debrief is four short answers. If the file is running past four pages, the drill has drifted into Exercise 04 full-measurement-plan territory and should be trimmed.

## Checkpoint — self-evaluation

- [ ] Four-quadrant table in your file, filled in from memory, with the specific diagnosis and move per quadrant from Chapter 05.
- [ ] Three months walked, each in a different quadrant, in the specific order (green/red → red/green → red/red) the lab specifies.
- [ ] Each month's section names the Chapter 05 move verbatim-then-adapted to the specific commission — not just the chapter's generic sentence.
- [ ] Each month's section names the specific Chapter 02 brief section or Section 8 slot the move touches — not a generic "revise the brief."
- [ ] Each month's section includes a red-team pass against Chapter 01 posture 3, with both the drifting sentence and the corrected sentence.
- [ ] Composite paragraph reads as a trajectory, not as a repetition of the three months individually.
- [ ] Debrief prompt 4 names a specific pre-committed retirement criterion in brief-section-3-style language.

## Common failure modes

- **Reporting only the greener surface.** The Chapter 05 apologist pattern lives here: in month 1, "step correctness is 92%" is tempting as the headline. The headline is the outcome metric; the eval-harness number is a supporting indicator. If your monthly deep-dive's headline is a green number when the outcome is red, re-read Chapter 05's temptation 1.
- **Inventing a structural cause without evidence.** Month 3's eval-red / outcome-red tempts "there was a concurrent process change" as the explanation. Chapter 05 is explicit: structural causes are only credited at the graduate-or-retire review with specific evidence, and the monthly deep-dive reports the reading rather than the explanation. Invented structural causes are the apologist posture arriving one chapter earlier than the quarterly review can catch it.
- **Building a bespoke composite index to blend the two surfaces.** "Let me combine step correctness and first-contact resolution into a composite health score" is the bespoke-dashboard temptation (Chapter 05 temptation 2) arriving at the monthly cadence. The two surfaces are *supposed* to be reported separately; the four-quadrant diagnostic depends on it.
- **"Early days" or "needs more time" in a month-1 deep-dive.** The outcome metric's pre-rollout baseline and target are in the brief; a one-month reading within the confidence band of the baseline is a red reading at month 1. "Needs more time" is only defensible if the brief's Section 3 explicitly named a ramp-up period (and most briefs do not). Without that, "needs more time" is the apologist posture rehearsing itself before quarter's end.
- **Treating the three months as independent.** The composite read is not three one-month reads concatenated; it is one trajectory read. A tool that stays in eval-green/outcome-red for three months is on a different trajectory than a tool that drifts from green/green to green/red to red/red — the composite paragraph is what distinguishes the two cases and what the quarterly graduate-or-retire review will read.
- **Not naming the Chapter 05 move verbatim.** The moves in the four-quadrant table are specific (workflow-interview round for eval-green/outcome-red; maintenance-owner escalation for eval-red/outcome-green; incident-path adjacency or graduate-or-retire for eval-red/outcome-red). Paraphrasing as "investigate further" loses the diagnostic shape of the move; the whole point of the table is that the move is named, not improvised.

## What this lab prepares you for

Exercise 04 authors the full measurement plan — six sections including the four-quadrant diagnostic in Section 3, the retirement-criteria statement in Section 6, and the portfolio-scorecard-slot mock-up — for a commissioned tool approaching acceptance. The lab operates one layer below, at the live reading of three consecutive monthly deep-dives after the measurement plan is in place. The four-quadrant table is the commissioner's single most useful instrument in Chapter 05, and the apologist posture is most likely to collapse the measurement surface on exactly this monthly cadence — the exec sponsor is watching, the red number is politically expensive, and the greener surface is sitting right there as a possible headline. Running the drill once on three mocked months builds the sentence-level muscle that keeps the headline honest; the retirement conversation at the end of a four-quarter run is procedural rather than theatre only if every monthly deep-dive along the way was also honest. Chapter 06's Hand-Off 4 graduate-or-retire review reads the quarters that the monthly deep-dives aggregate into; the quality of that review is the quality of the twelve monthly reads that preceded it.
