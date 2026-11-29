# Lab 02 — Walk One Public Incident Through the Four Enablement Lenses

**Duration:** 75–90 minutes
**Format:** guided solo reading and authoring — pick one AIID or OECD.AI AIM entry, reconstruct its enablement-side shape, apply the four Chapter 03 lenses, author the one-paragraph governance-council read-ahead
**Grounding chapters:** [03 — Learning from the AI Incident Database and OECD.AI](../03-learning-from-the-ai-incident-database-and-oecd-ai.md) (the four enablement-side lenses, the reading cadence, the council read-ahead shape), [01 — The Enablement Side of the Incident Path](../01-the-enablement-side-of-the-incident-path.md) (the four signal sources — for reconstruction)

## Objective

Produce the **one-paragraph governance-council read-ahead** that Chapter 03 names as the highest-value output of the enablement lead's reading of the AI Incident Database (AIID) and the OECD.AI AI Incidents Monitor (AIM). The paragraph has a specific four-sentence shape in the chapter; the lab walks you from a picked public incident, through the four Chapter 03 lenses, to the finished paragraph.

The muscle this lab builds is *reading at the right altitude*. Chapter 03 is explicit that the enablement lead does not read AIID or AIM for forensic detail — the databases are the harm surface, not the attack surface, and the ai-risk-engineer reads them for different content. The enablement lead reads for four specific things: the incident's enablement-side shape, the policy-coupling weakness, the communication posture, and the regulator-visibility of the incident class.

This lab is not an exercise. The module's exercises are grounded in Chapters 01, 02, 04, 05, 06, and 07; Chapter 03's precedent-reading cadence does not have an exercise in the module. The reading cadence Chapter 03 names — monthly scan, quarterly deep-read, on-vendor-change, on-incident — is the activity this lab drills, scoped to a single incident so the muscle is built in one sitting instead of over a quarter.

## Prerequisites

- Chapter 03 read end-to-end, especially:
  - *Reading at the right altitude* (the four lenses: enablement-side shape, policy-coupling weakness, communication posture, regulator-visibility).
  - *The "shadow use" sub-pattern*.
  - *Bringing precedent into the governance-council read-ahead* (the four-sentence paragraph shape).
- Chapter 01 skimmed for *The four signal sources* — the lens you reconstruct the incident through.
- Browser access to the AI Incident Database at [incidentdatabase.ai](https://incidentdatabase.ai/) and the OECD.AI AI Incidents Monitor at [oecd.ai/en/incidents](https://oecd.ai/en/incidents).
- A chosen rollout. If you did Exercise 01 or Lab 01, carry the same one. Otherwise pick one of the four from Exercise 01's starter list.
- A single Markdown file.
- A timer.

## Setup

Create `precedent-council-read-ahead-<slug>.md` with this skeleton:

```markdown
# Precedent Read-Ahead — <incident short name> — <date>

**Source database:** <AIID or OECD.AI AIM>
**Entry identifier / URL:** <link>
**Date of underlying event:** <from the entry>
**Sector / geography:** <from the entry>
**Deploying organisation:** <if named in the entry; mark `needs-research` if not>
**My rollout for parallel:** <the rollout you are carrying through Lab 01 / Exercises>

---

## Step 1 — Raw reading notes (observation, not interpretation)

- One to three sentences on what the entry reports happened.
- The source reports linked from the entry — which ones did you read, which ones did you not.

---

## Step 2 — Four-lens read

### Lens 1 — Enablement-side shape

- Who filed the first report (champion-equivalent inside the organisation / user / journalist / regulator / researcher)?
- Which of the four Chapter 01 signal sources would this have been on the enablement side (champion field report / usage anomaly / outcome regression / external complaint)?
- Latency from the underlying event to recognition — what can you infer from the source reports?
- Was there a kill-switch pull, publicly visible or not — and how long did it take?
- Confidence: how much of this reconstruction is explicit in the entry vs. inferred?

### Lens 2 — Policy-coupling weakness

- Did the deploying organisation have a use policy / AUP that the incident exposed as insufficient?
- Did the policy exist but not reach the operator (a training / change-management gap)?
- Did the operator know the policy and act outside it (a performance-management shape)?
- Was the tool in use outside the organisation's approved envelope (the shadow-use sub-pattern)?
- Which of these failure modes is the entry most consistent with?

### Lens 3 — Communication posture

- How did the deploying organisation communicate internally (to users, to employees) — if anything surfaces in the reports?
- How did the deploying organisation communicate externally (to the public, to regulators, to the press)?
- Did silence become a bigger story than the incident itself?
- What did the external party say about the communication posture?

### Lens 4 — Regulator-visibility of the incident class

- Did a regulator respond publicly to the incident?
- Did a regulator open an inquiry?
- Was an Article 73-equivalent, GDPR Article 33, HIPAA breach notification, state-AG notification, or sector-specific obligation triggered or plausibly triggered?
- Is the class of harm on a known-regulator-watch-list for the organisation's sector?

---

## Step 3 — Parallel to my rollout

- One sentence: could this shape occur in my rollout? If so, how?
- One sentence: which artefact in my mod-102/103 artefact set does the parallel expose as insufficient, if any?
- One sentence: what specific mitigating change would the parallel motivate?

---

## Step 4 — The council read-ahead paragraph (final deliverable)

Four sentences, per Chapter 03's named shape:

1. **One or two sentences on the incident's harm shape** (from AIID / AIM).
2. **One sentence on the parallel in our deployment.**
3. **One sentence on the artefact-set gap the parallel exposes.**
4. **One sentence on the specific mitigating change.**

Final paragraph:

---

## Debrief — what the drill taught me

<entries>
```

Set your timer to 75 minutes. The last 15 minutes are the paragraph and debrief; the first 60 are reading-and-four-lens work.

---

## Step 1 — Minutes 0–10: pick an entry (10 min)

Open AIID at [incidentdatabase.ai](https://incidentdatabase.ai/) and the OECD.AI AIM at [oecd.ai/en/incidents](https://oecd.ai/en/incidents). Scan the most recent 20–30 entries on each. Pick **one** entry that meets two criteria:

- **Relevance to your rollout.** The incident touches the same tool category, the same vendor, the same sector, the same use case, or a shape of harm that could plausibly occur in your rollout. A coding-assistant-for-engineering rollout does not need a precedent from a chatbot-in-primary-school entry to read the parallel; a parallel is the starting point.
- **Sufficient source depth.** The entry has at least two or three source reports behind it (not a single news item). The Chapter 03 lens-work needs the primary sources, not the aggregated summary.

If the right entry is not obvious, use these heuristics:

- **Healthcare rollout?** AIID has a running thread of clinical AI / health chatbot incidents; AIM has European health-sector entries with regulator-visibility signal.
- **Finance rollout?** AIID has entries on credit-scoring, customer-service chatbots in financial services, and AI-in-trading; AIM has sector-tagged finance entries.
- **Legal-engineering rollout?** AIID and AIM both carry the well-known hallucinated-citations class and lesser-known precedent-fabrication cases.
- **Engineering / coding-assistant rollout?** Both databases carry data-exposure and IP-leak shapes from coding assistants in developer tools.
- **Workforce AI platform rollout?** Both databases have entries on shadow-use incidents (consumer tools used for work, data pasted against policy, resulting external exposure).

Write the header block of your file with the entry identifier, URL, event date, sector, and the named deploying organisation (if the entry names one — many entries do, some anonymise).

**Checkpoint 1:**

- [ ] One entry picked, with a clear parallel to your rollout.
- [ ] Entry has at least two source reports; you have skimmed at least two of them.
- [ ] Header block in your file is filled in with the entry identifier, URL, sector, geography, and event date.
- [ ] If the deploying organisation is not named in the entry, `needs-research` is marked and the lab proceeds (you can still read the four lenses against the source reports).

---

## Step 2 — Minutes 10–20: raw reading notes (10 min)

Read the entry and at least two source reports behind it. Write short, observation-only notes in your file. The notes capture what *happened* — not interpretation, not what you think caused it, not what it means for your rollout.

Resist the temptation to jump to the four lenses. The lens work is downstream of the raw reading; a lens applied to a half-read incident produces a lens-shaped guess instead of a lens-shaped read.

Three disciplines for the raw notes:

- **Observations, not findings.** This is the same discipline as the first-hour incident log (Chapter 04): write what is reported, not what you infer. If the entry says "an AI tool provided incorrect medical dosage information to a patient," write that; do not write "the guardrail missed a drug-interaction query."
- **Flag inference explicitly.** When the entry or the source reports do not say something you want to say ("the organisation pulled the tool"), either find the sentence in the sources or mark the sentence in your notes as `inferred: ...`.
- **Keep the notes short.** Three to six bullets. The reading is reconstructive; over-noting here is a procrastination shape for the four-lens work that follows.

**Checkpoint 2:**

- [ ] Raw notes are three to six bullets, observation-only.
- [ ] Any inferred content is marked `inferred: ...`.
- [ ] You have not yet started the four-lens work — the file section headers for lenses 1–4 are empty or have placeholders only.

---

## Step 3 — Minutes 20–50: four-lens read (30 min, ~7–8 min per lens)

Work through the four lenses in order. For each, write three to five bullets at most — the lens is a lens, not an essay. Over-writing any single lens is the specific failure mode the lab is calibrating against.

### Lens 1 — Enablement-side shape (7–8 min)

Chapter 03 writes this lens as *who filed the first report, which Chapter 01 signal source would this have been, what was the recognition latency, was there a kill-switch pull*. Many AIID/AIM entries do not spell these out explicitly; reconstruction is expected and the chapter names reconstruction as imperfect and worth flagging.

Specifically:

- **First-report source.** If a journalist filed the first public report, the equivalent inside the deploying organisation would often have been a champion field report (operator-adjacent) or an external complaint (customer-facing) that ran faster internally than the journalist did. Mark the equivalent and flag any inference.
- **Chapter 01 signal classification.** Of the four signal sources — champion field report, usage anomaly, outcome regression, external complaint — which would this have surfaced on? The classification is often not obvious; incidents visible publicly often surfaced internally on more than one source in parallel.
- **Recognition latency.** From the dates in the source reports, infer the gap between the underlying event and the organisation's internal recognition. The chapter names recognition speed as the organisation's primary constraint on regulator-notification clocks (Chapter 07); this lens is where the number lives.
- **Kill-switch pull.** Did the deploying organisation pull the tool (publicly visible)? If so, when relative to the underlying event? If not, what did they do instead (restrict, modify, carry on)?

### Lens 2 — Policy-coupling weakness (7–8 min)

The four failure modes Chapter 03 names:

- Policy did not exist for this use.
- Policy existed but did not reach the operator.
- Policy was known and operator acted outside it.
- Tool was outside the approved envelope (shadow use).

Pick the one failure mode the entry is most consistent with. Mark any of the four that the reports actively rule out (if the organisation publicly stated "operator had completed the training module", failure mode 2 is ruled out). Note where the mod-102 artefact set the incident maps to — use policy, SOP, AUP, training package, support ladder, champion list, kill-switch runbook.

If the entry is a shadow-use case specifically, note that explicitly. Chapter 03 treats shadow use as a sub-pattern that recurs across both databases and names the enablement-side lessons — not "ban all consumer tools" but AUP shape, approved-envelope proximity to operator needs, and champion-network detection.

### Lens 3 — Communication posture (7–8 min)

Look for two surfaces in the source reports:

- **Internal communication.** Did the deploying organisation communicate to its users / employees? If the source reports quote internal communications (leaked memos, employee social posts), note what the posture was. Was it the posture-1 (over-committed to a narrative), posture-2 (silence that created speculation), or posture-3 (external characterisation that pre-empted governance)?
- **External communication.** Did the organisation communicate publicly? Was the public communication clear, late, defensive, or absent? Did a vendor-side statement precede or follow the deploying organisation's? Did silence become a bigger story than the incident?

Note the posture-type (1/2/3 from Chapter 01) that the deploying organisation visibly drifted into, if any. Not every incident surfaces a visible posture drift; "no visible drift" is a legitimate observation.

### Lens 4 — Regulator-visibility of the incident class (7–8 min)

Four sub-questions:

- Did a regulator respond publicly (statement, inquiry, enforcement)?
- Did a regulator open an inquiry (the entry or source reports name an investigation)?
- Was a specific statutory reporting obligation triggered — Article 73, GDPR Article 33, HIPAA Breach Notification Rule, state breach-notification law, sector-specific (SR 11-7, FINRA, FDA)? Even where you cannot confirm the organisation reported, flag whether the obligation was *plausibly* triggered.
- Is the class of harm on a known regulator-watch-list for the organisation's sector? (Healthcare chatbots with clinical-decision-adjacent output; credit-scoring with disparate-impact questions; chatbots that emit legal advice; AI in children's products.)

This lens is where the enablement lead calibrates "how fast does recognition need to be, for this class, for the organisation's clock not to slip." Note any clock-sensitive signal.

**Checkpoint 3:**

- [ ] All four lenses have three to five bullets each.
- [ ] No lens has become an essay; no bullet is longer than two sentences.
- [ ] At least one lens notes an inference flag where the entry is silent and the reconstruction is imperfect.
- [ ] Lens 2 names the specific mod-102/103 artefact the incident most closely maps to.
- [ ] Lens 4 notes at least one regulator-visibility signal (even if "no visible regulator response at this time").

---

## Step 4 — Minutes 50–60: parallel to my rollout (10 min)

Three sentences in the file, no more. The three sentences are the pivot from "what happened to the other organisation" to "what this means for my rollout" — the pivot the council read-ahead paragraph will depend on.

- **Sentence 1 — Could this shape occur in my rollout? If so, how?** Specific: not "yes, generally" but "a contact-centre agent could paste a customer's protected-health-information-equivalent into the knowledge-base-grounded assistant under condition X, producing an output that would reach the customer in ticket Y".
- **Sentence 2 — Which artefact in my mod-102/103 set does the parallel expose as insufficient, if any?** Specific: AUP ("the AUP's data-class list does not currently name learning-analytics telemetry explicitly"), SOP ("the SOP's ten-minute accident path does not specify the PHI-paste shape"), support ladder ("the escalation ladder does not name a privacy-officer alternate"), training package ("the specialist-tier content does not include a scenario for this harm shape"), or kill-switch runbook ("the authorisation-criteria list does not include this signal shape").
- **Sentence 3 — What specific mitigating change would the parallel motivate?** Specific: a before/after-at-outline-level change, not "we should improve training".

If any of the three sentences can be paraphrased as "generally, we should be more careful about X", rewrite it. The specificity is what gives the council read-ahead paragraph its council-usable shape.

**Checkpoint 4:**

- [ ] Three sentences present; each is specific enough to action.
- [ ] Sentence 2 names a specific artefact, not a general "the policy".
- [ ] Sentence 3 names a before/after, not a general direction.

---

## Step 5 — Minutes 60–70: the council read-ahead paragraph (10 min)

Chapter 03 writes the paragraph's shape verbatim. Four sentences:

1. One or two sentences on the incident's harm shape (from AIID/AIM).
2. One sentence on the parallel in the organisation's own deployment.
3. One sentence on the artefact-set gap the parallel exposes.
4. One sentence on the specific mitigating change.

The paragraph is the council-usable artefact. It goes in the mod-103 Chapter 02 governance-council read-ahead under the "field signal" slot on a quarterly cadence. The council reads it in slow time, before an incident — "the cheapest way to see both surfaces; either alone is insufficient" (Chapter 03).

Template to adapt:

```markdown
**Precedent read-ahead paragraph (final):**

"[1-2 sentences on the harm — who, what tool shape, what happened, from AIID/AIM; keep specific-enough-to-recognise, short-enough-to-read-in-10-seconds]. [1 sentence on our parallel — name the tool and the specific plausible conditions]. [1 sentence on the artefact-set gap — name the artefact and the shape of the insufficiency]. [1 sentence on the specific mitigating change — named revision, named surface, target cycle]."
```

Three tells worth checking against:

- **The harm-shape sentences are at the right altitude.** Not forensic (not "the guardrail missed the adversarial prompt via technique X"), not vague ("a chatbot said a bad thing"). The council reads harm-shape at the *shape of harm*, not the engineering detail. "A clinical-documentation summariser produced a note that contradicted the patient's record, delivered to a clinician without flagging" is the altitude.
- **The parallel sentence is specific to the rollout.** The council knows the organisation's rollouts. A generic "something similar could happen to us" is weaker than "this shape could occur in our cardiology summariser rollout if a cardiologist paired the tool with a prior-visit note and the tool contradicted the newer record".
- **The mitigating-change sentence names the next cycle.** Chapter 03's shape: "The amendment is co-authored by `head-of-ai-governance` and this role; target is next council cycle." The council is interested in the forward-looking *when*, not just the *what*.

Write the paragraph. Re-read it against the three tells. Revise if any tell fails.

**Checkpoint 5:**

- [ ] Paragraph is four sentences; no more.
- [ ] Sentence 1 (harm shape) is enablement-altitude, not forensic.
- [ ] Sentence 2 (parallel) names the specific rollout and specific plausible conditions.
- [ ] Sentence 3 (artefact-set gap) names a specific artefact.
- [ ] Sentence 4 (mitigating change) names the surface and the target cycle.

---

## Step 6 — Minutes 70–85: debrief (15 min including margin)

Write a short debrief answering these four prompts. One or two sentences each.

```markdown
## Debrief — what the drill taught me

1. **Which of the four lenses was the easiest to read against this entry, and which was the hardest? Why?**
   <answer>

2. **Did I drift into reading-at-the-wrong-altitude (forensic / taxonomy-level / regulator-affairs) at any point? If so, where did I catch it?**
   <answer>

3. **If I ran this entry's paragraph past my `head-of-ai-governance` co-author, which sentence do I expect would get the most redline — and why?**
   <answer>

4. **Which other incident from the database would I want to pair with this one for a quarterly deep-read, and on which lens are the two complementary?**
   <answer>
```

**Checkpoint 6:**

- [ ] All four debrief prompts answered.
- [ ] Prompt 2 names a specific moment of drift (or a specific moment of catching the drift) — not a generic "I kept it at the right altitude".
- [ ] Prompt 4 names a specific second incident (identifier or short name) and a specific lens.

---

## Deliverable

- `precedent-council-read-ahead-<slug>.md` — one to two pages, with:
  - Header block (entry identifier, URL, event date, sector, geography, deploying organisation if named).
  - Raw reading notes (three to six bullets).
  - Four-lens read (three to five bullets per lens).
  - Three-sentence parallel to your rollout.
  - The final four-sentence council read-ahead paragraph.
  - The four-prompt debrief.

## Expected output shape

Roughly 1.5–2 pages of Markdown. The four-sentence paragraph at the end is the council-usable artifact; everything above it is the working file that produced it. If the file is running past three pages, the lens work has drifted into essay territory — trim.

## Checkpoint — self-evaluation

- [ ] The entry picked has a specific parallel to the chosen rollout, not a generic resemblance.
- [ ] All four lenses are read against the entry, with inference flags where the entry is silent.
- [ ] Lens 1 names which of the four Chapter 01 signal sources the incident would have surfaced on.
- [ ] Lens 2 names the specific mod-102/103 artefact the incident most closely maps to.
- [ ] Lens 4 names at least one regulator-visibility signal (triggered obligation, public regulator response, or explicit "no visible response at this time").
- [ ] The three-sentence parallel is specific to the rollout, not generic.
- [ ] The four-sentence council read-ahead paragraph fits the Chapter 03 shape exactly — four sentences, in order, each at the altitude the chapter names.
- [ ] The debrief names a specific moment of reading-altitude drift (or a specific prevention).

## Common failure modes

- **Reading at the engineering altitude.** The lab drifts into questions about the model architecture, the training data, the specific prompt injection technique, the guardrail evaluation. Chapter 03 is explicit — these are the ai-risk-engineer's altitude, and the databases are the harm surface, not the attack surface. Fix: the four lenses are the altitude the enablement lead reads at; the lens questions do not include engineering content.
- **Reading at the taxonomy altitude.** The lab becomes a tagging exercise — classify by sector, by harm type, by deployer, by vendor. Chapter 03's reading is applied, not classificatory; the taxonomy is a filtering surface, not the content.
- **Reading one source only.** The AIID / AIM entry's summary is aggregated from multiple sources; reading only the entry's own description misses the primary sources that carry the enablement-side detail. Fix: read at least two source reports behind the entry.
- **Over-inferring on silence.** The entry does not name a kill-switch pull; the lab writes "the organisation did not pull the tool". Silence in the public record is not evidence of non-action — it is evidence of non-reporting. Chapter 03: "A low count for an incident class in the databases does not mean the class is rare — it means it is not well-reported." Fix: mark inferences as `inferred: ...` and keep the confidence calibrated.
- **A council read-ahead paragraph that is generic.** "Organisations should ensure training is comprehensive and policies are up to date." No council member can act on this paragraph. Fix: specificity is the paragraph's value — name the rollout, name the artefact, name the target cycle.
- **Skipping the parallel-to-my-rollout step.** The paragraph becomes a summary of someone else's incident, which is not what the council read-ahead is for. The council already reads press; it does not need the enablement lead to re-present a public incident without the organisational parallel. Fix: the parallel-to-my-rollout is the content; the public-incident summary is the lead-in.
- **A single deep-read without a reading cadence.** The lab itself is a single deep-read; without the monthly scan around it, the reading muscle decays. Fix: the debrief's prompt 4 (which second incident to pair for a quarterly deep-read) is the specific bridge to the cadence; take the debrief seriously.

## What this lab prepares you for

Chapter 03 is the one chapter in the module without a direct exercise — because the reading cadence is a *standing cadence*, not a one-time artefact. The lab is the standalone drill that builds the muscle: read one incident at the right altitude, run it through the four lenses, author the council paragraph. In production, the same drill runs on the monthly scan (shorter, 20 minutes) and the quarterly deep-read (longer, 2 hours, 2–3 incidents). The council read-ahead paragraphs the drill produces are the quarterly "field signal" slot content on the mod-103 Chapter 02 read-ahead. Over a year, 8–12 such paragraphs populate the governance council's precedent library — the surface the council reads in slow time so it is not reading precedent under incident pressure. Running the drill once standalone is the calibration for running it twenty times a year in 20-to-120-minute budgets. The paragraph that lands on the council read-ahead is the enablement lead's primary external-precedent voice to the council; the muscle for that voice is built one incident at a time.
