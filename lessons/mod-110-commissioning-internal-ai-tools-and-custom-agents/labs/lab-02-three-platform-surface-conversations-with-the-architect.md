# Lab 02 — Three Platform-Surface Conversations with the Agentic Systems Architect

**Duration:** 60–75 minutes
**Format:** guided solo authoring — draft the three short, load-bearing questions the commissioner asks the `agentic-systems-architect` on each of the three platform surfaces (control plane, knowledge gateway, context layer); draft the commissioner's **read** of three simulated architect answers; identify which brief sections and which rollout-artefact-set slots each answer changes
**Grounding chapters:** [04 — Handing Architectural Depth to the Agentic Systems Architect](../04-handing-architectural-depth-to-the-agentic-systems-architect.md) (the three platform surfaces, the three recurring consultation surfaces, the vocabulary trap); [02 — The Commissioning Brief as the Load-Bearing Artifact](../02-the-commissioning-brief-as-the-load-bearing-artifact.md) (the eight sections — the lab reads architect answers back into brief sections)

## Objective

Build the sentence-level muscle of the **architect consultation**: the three short questions the commissioner asks about control plane, knowledge gateway, and context layer, and the specific re-reading of brief sections each architect answer triggers. Chapter 04 is explicit that R20 — agent-platform / architectural depth — is **below-threshold** at 0.19: the commissioner is consulted on the platform decision, does not design it, and does not own it. The whole value the commissioner brings to the conversation is the right three questions and the discipline to read answers back into **brief scope**, not back into **architecture scope**.

The output is a two-part Markdown artefact: (Part A) your three questions phrased in the commissioner's voice, and (Part B) your read of three simulated architect answers — one per surface — each named in terms of (i) what it changes in the commissioning brief you would hand an `applied-ai-engineer`, (ii) what it changes in the rollout artefact set the brief binds to, and (iii) whether the posture is drifting toward Chapter 01's designer posture at any point in your questions or reads.

This lab is not Exercise 03. Exercise 03 authors the three-page handoff contract with the `applied-ai-engineer` (one of its grounding chapters is Chapter 04, but the architect consultation is one slice of a much larger artefact). The lab zooms into the architect-consultation slice at sentence altitude so the commissioner has rehearsed the questions and the read before the live platform-surface conversation lands on the calendar.

## Prerequisites

- Chapter 04 read end-to-end, especially:
  - *Three platform surfaces the commissioner meets* — control plane, knowledge gateway, context layer (and the load-bearing question per surface).
  - *The three recurring consultation surfaces* — platform sizing, platform constraints feeding the brief, platform-adjacent kill-switch coordination.
  - *The vocabulary trap* — using architectural language with the business sponsor signals drift.
- Chapter 02 read, specifically Section 4 (non-negotiable guardrails) and Section 8 (rollout-artefact-set binding) — these are the brief sections the architect's answers most often change.
- Chapter 01 re-read — specifically posture 1 (designer); the drill's red-team check is whether a question or a read has started designing at the architect's altitude.
- A single Markdown file and a timer.
- A chosen organisation and a chosen commission (carry from Exercise 01 if you did it; otherwise pick one of the four organisations the module's exercises use).

## Setup

Create `platform-surface-conversation.md` with this skeleton:

```markdown
# Platform-Surface Conversation with the Agentic Systems Architect — <rollout> — <date>

**Commission under consideration:** <one line from Exercise 01 or the chosen organisation's sample commission>
**Architect's current platform posture (stipulated):** <one line — e.g., "evaluating AWS Bedrock Agents vs. an in-house control plane"; name needs-research if you do not know>
**Commissioner's goal in this consultation:** read the platform's shape as it affects **this commission's brief**, without drifting into architectural design.

---

## Part A — The three questions

### Question 1 — Control plane
<the question, in commissioner voice>

### Question 2 — Knowledge gateway
<the question, in commissioner voice>

### Question 3 — Context layer
<the question, in commissioner voice>

---

## Part B — Reading the architect's answers

### Answer 1 — Control plane
**Architect's simulated answer:**
<three to four sentences>
**My read:**
- Brief sections changed: <named sections and the specific change>
- Rollout-artefact-set slots changed: <named slots and the specific change>
- Build-cost / maintenance-cost implications: <one sentence>

### Answer 2 — Knowledge gateway
<same shape>

### Answer 3 — Context layer
<same shape>

---

## Debrief
<entries>
```

Set your timer to 70 minutes. Treat the final 10 as debrief-and-margin.

---

## Step 1 — Minutes 0–10: ground in the three surfaces (10 min)

Re-read Chapter 04's *Three platform surfaces the commissioner meets* section. For each of the three surfaces, write one sentence in your own words naming (i) what the surface is in plain English, (ii) why the commissioner cares (what brief section it touches), and (iii) the specific posture risk if you overshoot the question:

```markdown
**The three surfaces, in my own words:**
1. **Control plane** — the runtime that executes agents (orchestrates steps, calls tools, holds session state, enforces guardrails). The commissioner cares because Section 4's guardrails are enforceable only on constraints the control plane implements. The posture risk at overshoot: asking which planner algorithm, retry logic, or step-router design to use — that is engineering territory.
2. **Knowledge gateway** — the retrieval surface between the LLM and the organisation's content (vector indexes, document stores, search APIs, access-control integration). The commissioner cares because Section 4's data-class constraints are either enforced at the gateway or reproduced per tool, which has brief-scope and maintenance-cost implications. The posture risk at overshoot: recommending a specific embedding model, chunking strategy, or retrieval pattern — engineer territory.
3. **Context layer** — the layer that assembles the prompt from the system prompt, retrieved context, conversation history, user profile and permissions, and policy references. The commissioner cares because policy updates (mod-103 revisions) propagate to deployed tools *through the context layer*. The posture risk at overshoot: writing a prompt template or specifying how the context should be structured — engineer territory.
```

These three posture risks are the fingerprints you are reading your own questions for in Step 2.

**Checkpoint 1:**

- [ ] Three surface-reads written in your own words.
- [ ] Each has the brief-section link (Section 4, Section 8) named explicitly.
- [ ] Each has the posture-risk-at-overshoot named explicitly.
- [ ] Time on the clock still under 10 minutes.

---

## Step 2 — Minutes 10–30: draft the three questions (20 min — about seven minutes per question)

Chapter 04 writes each question verbatim; the lab's muscle is **phrasing the question so that it is binding on what the commissioner needs to know for the brief, without designing**. Templates to adapt (each question should be one to two sentences, max three):

### Question 1 — Control plane (template to adapt)

> "Which guardrail shapes does the control plane support today — approval gates, human-in-the-loop callouts, data-class filters, action-authorisation, escalation routing — and which are on the roadmap? For my commission's Section 4 guardrails [name the specific guardrails from your brief], which of them does the platform enforce natively, and which does the point-tool commission have to implement and maintain itself?"

**Red-team your draft against the Chapter 01 designer posture:**

- Does the question specify a planner pattern, retry-logic preference, orchestration framework, or a specific control-plane product? If so, pull it out — the commissioner's job is to ask what the platform *does*, not to tell the architect what it should do.
- Does the question name a specific guardrail from your brief's Section 4? If not, the question is generic and the architect's answer will be generic — the brief-scope read in Part B depends on the question being bound to the specific Section 4 constraints you are trying to enforce.

### Question 2 — Knowledge gateway (template to adapt)

> "Does the knowledge gateway enforce access control against the underlying document's permissions at retrieval time, or does each tool-level commission reproduce the access check? For my commission's Section 4 data-class constraints [name the specific constraints — e.g., 'PHI must not be emitted to the operator-visible channel for an operator outside the care team'], where does the enforcement sit — gateway or tool?"

**Red-team your draft against the Chapter 01 designer posture:**

- Does the question recommend a specific embedding model, chunking strategy, or vector-store product? If so, pull it out.
- Does the question explicitly reference the mod-103 data-handling SOP's data-class vocabulary, or at least the Section 4 data-class constraints from your brief? If not, the answer will not be readable back into Section 4.

### Question 3 — Context layer (template to adapt)

> "When mod-103 revises the data-handling SOP, how does the change propagate through the context layer to every commissioned tool on the platform? Specifically, if a new data-class constraint lands next quarter, does my commission's context pick it up automatically from a central policy artefact, or does the tool need a code change?"

**Red-team your draft against the Chapter 01 designer posture:**

- Does the question specify a prompt template, a context-assembly pattern, or a specific caching strategy? If so, pull it out.
- Does the question name the specific mod-103 artefact (data-handling SOP, AUP, intake questionnaire) whose propagation you care about? If not, the answer will be generic ("we update a config file") rather than diagnostic.

**Timebox discipline.** Seven minutes per question is generous. If any question is taking longer, you are probably over-specifying — the commissioner's job is to ask the shape-of-the-answer question, not the full-engineering-brief question. Cut and move on; the Part B reading is where the depth lives.

**Checkpoint 2:**

- [ ] Three questions drafted, one per surface, one to three sentences each.
- [ ] Each question references the specific Section 4 constraint, data-class, or mod-103 artefact from your commission — not generic language.
- [ ] Each question has passed the red-team pass against Chapter 01 posture 1 — no planner pattern, no embedding model, no prompt template named.
- [ ] No question is longer than three sentences.

---

## Step 3 — Minutes 30–55: simulate the three architect answers and author your read (25 min — about eight minutes per answer)

For each of the three questions, you (playing architect) write a three-to-four-sentence answer that is plausible and specific — not a one-line "yes" or a vague "it depends." Then you (back as commissioner) read the answer and name:

- **Brief sections changed.** Which Chapter 02 section the answer forces a revision to, and the specific revision (e.g., "Section 4 — add the action-authorisation constraint for operator-visible PHI emission, because the control plane does not natively enforce this and the tool must implement it; also add a line in Section 7 noting the maintenance owner is responsible for maintaining this constraint across model-provider version bumps").
- **Rollout-artefact-set slots changed.** Which Section 8 slot(s) the answer re-opens — most commonly the data-handling SOP slot, the kill-switch runbook slot, and the support-and-escalation-path slot. The lab's discipline is that each answer *does* change at least one Section 8 slot; if your read does not name one, re-read the answer.
- **Build-cost / maintenance-cost implications.** One sentence naming the delta. "Native platform enforcement → lower build cost, shared maintenance" vs. "per-tool reproduction → higher build cost, point-tool maintenance owner carries the constraint."

Template simulated answers (you can use these directly, or author your own — the point is that the answer be specific enough to force a brief-sections read):

### Simulated answer 1 — Control plane (adapt or use as-is)

> "The control plane supports approval gates for named action types (external send, financial-write, customer-record-modify) out of the box, and we have a configuration surface to add new action types on a per-tool basis. Data-class filters are on the roadmap for Q+2. Human-in-the-loop callouts are implemented but the SLA for the callout isn't platform-enforced — the tool has to manage the human-availability window itself. Escalation routing works for a fixed set of downstream destinations; a new destination is a two-week platform change."

**Read exercise.** This answer forces your Section 4 revision in three places: (i) if your commission needs a data-class filter, Section 4 now has to specify that the tool reproduces the filter until Q+2 (and Section 5 budget absorbs that cost); (ii) the human-in-the-loop callout needs a Section 4 line on how the tool manages availability and what happens on timeout; (iii) if your commission's escalation destination is not on the fixed list, Section 6 needs to accommodate the two-week platform change or Section 4 needs an alternative destination. Section 8's kill-switch slot now has to reference the platform-level kill (Chapter 04 Consultation 3). Build cost goes up; maintenance cost goes up proportionally to the per-tool guardrail work.

### Simulated answer 2 — Knowledge gateway (adapt or use as-is)

> "The knowledge gateway today respects the underlying document's permissions at ingestion time — only documents the ingesting principal has read access to make it into the index. Retrieval-time access control is not enforced at the gateway; each tool authenticates the end user against the index it retrieves from, and we trust the tool to do the check. There is a ticket for retrieval-time access control that we have not scoped yet."

**Read exercise.** This answer tells you that the gateway does *not* enforce the Section 4 data-class constraint at retrieval time — every commission has to reproduce the check in the tool. Section 4 must now explicitly name the retrieval-time access check as the tool's responsibility; Section 8's data-handling SOP slot must reference the per-tool check; Section 7's maintenance commitment must size for the ongoing responsibility (including re-checking the implementation against mod-103 revisions). This is the policy-drift risk Chapter 04 names explicitly; the brief must call it out rather than inherit it silently.

### Simulated answer 3 — Context layer (adapt or use as-is)

> "The context layer references a central policy artefact that we refresh from the mod-103 source weekly. Tools pick up the refresh automatically on their next session start. There is a flag the tool can set to override the central artefact for a named exception, but exceptions are audited against the governance council quarterly."

**Read exercise.** This is the best-case answer: the context layer propagates policy updates automatically, which means Section 4's data-handling references are durable across mod-103 revisions and Section 7's maintenance commitment does not have to carry the per-tool refresh cost. The brief can lean into the platform — Section 8's data-handling SOP slot references the central artefact; Section 4's language can be stable against revision. The override flag introduces a governance surface: the brief should explicitly name whether the tool uses the override (if so, Section 4 names it and the quarterly audit is added to the maintenance commitment), or explicitly declines to use it. Build cost is lower; maintenance cost is lower.

**Checkpoint 3:**

- [ ] Each of the three answers has a brief-sections read with specific sections named and specific revisions described.
- [ ] Each read names at least one Section 8 rollout-artefact-set slot that the answer re-opens.
- [ ] Each read names the build-cost / maintenance-cost delta in one sentence.
- [ ] No read drifts into "here is how I would architect the platform differently" — the read is **what this answer forces in the brief**, not **what I would have the platform do**.

---

## Step 4 — Minutes 55–70: cross-conversation vocabulary-trap check and debrief (15 min)

Chapter 04 names a specific drift — **the vocabulary trap** — in which the commissioner starts using architectural vocabulary with the business sponsor, Finance, and the governance council. The test the chapter names: *if an architecture term appears in the brief's Section 1 (problem statement) or in a business-sponsor communication, the drift is happening.*

Apply the test to your three questions and your three reads. For each sentence that uses architectural vocabulary (control plane, knowledge gateway, context layer, embedding, retrieval, chunking, planner, orchestration, token, etc.), ask: *would this sentence make sense to the business sponsor or `head-of-ai-governance` in a brief Section 1 or in an exec-sponsor communication?* If the answer is no, the sentence belongs in the engineer-and-architect-facing part of the artefact only — flag it with `[engineering-facing]` in your file.

Then write the four-prompt debrief:

```markdown
## Debrief — what the drill taught me

1. **Which of the three questions was hardest to keep from drifting into architectural design, and what specific word did you have to pull out during the red-team pass?**
   <answer>

2. **Which architect answer forced the largest brief revision? Which Section 8 slot did you most underestimate on first read?**
   <answer>

3. **How many of your sentences are tagged `[engineering-facing]`? Of those, is there one that could be re-phrased in rollout-vocabulary (mod-102 artefacts, mod-106 scorecard metrics) without losing the diagnostic point?**
   <answer>

4. **If the architect's platform decision shifted next quarter from "AWS Bedrock Agents" to "in-house platform" — or vice versa — which of your three questions would change the least, and why does that tell you which question is the most durable?**
   <answer>
```

**Checkpoint 4:**

- [ ] Every architectural-vocabulary sentence in your file has been checked against the vocabulary-trap test; `[engineering-facing]` tags are applied where the sentence does not translate to business-sponsor or governance-council vocabulary.
- [ ] All four debrief prompts answered.
- [ ] Prompt 1 names a specific word pulled out (e.g., "embedding model," "retrieval pattern," "planner").
- [ ] Prompt 4 names a question (not all three equally) as the most durable across platform-product changes — the point of the prompt is that at least one of the three questions is about the shape of the answer rather than the specific product, and that is the most durable question.

---

## Deliverable

- `platform-surface-conversation.md` — one file with:
  - A header naming the commission and the architect's platform posture.
  - Part A — three questions, one per surface, each red-teamed against Chapter 01 posture 1.
  - Part B — three simulated answers plus the commissioner's read of each (brief sections changed, Section 8 slots changed, build-cost / maintenance-cost implications).
  - Vocabulary-trap pass (sentences tagged `[engineering-facing]` where appropriate).
  - Four-prompt debrief.

## Expected output shape

Roughly 2–3 pages of Markdown. Questions are short (one to three sentences); reads are the substantive part (three to six sentences per answer, naming specific brief sections). If the file is running past four pages, the drill has drifted into Exercise 03 handoff-contract territory and should be trimmed.

## Checkpoint — self-evaluation

- [ ] Three questions, one per surface, each naming a specific Section 4 or mod-103 artefact from your commission, each red-teamed against Chapter 01 posture 1.
- [ ] Three simulated answers, each three to four sentences, each specific enough to force a brief read.
- [ ] Three reads, each naming the specific brief sections changed, at least one Section 8 slot re-opened, and the build-cost / maintenance-cost delta.
- [ ] No read designs the platform or recommends a specific architectural pattern — the read is scope-side, not design-side.
- [ ] Vocabulary-trap pass applied; `[engineering-facing]` tags are honest.
- [ ] Debrief names a specific word pulled out, a specific Section 8 slot underestimated, and a judgement about which question is the most durable across platform-product changes.

## Common failure modes

- **Overshooting into platform design.** The question *"Which guardrail shapes does the control plane support?"* is the commissioner's question. The question *"Why doesn't the control plane use a reflection loop for planner stability?"* is the commissioner designing at the architect's altitude. Chapter 04 is explicit: R20 is below-threshold at 0.19; the commissioner is consulted, not designing. If your draft question names a design pattern, cut it.
- **Overshooting into model choice.** Model choice is engineer territory, not architect territory. Questions about which model the architect recommends (Claude, GPT, Gemini, an open-weights model) are mis-routed — the architect does not pick the model; the engineer does. The commissioner's architect-facing questions are about the surfaces the platform exposes, not about the models that run on it.
- **Generic questions that produce generic answers.** A question that does not reference your commission's specific Section 4 constraints will get a generic answer the architect could give to any commissioner. The brief-sections read in Part B depends on the question being bound to specific constraints — if your read has nothing specific to change in Section 4, go back and specify the question.
- **Reads that re-design the platform.** The read on an architect's answer is **what this answer forces in my brief**, not **what I would change about the platform**. If the architect's answer surfaces a gap you think the platform should close, that is platform-roadmap input — see Chapter 04 Consultation 1 and 2 — and belongs in a separate artefact (the portfolio projection), not in the current commission's brief.
- **Vocabulary-trap leakage into the business-sponsor surface.** If a sentence in your draft mentions "the context layer" without an `[engineering-facing]` tag, it is a candidate for leaking into the problem statement of the brief or into the exec-sponsor update. Chapter 04's vocabulary-trap test: would this sentence make sense to the business sponsor? If no, tag it.
- **Skipping the Section 8 re-open.** Every architect answer changes at least one rollout-artefact-set slot — usually the data-handling SOP, the kill-switch runbook, or the support-and-escalation path. If a read does not name a Section 8 change, the read is incomplete.

## What this lab prepares you for

Exercise 03 authors the three-page handoff contract between the commissioner and the `applied-ai-engineer`; Chapter 04 is one of its grounding chapters. The handoff contract assumes the architect consultation has already happened — the platform-shaped constraints on the commission are already read back into the brief by the time the contract is signed. In production, the architect consultation is one of several conversations the commissioner has before the brief is handed to the engineer; running the drill once builds the sentence-level muscle for the three load-bearing questions and the brief-scope-side reading of the answers. The commissioner's authority on the platform surface is specifically *not* to design — it is to ask the right three questions and read answers back into brief scope and rollout-artefact-set binding. Once the muscle is built, the real consultation takes thirty minutes and produces a sharper brief; without the muscle, the same conversation drifts into "what do you recommend we do," which is the Chapter 01 designer posture inviting itself to the platform table.
