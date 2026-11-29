# Lab 03 — Three-Month Revision Verification Dry-Run

**Duration:** 60–75 minutes
**Format:** guided solo simulation — walk a mocked three-month verification session against five revisions from a prior confirmed incident; produce a verification record with per-revision state and per-revision escalation action for anything not live
**Grounding chapters:** [06 — The Close-the-Loop Discipline](../06-the-close-the-loop-discipline.md) (the five surfaces, the five-step cadence, Step 5 — verify three months on, the loop-closure audit trail), [07 — Briefing the Governance Council and Supporting Article 73 Reporting](../07-briefing-the-governance-council-and-supporting-article-73-reporting.md) (the close-the-loop status in the council brief, the recognition-speed close-the-loop surfaces)

## Objective

Produce the **three-month verification record** that Chapter 06 Step 5 names as the specific anti-drift mechanism of the close-the-loop discipline. For a mocked prior incident with five authored revisions across the five Chapter 06 surfaces, walk the verification session three months after the revisions were authored; score each revision's current state (live / stuck / decayed); write the specific escalation action for every revision that is not live.

Chapter 06 is explicit on the failure mode this lab calibrates against: *"Without it, revisions silently decay."* The three-month verification is a scheduled, named, owner-attached check — not a general review. Revisions that have not landed are surfaced at this check or they do not surface at all before the next incident; and the governance-council brief (Chapter 07) asks about the verification state explicitly. The lab builds the muscle for running one verification session cleanly, so running it against real revisions at three months is a procedure instead of an improvisation.

This lab is not Exercise 04. Exercise 04 produces the post-incident review record, the per-surface revision drafts, and the *three-month verification schedule as a calendar document*. The lab operates one step downstream: the schedule says a verification happens on a specific date; the lab is the verification itself — a live check against each revision, producing the verification record and the escalation moves.

## Prerequisites

- Chapter 06 read end-to-end, especially:
  - *The five surfaces to fold back into* (mod-102 artefact set, mod-103 policy stack, mod-104 training content, mod-105 champion network, mod-106 scorecard).
  - *The close-the-loop cadence* (five steps: post-incident review, draft, ratify, communicate, verify).
  - *Step 5 — Verify the revisions three months on*.
  - *The loop-closure audit trail*.
  - *Three loop-closure failures*.
- Chapter 07 skimmed for the *close-the-loop status in the council brief* section.
- The rollout you have been carrying through Lab 01, Lab 02, or Exercise 01 if you have one. If not, pick one of the four from Exercise 01's starter list.
- A single Markdown file.
- A timer.

## The mocked scenario

For this lab, use the following plausible prior-incident set. Adapt the specifics to your chosen rollout; the shape is deliberately generic so the verification muscle is the content.

> **Three months ago**, a confirmed incident on your rollout produced a governance-authored post-incident review record and an enablement-side revision plan. Five revisions were authored and entered their respective co-authoring surfaces:
>
> 1. **AUP amendment** — a new prohibited-use line specifying a shadow-use case the incident surfaced. Walked through the mod-103 walking-redline cycle; co-signer was `head-of-ai-governance`.
> 2. **SOP revision** — a new data-class handling rule added to the ten-minute accident path. Co-authored with `head-of-ai-governance`.
> 3. **Training module revision** — a new scenario added to the operator-tier content for the affected function; partnered with L&D under the mod-104 Chapter 08 partnership.
> 4. **Kill-switch runbook revision** — a new named-signal-shape added to the authorisation criteria (Chapter 02 Property 1, Shape A). Signed by enablement lead, `head-of-ai-governance`, and IT identity.
> 5. **Champion-network brief** — a champion case-library addition briefing champions across affected and adjacent functions on the incident shape and the AUP amendment.
>
> Today is the three-month verification date. You are running the verification solo; the next step is to escalate anything not live through the appropriate co-authoring surface.

For each revision, the verification establishes one of three states:

- **Live.** The revision is in its published / in-production state; the downstream consumers (operators, Tier 1 support, champions, L&D) have it; the audit trail reflects it.
- **Stuck.** The revision is still in draft, still in redline, still in L&D authoring, still in champion review. It has not been actively decayed; it has stalled in-process somewhere in the co-authoring surface.
- **Decayed.** The revision landed live at some point in the three months but has subsequently been overridden, reverted, de-scheduled, or lost in a tool-migration / role-change / cadence-break — the revision is not currently in its published state despite having shipped.

The three states have different escalation moves. The lab walks all three.

## Setup

Create `three-month-verification-<rollout-slug>.md` with this skeleton:

```markdown
# Three-Month Revision Verification — <rollout> — <date>

**Incident ID:** <from your Exercise 04 or mocked; e.g., INC-2026-007>
**Governance-authored post-incident review record date:** <three months ago>
**Verifier:** AI Enablement Lead (me)
**Schedule source:** <reference to the three-month verification schedule document — real if you have one from Exercise 04; placeholder otherwise>

---

## Pre-session checks (5 min)

- [ ] The incident's post-incident review record is open on screen.
- [ ] The revision plan (per Chapter 06 Step 1) is open; I know which five surfaces were in scope and which revisions were authored.
- [ ] The redline log (mod-103 Chapter 01) is accessible; I can look up each revision by incident ID tag.
- [ ] The named owner on each revision from the Chapter 06 Step 1 review is listed in the schedule.

---

## Revision-by-revision verification

### Revision 1 — AUP amendment (mod-103 policy stack)

<as below>

### Revision 2 — SOP revision (mod-103 policy stack)

<as below>

### Revision 3 — Training module revision (mod-104 training content)

<as below>

### Revision 4 — Kill-switch runbook revision (mod-102 artifact set)

<as below>

### Revision 5 — Champion-network brief (mod-105 champion network)

<as below>

---

## Summary

- Revisions live: <count>
- Revisions stuck: <count>
- Revisions decayed: <count>
- Escalations opened today: <count>, to <named roles>
- Next verification date set: <three months from today>

---

## Debrief — what the drill taught me

<entries>
```

Each revision section uses this per-revision shape:

```markdown
### Revision N — <name> (<surface>)

**What was authored (from the incident's revision plan):**
<one-line description of the specific change>

**Named revision owner:** <e.g., enablement lead; co-author `head-of-ai-governance`>

**Specific check — what does "live" look like for this revision?**
<the concrete observable evidence of live state: "the AUP published to the intranet carries the new prohibited-use line verbatim at section X.Y"; "the operator-tier training module has the new scenario and completion is being tracked"; "the kill-switch runbook has the new signal shape under the authorisation criteria list, signed by all three co-signers">

**Observed state:** live / stuck / decayed

**Observation notes:**
<two or three sentences describing what you observed on the check>

**If stuck or decayed — what is the specific blocker?**
<e.g., "co-sign delay in the mod-103 walking-redline cycle"; "L&D authoring was descoped from the quarter plan in week 8"; "the champion channel brief went out once at week 2 but the case-library addition never shipped">

**Escalation action (if not live):**
<one specific action: who you escalate to, on what channel, with what ask, by when>

**Audit-trail status:**
<does the redline log entry for this revision carry the incident ID tag? is the verification observation being added to the audit trail?>
```

Set your timer to 60 minutes. The first 5 are pre-session checks; the middle 45 are the five revisions (roughly 9 minutes each); the last 10 are the summary and debrief.

---

## Step 1 — Minutes 0–5: pre-session checks (5 min)

Chapter 06 names the audit trail's three components: the post-incident review record (one page per incident with the five-surface walk and the revision plan), the redline log tags (every AUP, SOP, training, and runbook revision carries the incident ID that produced it), and the three-month verification record (one line per revision with a date and a current-state note). The verification session's pre-check is to make sure the first two are accessible so the third can be produced against them.

Open your working skeleton and check off the four pre-session items:

- [ ] Post-incident review record open.
- [ ] Revision plan open.
- [ ] Redline log accessible (or simulated for this lab — you can simulate by listing the five revisions with their fabricated redline-log tags, e.g., `AUP-2026-007-R1`, `SOP-2026-007-R2`, etc.).
- [ ] Named owner on each revision listed.

Then add a one-line statement to the pre-session section naming the verification date and whether this verification is on-schedule (three months after the review record date) or late. "Late" is a legitimate observation; Chapter 06 names drift in the verification cadence itself as a failure.

**Checkpoint 1:**

- [ ] Four pre-session items ticked.
- [ ] Verification is on-schedule or late — stated explicitly.
- [ ] You have not yet started the per-revision work.

---

## Step 2 — Minutes 5–50: revision-by-revision verification (45 min, ~9 min per revision)

Walk each of the five revisions in order. For each, follow the per-revision shape in the skeleton. Three disciplines apply across all five:

- **Specific check first.** Before scoring state (live / stuck / decayed), write what *live* would observably look like for this specific revision. "The AUP is updated" is not a check; "the published AUP at `<named location>` carries the new prohibited-use line at section X.Y, verbatim as it was co-signed on `<date>`" is a check. Without the specific check written down, the scoring is wishful.
- **Observation, not assertion.** Chapter 04's incident-log discipline carries forward: the verification record is observation-only. "I checked the published AUP at <URL> on <date>; the new line is present at section 4.3" is observation. "The AUP revision is probably live" is not.
- **Audit trail is live.** For each revision, note whether the redline-log entry carries the incident ID tag. This is the Chapter 06 "loop-closure audit trail" that a regulator or auditor reads three years later; if the tag is missing, the chain breaks and the verification itself is one of the places the chain was supposed to be repaired.

For the lab, simulate the observed state for each revision; the goal of the lab is to practice the verification muscle, not to verify real revisions. The simulation should be *plausible*, not optimistic — a realistic three-month verification almost always produces at least one stuck or decayed revision. Chapter 06's "three loop-closure failures" list — review-without-plan, revision-without-co-sign, revision-without-training-update — gives the specific failure shapes that make a revision stick or decay.

Use the following plausible state mix for the lab (adjust as you like, but hit at least two different states across the five):

- **Revision 1 (AUP amendment):** **live** — the walking-redline cycle completed; the published AUP carries the new line at section X.Y; the redline-log tag `AUP-<incident-id>-R1` is present; operators were notified via the mod-105 Chapter 04 honest-slot content.
- **Revision 2 (SOP revision):** **stuck** — the mod-103 walking-redline cycle has the revision in draft; the co-author `head-of-ai-governance` did not redline on cadence; the revision has sat for six weeks.
- **Revision 3 (Training module revision):** **stuck** — the L&D authoring was descoped from the quarter plan in week 8 when another project took the slot; the training module has not been updated.
- **Revision 4 (Kill-switch runbook revision):** **live** — the runbook was re-signed on the Chapter 02 Property 6 "per-confirmed-incident" trigger; the new signal shape is in the authorisation criteria; the dry-run has not yet been re-run.
- **Revision 5 (Champion-network brief):** **decayed** — the brief went out once at week 2; the case-library addition never shipped; the newer champions onboarded since week 2 did not see the brief and the case-library is the training surface for them.

For each revision, write the specific check, the observation, the state, the blocker (if not live), the escalation action, and the audit-trail status. Resist the temptation to write escalation actions for revisions that are live — the record for a live revision is "live; next verification in the audit trail; no action."

For the two stuck revisions:

- **Revision 2 (SOP stuck in co-author redline).** Chapter 06 names this failure: "the revision drafts but does not co-sign." Prevention: "the walking-redline cycle from mod-103 Chapter 01 has a cadence; incident-driven revisions enter that cadence with a priority tag." Escalation action: ping `head-of-ai-governance` with a specific one-sentence ask ("the SOP revision from INC-<id> has sat in redline for six weeks; can we close in the next walking-redline cycle?") and a copy to the enablement lead's weekly check-in with `head-of-ai-governance`.
- **Revision 3 (Training module stuck in L&D descope).** Chapter 06 names this failure: "the revision is live but the training never updates." The variant here is slightly different — the policy revision (Revision 1) is live; the training update is stuck. The coupling discipline from mod-103 Chapter 01 and mod-104 Chapter 08 says a policy revision triggers a training revision as a standing rule. Escalation action: surface the descope to L&D leadership with the specific coupling-discipline reference; co-escalate to `head-of-ai-governance` because the policy/training decoupling has created an operator-learns-the-old-thing failure mode that the governance side should see.

For the decayed revision:

- **Revision 5 (Champion case-library addition decayed).** The brief shipped; the case-library never did. Champions who onboarded after week 2 do not have the case-library addition. Chapter 06 Surface 4 names the case-library addition as part of the champion-training content update. Escalation action: schedule the case-library addition into the next champion-cadence; ping the relevant champion-recognition owner (if there is one on the champion list) to walk the briefing one more time with the newer champions.

**Checkpoint 2:**

- [ ] Each of the five revisions has all six per-revision fields filled in.
- [ ] The specific-check field for each revision is observable (named location, named section, named observable evidence) — not "the revision is updated".
- [ ] At least two of the five revisions have a state other than "live" so the escalation muscle gets exercised.
- [ ] Each stuck or decayed revision has a specific escalation action — named role, named channel, specific ask, by when.
- [ ] The audit-trail status is noted for each revision (redline-log tag present / missing).

---

## Step 3 — Minutes 50–60: summary and governance-council feed (10 min)

Fill in the summary section. The counts are mechanical; the names of the escalations are what the governance-council brief (Chapter 07) will read if the next incident-cycle council session arrives.

```markdown
## Summary

- Revisions live: 2
- Revisions stuck: 2
- Revisions decayed: 1
- Escalations opened today: 3, to <head-of-ai-governance (R2, R3), L&D leadership (R3), champion-recognition owner (R5)>
- Next verification date set: <three months from today>
```

Add one sentence below the summary naming the close-the-loop-status read for the next council brief (Chapter 07 four-part read-ahead, part 3):

```markdown
**For the next incident-cycle council brief (Chapter 07 part 3 — close-the-loop status):**
"<n> of 5 revisions from INC-<id> are live at the three-month verification; <n> stuck (R2 SOP in co-sign; R3 training in L&D descope) and 1 decayed (R5 champion case-library). Escalations opened to <heads>; expected landing by <date>. Policy/training decoupling (R1 live, R3 stuck) is the specific loop-closure-failure shape named in Chapter 06 and I am surfacing it to governance as a repeat-pattern signal."
```

This sentence is the artifact that feeds the council brief. Chapter 07 Part 3 asks about close-the-loop status explicitly; the verification record is what produces the Part 3 content.

**Checkpoint 3:**

- [ ] Summary counts are correct and consistent with the per-revision observations.
- [ ] Each escalation is named by role.
- [ ] Next verification date is in the file.
- [ ] One-sentence council-brief feed is written and specifically names which Chapter 06 failure shape (if any) is a repeat-pattern signal.

---

## Step 4 — Minutes 60–75: debrief (15 min including margin)

Write a short debrief answering these four prompts. One or two sentences each.

```markdown
## Debrief — what the drill taught me

1. **Which revision's "specific check" was hardest to write down observably, and why?**
   <answer>

2. **Of the three Chapter 06 loop-closure failures (review-without-plan, revision-without-co-sign, revision-without-training-update), which one did my simulated three-month state most clearly show? What is the specific procedural prevention for that failure?**
   <answer>

3. **If I had not run this verification today — if the three-month mark had passed silently — which revision's decay or stickness would have been invisible until the next incident? Why?**
   <answer>

4. **What is the one procedural tightening I would make to the three-month verification schedule for the next incident, based on what the dry-run surfaced?**
   <answer>
```

**Checkpoint 4:**

- [ ] All four debrief prompts answered.
- [ ] Prompt 2 names one specific failure from the Chapter 06 list and its specific prevention.
- [ ] Prompt 3 names a specific revision and why it was invisible without the verification.
- [ ] Prompt 4 names a specific tightening, not a general "run the verification more carefully".

---

## Deliverable

- `three-month-verification-<rollout-slug>.md` — one to two pages, with:
  - Header block (incident ID, review record date, verifier, schedule source).
  - Pre-session check section (four items ticked, verification date on-schedule or late statement).
  - Five revision sections, each with specific check, observed state, observation notes, blocker (if not live), escalation action, audit-trail status.
  - Summary section with counts, escalations named by role, and next verification date.
  - One-sentence council-brief feed (Chapter 07 part 3).
  - Four-prompt debrief.

## Expected output shape

Roughly 2 pages of Markdown. Five revision sections at ~9 minutes each; the summary and council-brief feed are brief; the debrief is short. If the file is running past three pages, the per-revision sections have drifted into essay territory — trim.

## Checkpoint — self-evaluation

- [ ] The five revisions cover all five Chapter 06 surfaces (mod-102 artefact set, mod-103 policy stack, mod-104 training, mod-105 champions, mod-106 scorecard — the scorecard row is covered implicitly in the summary; if your variation includes a Revision 6 for the scorecard row, verify that one explicitly).
- [ ] Each revision has an observable "specific check" field, not a general description.
- [ ] At least two of the five revisions are in a non-live state so the escalation-authoring muscle is exercised.
- [ ] Each escalation action names a role, a channel, a specific ask, and a target date.
- [ ] The audit-trail status is noted per revision.
- [ ] The one-sentence council-brief feed follows the Chapter 07 part 3 shape.
- [ ] The debrief names a specific Chapter 06 failure and its prevention.

## Common failure modes

- **A "specific check" that is not observable.** "The AUP has been updated" is not a check; "the published AUP at <named location> carries the new prohibited-use line at section 4.3, verbatim as co-signed on <date>" is. Without the observable form, the scoring is wishful. Fix: write the check as a sentence a second reader could use to perform the same check and arrive at the same state.
- **All five revisions scored live.** Three months rarely produces a 5-of-5 live rate on a real incident's revisions. A 5-of-5 score usually means the verification was not actually run; the lab's scoring was wishful. Chapter 06 names drift in the revisions as the specific anti-drift mechanism's whole purpose — if nothing surfaces, something is not being surfaced. Fix: seed at least two non-live revisions into the simulation deliberately; the lab is calibrating the escalation muscle, not the self-congratulation muscle.
- **Escalation actions written as "follow up with X".** An escalation is a specific move with a named role, a named channel, a specific one-sentence ask, and a target date. "Follow up with governance" is a placeholder; "ping `head-of-ai-governance` on the co-author channel with the ask 'the SOP revision from INC-<id> has sat in redline for six weeks; can we close in the next walking-redline cycle?' with a target of the next cycle (Thursday)" is an escalation. Fix: every stuck or decayed revision gets the specific move; avoid placeholders.
- **Audit-trail blind spot.** The redline-log tag is the audit-trail primitive. A revision whose redline-log entry does not carry the incident ID tag is a revision the audit trail cannot trace three years later — which is the specific use Chapter 06 names ("a reader three years later can trace from an AUP clause back to the specific incident that produced it"). Fix: note the audit-trail status on every revision; flag any missing tag as an audit-trail repair item in the escalation.
- **No next-verification date.** The three-month verification is a scheduled anti-drift mechanism; without the *next* date in the file, the mechanism stops at this verification. Chapter 06 Step 5 is specifically the cadence. Fix: add the next verification date to the summary; the escalations from today's verification are themselves a surface that should be re-checked at that next date.
- **Treating the verification as a one-off.** The lab is a single verification; in production, every confirmed incident produces a verification three months out, and the enablement lead runs multiple verifications in a quarter if several incidents are in flight. The muscle is portable. Fix: the debrief's prompt 4 (one procedural tightening for the next incident) is the specific bridge to portability — take the debrief seriously.
- **Running the verification without the governance co-author.** Chapter 06 Step 1 names the review attendees ("enablement lead, `head-of-ai-governance`, `ai-risk-engineer`, SOC liaison, privacy officer, general counsel, IT identity lead"). Step 5 is lighter — the enablement lead runs the verification, not the full group — but the escalations from it go to the review's named owners. A verification whose escalations stall in the enablement lead's own inbox is a verification that has not actually run. Fix: every escalation names its external owner and channel.

## What this lab prepares you for

Exercise 04 produces the three-month verification *schedule* as a calendar document — one row per revision, with owner, specific check, and fail-action. The lab is the verification *session* itself, three months later. In production the two produce a matched pair: the schedule authored at week 2 of the close-the-loop; the verification session at week 14. Running the session once standalone is the calibration for running it against real revisions on real dates, where the drift has had three real months to happen and the escalations are real conversations with real governance-side owners. Over a year, the enablement lead runs one verification session per confirmed incident; the muscle for running it cleanly in 60–75 minutes is what makes the three-month check the anti-drift mechanism Chapter 06 names — instead of the step that silently stops happening when the inbox fills up.
