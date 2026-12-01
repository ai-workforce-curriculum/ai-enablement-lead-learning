# Lab 03 — The Weekly Cross-Team Post Calibration Drill

**Duration:** 45–60 minutes
**Format:** guided solo authoring — draft three consecutive weekly cross-team posts for the org-wide champions community of practice, each sourced from a different week of simulated CoE field evidence; then calibrate each post against the three required sections and the four community health metrics; debrief against the two drifts the community collapses into
**Grounding chapters:** [06 — The Org-Wide Champions Community of Practice](../06-the-org-wide-champions-community-of-practice.md) (the weekly cross-team post's three sections, the four health metrics, the two drifts). Passing references to [Chapter 01](../01-the-coe-at-steady-state.md) for the Friday external-face surface the post ships on, [Chapter 03](../03-operational-instruments-decision-log-status-report-risk-register.md) for the operating-loop signal the post cites, and [mod-105 Chapter 03](../../mod-105-champion-networks-and-change-management/03-routing-field-signal-back-to-policy-tooling-and-training.md) for the team-level field-signal pipeline the post is upstream and downstream of.

## Objective

Build the sentence-level muscle of the **weekly cross-team post** — the lightweight engine of the org-wide champions community of practice. Chapter 06 names the post explicitly as the surface that keeps the community from collapsing into a newsletter list within a quarter, and names the specific three-section shape each post has to carry if the community's four health metrics are going to stay healthy.

The drill's specific target is the shape of each section, in sequence, over three posts. A single post looks easy in isolation — one cross-team lesson, one cross-team question, one operating-loop signal — but the shape is tested over consecutive weeks: the lesson surface has to be specific enough to be re-usable; the question surface has to be answerable; the operating-loop signal has to be non-redundant with the weekly rollout comms cadence. The three-post drill is how the shape becomes stable across the specific pressures different weeks apply.

This lab is not Exercise 04. Exercise 04 (community of practice charter) is the one-page charter that answers the who / what-for / participation / production questions. This lab is one layer below — the sentence-level drafting muscle of the lightweight engine the charter commits the community to shipping. The exercise authors the charter; the lab authors three posts the charter's production commitment delivers on.

## Prerequisites

- [Chapter 06](../06-the-org-wide-champions-community-of-practice.md) read end-to-end, especially:
  - *The weekly cross-team post — content* — the three required sections (cross-team lesson, cross-team question, operating-loop signal) with their word-count discipline.
  - *Measuring community health* — the four metrics (membership, contribution rate, cross-team reach, retention) and the signal each sends.
  - *Interventions when health signals move* — specifically the correction for cross-team reach ≤ 1 (refactor the lesson format to specific-problem-and-specific-pattern).
  - *Two drifts that collapse the community* — Drift 1 (CoP → newsletter list) and Drift 2 (CoP absorbs team-level work).
- [Chapter 01](../01-the-coe-at-steady-state.md) re-read for the Friday external-face surface the post ships as part of.
- A single Markdown file.
- A timer.
- (Optional) Exercise 04's community of practice charter in hand — the posts can cite the charter's specific commitments on who is in the community and what they produce.

## Setup

Create `weekly-cross-team-posts.md` with this skeleton:

```markdown
# Weekly Cross-Team Posts — <chosen organisation>, <quarter>

**Community of practice membership (per charter):** all currently active champions,
  CoE's standing seats, embedded enablement partners (if the pattern family carries
  them), rotating observers from the AI council, CAIO as standing observer (if present).
**Author:** operations analyst drafts; enablement lead reviews; post ships Friday as
  part of the week's external face.
**Shape per post:** three sections — one cross-team lesson (150–300 words), one
  cross-team question (one specific question with the shape of answer sought), one
  operating-loop signal (50–100 words).

---

## Post 1 — Week N
<three sections>

## Post 2 — Week N+1
<three sections>

## Post 3 — Week N+2
<three sections>

---

## Calibration — per-post reads

### Post 1
<cross-team reach prediction; lesson specificity read; drift-1 red-team>

### Post 2
<same shape>

### Post 3
<same shape>

---

## Debrief
<entries>
```

Set your timer to 50 minutes. Treat the final 10 as debrief-and-margin.

## The three weeks' raw inputs

Pick the organisation you used in Exercise 01 — or, if you skipped Exercise 01, one of the four sample organisations the module's exercises use (consultancy, health system, bank, ed-tech). The three weeks' inputs below are deliberately uneven — one week has a strong specific lesson candidate, one week has a question-shaped surface (the field report is a prompt for other champions, not an answer), one week is mostly operating-loop noise and the lesson slot has to be flagged empty rather than filled with filler.

### Week N inputs — a specific pattern from the customer-service function

> *Field reports this week from two customer-service champions:* A champion in the service team has built a specific verification pattern for policy-grounded Q&A — before the operator issues a policy-grounded response, the copilot is prompted to cite the specific SOP section the response relies on, and the operator confirms the citation is in the current revision of the SOP before sending. The pattern has moved first-contact resolution in the champion's team by 6 points over four weeks (confidence interval reads positive but is small-sample). The champion's operations analyst has field-reported the pattern with a specific example dialogue. Separately, *an operating-loop signal:* the Copilot service-team rollout slipped go-live from 2026-11-20 to 2026-12-10 on a data-handling SOP gap; the champion community should be alert to operator questions about the slip.

### Week N+1 inputs — a question shape, not an answer

> *Field reports this week from three champions in different functions:* All three are asking the same question — how are champions in HR-adjacent functions handling the new "evidence of policy-fluency" field that L&D is proposing to add to the role-based playbook completion? The field is new; no team has a pattern yet. No specific pattern has emerged. *An operating-loop signal:* the training-production agency is at risk of certification lapse at the next quarterly review; Chapter 04's field-signal openness criterion has not been satisfied in the last two cycles; the community should know that the next role-based-playbook revision is not on the calendar until the criterion is satisfied.

### Week N+2 inputs — operating-loop noise and no strong lesson

> *Field reports this week:* nothing with a strong pattern shape. Two champions have posted retrospectives on their quarter's work; neither has surfaced a re-usable lesson at the sentence-level. *Operating-loop signals this week:* the Outcome Measurement slot's queue depth is at the staffing-conversation threshold (opened on the risk register last Thursday); an industry-flavour counsel partnership-renewal is due in three weeks. Neither is a champion-facing item at this stage; both are CoE operating items.

---

## Step 1 — Minutes 0–5: ground the three sections (5 min)

Write at the top of your file the three sections verbatim per Chapter 06's weekly-post specification:

```markdown
**The weekly cross-team post has exactly three sections:**
1. **One cross-team lesson** — 150–300 words. A single champion-sourced pattern (a prompt, a verification step, a workflow adjustment, a resistance response) specific enough to be re-usable. Attribution is explicit unless the champion requests anonymity.
2. **One cross-team question** — one specific question an open field report has surfaced, that the community might have an answer to. Responses route to the operations analyst and feed next week's lesson slot.
3. **One operating-loop signal** — 50–100 words. A short note on what the CoE is tracking this week that the champions should know about.
```

Beneath the three sections, write one sentence in your own words naming what a *failing* instance of each section typically looks like:

```markdown
**Typical failure shape per section:**
1. Lesson slot fails when it is a reflection ("we tried AI for X and here are our reflections") rather than a specific-problem-and-specific-pattern. Chapter 06's intervention for cross-team reach ≤ 1 names this exact drift.
2. Question slot fails when it is editorial ("how is AI changing our work?") rather than specific ("how are champions in HR-adjacent functions handling the new evidence-of-policy-fluency field?"). An un-answerable question routes to the operations analyst as silence.
3. Signal slot fails when it is a comms broadcast (the rollout comms cadence from [mod-105 Chapter 04](../../mod-105-champion-networks-and-change-management/04-the-rollout-communications-cadence.md)) rather than a peer surface — the post is for champions, not for all employees.
```

**Checkpoint 1:**

- [ ] Three sections written verbatim per Chapter 06.
- [ ] Typical failure shape written for each section in your own words.
- [ ] Time on the clock still under 5 minutes.

---

## Step 2 — Minutes 5–20: draft Post 1 (15 min)

Post 1 is the strongest-signal week. The customer-service champion's verification pattern is a classic specific-problem-and-specific-pattern shape. The drill is to write it at Chapter 06's 150–300-word word count and at the specificity that would give the post a cross-team reach of 3 or more.

**Writing discipline for Post 1 specifically:**

- **The lesson section** opens with the specific problem (the policy-grounded Q&A verification gap that caused operators to ship responses citing out-of-date SOP sections), then the specific pattern (the copilot prompted to cite the SOP section; the operator confirms the citation is current), then the specific evidence (the +6pp movement on first-contact resolution with the small-sample confidence-interval caveat), then the transferable shape (the pattern is portable to any function with a policy-grounded response surface — HR-adjacent, sales-operations, compliance). Attribution is explicit: the champion's name and function. If the champion has requested anonymity, name the function only and flag "pattern contributed by a service-team champion who has requested anonymity."
- **The question section** is the one specific question the operations analyst has surfaced from an open field report. This week's candidate: "How are champions in functions that do *not* have a documented policy SOP handling the same verification problem? Specifically, is the pattern transferable to functions where the authoritative source is a Wiki or a contract repository rather than an SOP?"
- **The signal section** is the Copilot service-team rollout slip — 50–100 words. Name the specific go-live slip (from 2026-11-20 to 2026-12-10), the specific reason (data-handling SOP gap), and the specific champion-facing implication (operators may have questions about the slip and the champions should know what to say). Not a broadcast; a peer heads-up.

**Checkpoint 2:**

- [ ] Lesson section is 150–300 words.
- [ ] Lesson opens with the specific problem, not with general framing.
- [ ] Attribution is explicit (name or anonymised with function).
- [ ] Question section is one specific question (not two; not a general topic).
- [ ] Signal section is 50–100 words and is specifically champion-facing (not comms-broadcast).

---

## Step 3 — Minutes 20–30: draft Post 2 (10 min)

Post 2's week has no specific pattern — three champions have asked the *same question* across three different functions. The temptation is to either (a) invent a lesson to fill the slot, or (b) write a long-form "lessons from the week" editorial. Both are drifts Chapter 06's charter guards against.

**Writing discipline for Post 2 specifically:**

- **The lesson section** is where the drill bites hardest. The right move is to use the cross-team-question-of-last-week pattern — if last week's post asked a specific question and the operations analyst has received one or more champions' responses, the lesson section carries the *collected pattern across the responses*, with attribution to each contributing champion. If there is no collected pattern yet (as in this drill), the lesson section is flagged **empty with a one-line note**: "No cross-team pattern surfaced this week; last week's question remains open and feeds this week's question again." Chapter 06 is explicit: if the cross-team lesson slot has no lesson this week, the slot is empty with a one-line note; it is not filled with filler.
- **The question section** carries the week's strong question: the evidence-of-policy-fluency field L&D is proposing — how are champions in HR-adjacent functions planning to collect it, specifically for role-based playbook completion. This is the kind of question that generates lesson-shaped responses for Post 3 or Post 4 (two weeks out).
- **The signal section** is the training-production agency's certification-lapse risk — specifically, the implication for the next role-based playbook revision date. 50–100 words.

**Checkpoint 3:**

- [ ] Lesson section is either empty with a one-line note OR carries the collected pattern from last week's question responses.
- [ ] Lesson section is not filled with filler (not "lessons from the week," not a reflection, not an editorial).
- [ ] Question section is a specific question answerable with a champion-level pattern.
- [ ] Signal section is specifically champion-facing with a concrete implication.

---

## Step 4 — Minutes 30–40: draft Post 3 (10 min)

Post 3's week is operating-loop noise with no champion-facing patterns. Two retrospectives have been posted but neither is at a specific-problem-and-specific-pattern shape. The operating-loop signals are CoE-operational (slot queue depth, counsel partnership renewal) — neither is a direct champion heads-up.

**Writing discipline for Post 3 specifically:**

- **The lesson section** can carry one of two shapes:
  - **If the operations analyst has identified a retrospective with pattern potential,** write a short "rough pattern, not yet calibrated" lesson with an explicit solicitation — "This pattern is early; champions who have seen something similar in their function, please respond to the ops analyst, and we will aggregate for next week's lesson slot." The 150–300 words cover the rough shape, not the specific solution.
  - **If neither retrospective carries pattern potential,** flag the slot empty again with a one-line note. Two consecutive empty-lesson weeks is a signal that Chapter 06's contribution-rate metric is at risk; log it as a risk register entry (Chapter 03) and name it in the debrief.
- **The question section** carries a question grounded in the operating-loop signals — specifically the Outcome Measurement slot's queue depth: "Champions who have used the Outcome Measurement slot for ad-hoc reads in the last quarter — what is the *minimum viable* ask that returns the read your BU head needed, so that we can tighten the input requirements and shorten the slot's response time?" This is a specific, answerable question that also pulls champions' work back into the operating loop.
- **The signal section** does not ship the counsel-renewal item (it is not champion-facing) but does ship the Outcome Measurement slot's queue-depth signal with a specific champion-facing implication: ad-hoc reads will take closer to 14 business days than 10 for the next two weeks.

**Checkpoint 4:**

- [ ] Lesson section is either a "rough pattern, not yet calibrated" solicitation OR empty with a one-line note.
- [ ] Question section is specific and answerable.
- [ ] Signal section ships only the champion-facing item (not the counsel renewal).
- [ ] If two consecutive empty-lesson weeks have happened, the pattern is flagged in the debrief as a contribution-rate risk.

---

## Step 5 — Minutes 40–50: calibrate each post (10 min)

Open the **Calibration — per-post reads** block. For each post, write three short reads:

**Read 1 — Cross-team reach prediction (one sentence).** On Chapter 06's median cross-team reach metric, where do you expect this post to land — reach of 0, 1, 2, or 3+ — and why? A post whose lesson section is at specific-problem-and-specific-pattern shape should predict a reach of 3+; a post with an empty lesson slot predicts 0 explicitly rather than implicitly.

**Read 2 — Lesson-specificity read (one sentence).** Is the lesson at the specific-problem-and-specific-pattern shape named in Chapter 06's intervention for cross-team reach ≤ 1? If yes, point to the specific sentence that carries the specificity. If no, name the sentence that is reflection rather than pattern.

**Read 3 — Drift-1 red-team (one sentence).** Is the post at risk of collapsing into a newsletter? Specifically, which section — lesson, question, signal — has the most newsletter drift? A broadcast-shaped signal is the common drift; a lesson that is reflection is a less common but more insidious one.

Do this for all three posts.

**Checkpoint 5:**

- [ ] Three reads per post (nine reads total).
- [ ] Cross-team reach predictions are specific numbers (0 / 1 / 2 / 3+), not "probably reach well."
- [ ] Lesson-specificity reads point to specific sentences for both the strong and the weak cases.
- [ ] Drift-1 red-team names a specific section per post.

---

## Step 6 — Minutes 50–60: debrief (10 min)

Open the **Debrief** block. Answer four prompts, one to two sentences each.

```markdown
## Debrief — what the drill taught me

1. **Which post was hardest to write and which section specifically, and what drift was the pull toward (filler, broadcast, team-level work, editorial)?**
   <answer>

2. **Which week did you most want to fill the empty lesson slot with filler? What specific sentence did you write that was the leak surface, and what one-line note replaced it?**
   <answer>

3. **Which of the four community health metrics (membership, contribution rate, cross-team reach, retention) would you be most worried about if these three posts were the next three weeks in production? Which specific signal in the posts would you cite?**
   <answer>

4. **If a BU head asked at the next BU review why their team's champion has not contributed to the post in the last quarter, what would you say — and what Chapter 06 intervention (for contribution rate below 40%) would you apply?**
   <answer>
```

**Checkpoint 6:**

- [ ] All four prompts answered.
- [ ] Prompt 2 names a specific sentence (quoted or paraphrased) that was the leak surface.
- [ ] Prompt 3 names a specific community-health metric and a specific signal in the posts.
- [ ] Prompt 4 names a specific intervention from Chapter 06's *Interventions when health signals move*, not a generic "we would work on contribution."

---

## Deliverable

- `weekly-cross-team-posts.md` — one file with:
  - A header naming the chosen organisation, the community membership, and the authoring workflow.
  - Three posts at full shape (three sections each; word counts respected or explicitly flagged if a lesson slot is empty).
  - A calibration block with three reads per post (nine reads total).
  - A four-prompt debrief.

## Expected output shape

Roughly 1.5–2.5 pages of Markdown. Each post runs ~200–400 words (lesson + question + signal, with the question and signal short); the calibration block is terse (nine reads of ~one sentence each); the debrief is four short answers. If the file is running past three pages, one or more posts has drifted into newsletter shape — the correction is to tighten the lesson section to 150–300 words and the signal section to 50–100 words, and to remove any broadcast-shaped content from the signal slot.

## Checkpoint — self-evaluation

- [ ] Each post has exactly three sections in Chapter 06's required order (lesson → question → signal).
- [ ] Each post's lesson section is either at 150–300 words OR flagged empty with a one-line note (not filler).
- [ ] Each post's question section is one specific, answerable question (not a general topic, not two questions).
- [ ] Each post's signal section is 50–100 words and is specifically champion-facing (not a comms broadcast).
- [ ] At least one post uses explicit attribution (champion's name and function, or anonymised with function only).
- [ ] At least one post flags the lesson slot empty with a one-line note (Chapter 06's "no filler" discipline).
- [ ] The calibration block has three reads per post with specific cross-team-reach predictions.
- [ ] The debrief names a specific sentence that was a leak surface (prompt 2) and a specific intervention from Chapter 06 (prompt 4).

## Common failure modes

- **Lesson slot filled with filler.** The temptation at Week N+1 (no strong pattern) is to write a "lessons from the week" editorial that fills the slot but has nothing specific. Chapter 06's "no filler" discipline is explicit: the slot is empty with a one-line note rather than filled with filler. The correction is to let the slot stay empty and to use the question section to pull *next* week's lesson out of the community. A community whose lesson slot is never empty is a community whose lessons are often editorials.
- **Signal slot broadcasting rollout comms.** The rollout communications cadence from [mod-105 Chapter 04](../../mod-105-champion-networks-and-change-management/04-the-rollout-communications-cadence.md) runs the comms stream to the whole organisation. The post's signal slot is a *peer heads-up* for champions, not a broadcast. The sentence-level test: does the signal say "this is what champions should know to hold the field," or does it say "here is what is launching and when"? The first is a peer surface; the second is a comms channel masquerading as one.
- **Lesson is reflection, not pattern.** "We tried the policy-grounded-Q&A verification pattern and it worked" is reflection; "The champion in the service team built a verification pattern where the copilot cites the SOP section and the operator confirms it is current; after four weeks, first-contact resolution moved by 6 points (small-sample caveat); the pattern is portable to any function with a policy-grounded response surface" is pattern. Chapter 06's intervention for cross-team reach ≤ 1 is specifically about this drift — the format is specific-problem-and-specific-pattern, and the calibration happens at the quarterly summit's lesson showcase.
- **Question slot is editorial, not answerable.** "How is AI changing the way our work gets done?" is editorial. "How are champions in HR-adjacent functions handling the new evidence-of-policy-fluency field for role-based-playbook completion?" is answerable with a champion-level pattern. The sentence-level test: can a champion from a named function write a two-paragraph response that is specific enough to be the next week's lesson?
- **Attribution dropped by default.** Chapter 06 is explicit that attribution is explicit *unless the champion requests anonymity*. The default is named; the exception is anonymised-with-function. A post that systematically drops attribution is a post whose champions are not getting the recognition the quarterly summit's opening section depends on — the community's contribution-rate metric suffers downstream.
- **Team-level problems showing up in the question slot.** "How should Manager X handle Champion Y's coaching ask?" is a team-level problem; it belongs with the champion's team manager, not in the community. Chapter 06's Drift 2 (CoP absorbs team-level work) is exactly this pattern at the question slot. The correction is to route the question back to the team-level network and to name a cross-team-shaped version if one exists.
- **Posts that run to a page each.** The weekly post reads in three to five minutes. A post that runs to 800+ words has absorbed depth that belongs in a summit's lesson showcase or in a pattern library entry. The word-count discipline (150–300 for the lesson; 50–100 for the signal; one specific question) is the format's lightweight-engine property.
- **Two consecutive empty-lesson weeks not flagged.** One empty slot is the discipline (Chapter 06 explicit). Two consecutive weeks is a signal — the contribution-rate metric is at risk, and the intervention Chapter 06 names (ops analyst's active solicitation, summit recognition of contributors) should start before the quarter closes. The drill's debrief prompt 3 is specifically designed to surface this.

## What this lab prepares you for

The weekly cross-team post is the lightweight engine of the community of practice. Chapter 06 names it as the single ongoing surface that keeps the community from collapsing into a newsletter list within a quarter. The three sections, the word counts, the no-filler discipline, and the specific-problem-and-specific-pattern shape of the lesson slot are the format's load-bearing properties — each tested against the four health metrics. Running the drill once on three consecutive weeks' simulated inputs is the cheapest way to build the muscle before live posts require it under the weekly compounding pressure of "this week's field reports did not surface a pattern but I need to ship a post anyway." The attribution discipline, the empty-slot discipline, the champion-facing signal discipline, and the answerable-question discipline are the specific instincts the drill builds; once they are automatic, the post ships in 30–45 minutes of ops-analyst + lead time, the lesson slot stays specific, and the community's contribution rate stays above the 40% intervention threshold instead of drifting toward Drift 1.
