# Lab 01 — Author the First-Hour Internal Comms Set

**Duration:** 60–75 minutes
**Format:** guided solo authoring — four short internal-communications artifacts the enablement lead writes in the first hour, each red-teamed against the three Chapter 01 posture failures
**Grounding chapters:** [01 — The Enablement Side of the Incident Path](../01-the-enablement-side-of-the-incident-path.md) (the three postures that collapse the role on contact), [04 — The First Ten Minutes to the First Hour](../04-the-first-ten-minutes-to-the-first-hour.md) (the T+7, T+20–T+30, T+45 communications), [02 — The Kill-Switch as an Operating Artifact](../02-the-kill-switch-as-an-operating-artifact.md) (Property 5 — communications on prepared channels)

## Objective

Write the **four short internal-communications artifacts** the enablement lead sends under the T+0–T+60 timeline. Each is one-to-four sentences; each goes to a different internal audience; each is red-teamed against the three Chapter 01 posture failures (investigator, mute, spokesperson) before it is final.

The four artifacts, in the order they are written in a real first hour:

1. **The paging message to the governance-side owner** (T+7).
2. **The champion silent-brief** (T+20–T+30, default-mode message to every affected-function champion).
3. **The help-channel operator script** (T+20–T+30, what Tier 1 support tells operators who ask).
4. **The exec informational notification** (T+45, to the exec sponsor).

Chapter 04 writes the *shape* of each; Chapter 02 Property 5 names the three prepared internal channels (champion network, help channel, exec informational — and no external channel); Chapter 01 names the three postures the sentences most often drift into. The lab zooms in on the sentence-level muscle so the four artifacts are fast to produce under pressure instead of invented on the fly.

This lab is not Exercise 01. Exercise 01 produces a full four-signal triage log and a first-hour timeline for one carried signal, with the champion-brief entry and the exec informational entry present as timeline rows. The lab sits one layer below: the sentence-level authoring of the four comms artifacts themselves, with the red-team panel the exercise does not run.

## Prerequisites

- Chapters 01, 02, and 04 read end-to-end. Especially:
  - Chapter 01 — *The three postures that collapse the role on contact* (posture 1 investigator, posture 2 mute, posture 3 spokesperson).
  - Chapter 02 — *Property 5 — Communications go out on prepared channels, not improvised ones*.
  - Chapter 04 — *T+7 — page the named governance-side owner*, *T+20 to T+30 — brief the champion network silently*, *T+45 — send the exec informational notification*.
- A chosen rollout. If you did Exercise 01, carry the same rollout. Otherwise pick one of:
  - A 4,000-person professional-services firm rolling out a coding assistant to its software-engineering population, now expanding to full engineering GA.
  - An 8,000-person regional health system rolling out a clinical-documentation summarisation tool to physicians in three specialties with BAA coverage.
  - A 12,000-person bank rolling out a knowledge-base-grounded customer-service assistant to contact-centre agents, co-authored with model risk management under SR 11-7.
  - A 2,500-person ed-tech vendor rolling out an internal AI-enablement platform for employees whose outputs can touch customer-facing deliverables.
- A single Markdown file.
- A timer.

## Scenario

For this lab, use a plausible champion-field-report signal on the chosen rollout:

> At T+0, a champion on your rollout files a report tagged `incident-shaped`. Narrative: an operator used the tool to generate an output that reached an external party (patient, customer, client — the one appropriate for your chosen rollout), and the output contained content the operator believes should not have been shared. The champion has preserved the prompt and output. You have classified the source as a champion field report (Chapter 01, signal type 1). You have preserved the primary signal and written your T+5 four-item self-brief. You are now at T+7 and need to page the governance-side owner, and plan the three messages that follow at T+20–T+30 and T+45.

A champion field report is the fastest-latency, most specific signal shape, and is the one where all three posture failures are plausibly in play within the first hour. The scenario is chosen deliberately as the hardest shape for this lab.

## Setup

Create `first-hour-internal-comms-set.md` with this skeleton:

```markdown
# First-Hour Internal Comms Set — <rollout> — <date>

**Signal source:** champion field report (Chapter 01, signal type 1)
**Drafter:** AI Enablement Lead (me)
**Governance-side owner being paged:** head-of-ai-governance (L60) — <named role on your escalation ladder; mark `needs-research` if the ladder is stale>
**Affected function(s):** <from the rollout — e.g., "cardiology team", "US engineering GA cohort", "tier-1 contact-centre">
**Standing champion channel:** <name — e.g., "#ai-champions"; mark `needs-research` if unknown>
**Standing help channel:** <name — e.g., "#tool-help">
**Standing exec informational channel:** <email or thread>

---

## Artifact 1 — Paging message (T+7)

**Audience:** named governance-side owner on the escalation ladder; channel per ladder entry.

**Draft v0.1:**

**Red-team pass:**
- [ ] Not pre-committed to a narrative (posture 1 — investigator)
- [ ] Not substantive characterisation of the incident
- [ ] Short enough to land in minutes, not require reading

**Draft v0.2 (after red-team):**

---

## Artifact 2 — Champion silent-brief (T+20–T+30)

<same shape>

---

## Artifact 3 — Help-channel operator script (T+20–T+30)

<same shape>

---

## Artifact 4 — Exec informational notification (T+45)

<same shape>

---

## Debrief — what the drill taught me

<entries>
```

Set your timer to 60 minutes. Treat the final 10 as the debrief-and-margin window.

---

## Step 1 — Minutes 0–5: ground in the three posture failures (5 min)

Re-read these three short passages from Chapter 01 — not for content, for *shape of drift*:

- *Posture 1 — The enablement lead becomes the investigator* (what pre-committing to a narrative looks like in sentence form).
- *Posture 2 — The enablement lead becomes mute* (what silence or stepping-back looks like in the first-hour comms).
- *Posture 3 — The enablement lead becomes the spokesperson* (what substantive characterisation to an external-reading audience looks like).

Then write one line per posture in your file, naming in your own words the sentence-shape that signals each drift:

```markdown
**What each posture looks like at the sentence level:**
- Posture 1 (investigator): names a cause ("the guardrail missed X"), attributes model behaviour, describes what the model "was doing".
- Posture 2 (mute): no outbound comms to champions, no help-channel script, no informational to exec sponsor — silence while governance works.
- Posture 3 (spokesperson): substantive characterisation of the incident in a channel that can leak, pre-empt governance-authored framing, or constrain legal/regulator posture.
```

These are the three distortions the four drafts will be red-teamed against.

**Checkpoint 1:**

- [ ] Three-line note on the three postures is written at the top of your file.
- [ ] Time on the clock is still under 5 minutes.

---

## Step 2 — Minutes 5–15: draft the paging message (10 min)

**Audience and channel.** The named governance-side owner on your escalation ladder — by default `head-of-ai-governance` (L60) for a champion field report tagged `incident-shaped` touching an external party. If your organisation's shape routes to `ai-risk-engineer` (L25) or SOC first for a specific signal shape, name that owner instead. Use the channel named on the ladder (phone, dedicated Slack channel, named on-call rotation) — not email.

**Target shape.** Chapter 04 is explicit: "The paging message is short: *'Signal of shape X has arrived on surface Y. I am preserving evidence. Need you on the thread.'* Not a pre-committed narrative; a request."

Template to adapt:

```markdown
**Draft v0.1:**
"[Owner name/role]: Signal of shape [champion field report tagged incident-shaped; operator output reached external party; champion preserved prompt + output] has arrived on [surface — e.g., the #ai-champions field-report queue] at [T+0 timestamp]. I am preserving evidence. Need you on the thread."
```

**Red-team your v0.1 against the three postures:**

- **Posture 1 (investigator).** Does the message name a cause ("guardrail failure", "prompt injection", "the model hallucinated")? Does it attribute model behaviour? If so, strip the cause. The message is a *request for the governance-side owner on the thread*, not a brief on what happened in the model. Describing what the operator did and what the external party received is observation; describing what the model was "doing" is a finding.
- **Posture 2 (mute).** The message is short, but is it *too* short? A paging message that reads only "Need you, call me" leaves the owner choosing the latency. Chapter 04's shape names the signal shape, the surface, and the evidence state — those three elements let the owner read the urgency without needing to call back first.
- **Posture 3 (spokesperson).** This one is unlikely on a paging message to a named internal owner, but check anyway: does the message contain language that would read badly if it were forwarded to an external party? The paging message is an internal request, but under incident scrutiny internal messages can be subpoenaed. Keep the language observation-only even on the paging message.

**Checkpoint 2:**

- [ ] Paging message v0.1 is written and under three sentences.
- [ ] Red-team checkboxes are honestly ticked or revised against.
- [ ] Draft v0.2 is final, or a copy-forward from v0.1 with a note.

---

## Step 3 — Minutes 15–30: draft the champion silent-brief (15 min)

**Audience and channel.** Every affected-function champion on the rollout's champion list, via the standing champion channel (Chapter 02 Property 5, Chapter 04 T+20–T+30).

**Why "silent" brief.** The chapter's default at T+20–T+30 is a silent brief: pause operator-facing cadence pending governance-approved guidance. The message does not describe the incident, does not characterise severity, does not promise a timeline. It pauses the standing cadence and buys the governance side time to produce an approved frame.

Template to adapt — Chapter 04 writes it verbatim as a starting point:

```markdown
**Draft v0.1:**
"A signal has reached the enablement team on tool [X]. We are coordinating with governance. Please pause operator-facing comms on this tool until further notice. Do not engage substantively with operator questions; direct operators to the help channel. We will update within the next 60 minutes."
```

Adapt only what is organisation-specific — the tool name, the help channel name, the standing cadence slot being paused. Do not expand beyond Chapter 04's shape.

**Red-team your v0.1 against the three postures:**

- **Posture 1 (investigator).** Does the message describe anything about what happened? If the champion reads the message and learns anything about the incident other than "there is one and we are coordinating with governance", the message has crossed into substantive characterisation. The champion is trained to carry trusted operator-facing content; the champion will carry whatever the message says. Strip anything the governance side has not approved.
- **Posture 2 (mute).** Does the message *send*? The posture-2 failure here is sending nothing — the enablement lead escalates cleanly and then goes silent while governance works, leaving champions to field operator questions with no guidance. The silent-brief is explicitly a *message*, not silence. The word "silent" names what the message does not characterise, not whether a message goes.
- **Posture 3 (spokesperson).** Does the message promise a specific operator-facing frame ("we will tell operators the tool is safe") or a specific timeline ("resolved by EOD")? Both pre-empt governance-approved content; strip them.

Two Chapter 04 tells worth checking against:

- **"Please pause operator-facing comms"** is the specific ask, not "please stand by" or "please hold". The pause is an operational action the champion takes; the standing cadence is affirmatively paused, not waiting on further guidance to resume.
- **"We will update within the next 60 minutes"** is a commitment to the *champion*, not to the *operator*. The 60-minute update may be the approved champion-facing message when the governance side produces it, or another silent extension. The commitment is to the update; the content is governance-approved.

**Checkpoint 3:**

- [ ] Silent-brief v0.1 is adapted to your organisation (tool name, help channel name, standing cadence) without expanding the shape.
- [ ] Message does not describe the incident, characterise severity, or promise a specific operator-facing frame.
- [ ] Red-team checkboxes ticked honestly; v0.2 landed.

---

## Step 4 — Minutes 30–45: draft the help-channel operator script (15 min)

**Audience and channel.** Tier 1 support staff on the help channel for the tool, who will answer operators who ask "what's going on" in the first hour before any governance-approved message has gone out broadly.

**Target shape.** Chapter 02 Property 5 names the help channel as the second of three internal channels and specifies: *"Tier 1 support for the tool has the approved message and the escalation path for operator questions. Operators who ask 'why' are told the enablement team is coordinating an investigation with governance and will send a follow-up on an approved cadence."* Chapter 04 reiterates: *"Operators asking 'is it true that X happened' are told the team is coordinating with governance and will provide an approved update on the stated cadence."*

Template to adapt — this is a *script* for Tier 1, not a message broadcast to operators:

```markdown
**Draft v0.1:**

**If an operator asks "is [tool] working?":**
"The enablement team is coordinating an investigation with our governance partners. We'll send a follow-up on an approved cadence. For now, please route any questions here and we will track them."

**If an operator asks "what happened?":**
"We can't speak to the specifics — the governance team is leading the investigation and will share what's appropriate when they do. If you have new information that might be relevant, please share it here and we'll preserve it for the team."

**If an operator asks "is [data class / my customer / my matter] affected?":**
"We're preserving every question of this shape and the governance team will respond directly if it applies to a specific operator. Please share the specifics here and we'll make sure the right team sees them."

**If an operator asks "is the tool safe to use?":**
"The tool's status is being set by the governance team. We'll send the approved update as soon as we have it; please hold off on new sessions in the meantime."

**Escalation path:** page the enablement lead on <channel> for any question outside these four.
```

**Red-team your v0.1 against the three postures:**

- **Posture 1 (investigator).** The script does not characterise what happened; it does not confirm that an incident exists (strictly it names "an investigation"); it does not describe anything about cause. If the Tier 1 staffer reading the script learns anything substantive about the model or the operator action from the script, the script has crossed. The script's content is deliberately procedural — "we are coordinating; we will send the approved update; preserve what you hear".
- **Posture 2 (mute).** The script is the specific thing that prevents the posture-2 failure in the help channel. Without a script, Tier 1 either sends nothing (and operators speculate) or improvises (and the improvisation becomes a partial substantive characterisation). The script exists so Tier 1 has words to use without improvising.
- **Posture 3 (spokesperson).** Tier 1 is an internal channel; posture 3 is less obvious here. The risk: a Tier 1 staffer, under operator pressure, extends the script with their own characterisation — "it was a prompt injection, I hear" or "we think it's safe for most people". The escalation path (page the enablement lead for anything outside the four scripted responses) is what keeps Tier 1 out of improvised characterisation. Make sure your draft names the escalation path.

Two Chapter 04 tells worth checking against:

- **"An approved cadence"** is deliberately vague on *when*. Tier 1 does not commit to a specific hour; the cadence is set by the governance side.
- **"Preserve every question of this shape"** is a Chapter 02 Property 4 consequence: the help-channel exchange is a preservation surface. Tier 1's incidental job in the first hour is to collect, not to answer.

**Checkpoint 4:**

- [ ] Script covers at least four distinct operator question-shapes with distinct responses.
- [ ] No response characterises what happened, confirms the shape of harm, or promises a specific resumption time.
- [ ] Escalation path named: anything outside the scripted responses routes to the enablement lead.
- [ ] Red-team checkboxes ticked honestly; v0.2 landed.

---

## Step 5 — Minutes 45–55: draft the exec informational notification (10 min)

**Audience and channel.** The exec sponsor named in mod-102 Chapter 03 (artifact set) and mod-106 (scorecard). Channel per the sponsor's preference — email, dedicated channel, or sponsor's chief of staff.

**Target shape.** Chapter 04 is explicit on the four-sentence shape. Verbatim from the chapter:

- *One sentence: a signal has crossed into incident territory on tool X.*
- *One sentence: `head-of-ai-governance` is leading the investigation; the enablement side is supporting.*
- *One sentence: internal operator-facing communications are on pause; the governance side will author the approved message.*
- *One sentence: the enablement lead will send the first substantive update at a stated time (set by the governance side, not the enablement side).*

Template to adapt:

```markdown
**Draft v0.1:**
"A signal has crossed into incident territory on [tool X / rollout name]. [head-of-ai-governance / named governance lead] is leading the investigation; the enablement side is supporting. Internal operator-facing communications are on pause; the governance side will author the approved message. I will send the first substantive update at [time set by governance, not by me — leave a placeholder that reads clearly as "awaiting governance-set cadence"]."
```

**Red-team your v0.1 against the three postures — this is the artifact where posture failures are most expensive:**

- **Posture 1 (investigator).** Chapter 04 names over-briefing the exec sponsor as a specific failure mode. Characterisations to watch for: naming a cause ("guardrail failure"), attributing severity ("exposing patient data"), committing a root-cause-read clock ("a cause by EOD"). All three pre-commit the organisation to a narrative the governance side has not yet produced. Strip any of them that crept in.
- **Posture 2 (mute).** The posture-2 failure here is sending *nothing* to the exec sponsor at T+45 on the theory that "nothing is approved yet". Chapter 04 is explicit that an informational notification *does* go — the shape is informational, not substantive, and the exec sponsor is entitled to know that a signal has crossed into incident territory on a rollout they sponsor. Silence creates informal expectations of its own (the exec sponsor learns from a side-channel) that are worse than the four-sentence informational.
- **Posture 3 (spokesperson).** The exec sponsor is internal, but exec sponsors often brief their own peers and external surfaces (board, investors, major customers). Anything substantive in the message can propagate. A message that promises "hourly updates" also propagates; the exec sponsor's peer will ask "did they tell you anything?" and the exec sponsor has to decide what to repeat. Keep the message informational so the exec sponsor's repeat-surface is clean.

Two Chapter 04 tells worth checking against:

- **"At a stated time (set by the governance side, not the enablement side)."** The clock on the first substantive update is a governance-side clock, not an enablement-side promise. Phrasing the time as "governance will set the cadence; I'll relay when I have it" is cleaner than picking a specific time yourself.
- **The message is four sentences, not five.** Chapter 04 is explicit: over-briefing generates expectations the enablement side cannot meet without pulling itself into a substantive-communications role it does not have.

**Checkpoint 5:**

- [ ] Message is four sentences (or fewer), informational not substantive.
- [ ] Does not name a cause, attribute severity, or commit a root-cause clock.
- [ ] First-substantive-update time is a governance-set time, not an enablement-set time.
- [ ] Red-team checkboxes ticked honestly; v0.2 landed.

---

## Step 6 — Minutes 55–65: cross-artifact consistency pass (5 min including margin)

The four artifacts must read as a *family* under the same first-hour frame. Open the file and check:

- [ ] The tool name, affected-function name, and governance-side owner name appear consistently across the four. (Inconsistency here is what makes an audit three months later surface the question "were all four of these sent for the same incident?")
- [ ] Nothing in any of the four crosses into substantive characterisation of the incident — not a cause, not an attributed severity, not a specific resumption time.
- [ ] The paging message (artifact 1) is the shortest; the operator script (artifact 3) is the longest; the two champion-facing and exec-facing messages (artifacts 2 and 4) are roughly similar in length.
- [ ] No artifact promises a timeline the enablement lead does not control. The one commitment the enablement lead can make — "we will update within 60 minutes" in the silent-brief — is a commitment to the champion channel, not to operators or the external surface.

Revise any artifact that fails the cross-set pass.

---

## Step 7 — Minutes 65–75: debrief (10 min including margin)

Write a short debrief answering these four prompts. One or two sentences each.

```markdown
## Debrief — what the drill taught me

1. **Which artifact's v0.1 drifted most into substantive characterisation (posture 1 / 3)?**
   <answer>

2. **Which artifact was most tempting to skip (posture 2)? Why?**
   <answer>

3. **Which specific word or phrase in your v0.1s did the red-team pass force out, and what did you replace it with?**
   <answer>

4. **If the signal source were different — a usage anomaly (slower, more aggregate) or an external complaint (regulator-touching) — which of the four artifacts would change the most, and how?**
   <answer>
```

**Checkpoint 7:**

- [ ] All four debrief prompts answered.
- [ ] Prompt 3 names a specific word or phrase and a specific replacement — not a generic "I tightened the language".
- [ ] Prompt 4 names a specific different-signal-shape and a specific artifact change — the reasoning is what makes the comms set portable to the other three signal sources.

---

## Deliverable

- `first-hour-internal-comms-set.md` — one page, with:
  - Header block (signal source, drafter, governance-side owner being paged, affected functions, named channels).
  - Four artifact sections, each with v0.1, the red-team checkboxes, and v0.2.
  - The cross-artifact consistency pass notes.
  - The four-prompt debrief.

## Expected output shape

Roughly 1.5–2 pages of Markdown. Four short artifacts — paging message in 1–3 sentences, silent-brief in 3–5 sentences, operator script covering four question-shapes, exec informational in 4 sentences. If the file is running past three pages, the drill has drifted into Exercise 01 territory and should be trimmed.

## Checkpoint — self-evaluation

- [ ] All four artifacts present as v0.2.
- [ ] Each artifact's v0.1 was explicitly red-teamed against all three Chapter 01 postures before landing as v0.2.
- [ ] No artifact characterises a cause, attributes a severity, or commits an enablement-set clock on first substantive update.
- [ ] The paging message, silent-brief, and exec informational all match the Chapter 04 verbatim shapes with only organisation-specific substitutions (tool name, channel name, governance-side owner role).
- [ ] The operator script covers at least four distinct question-shapes and names the escalation path for anything outside them.
- [ ] Cross-artifact consistency pass notes are written.
- [ ] The debrief names a specific word that the red-team forced out of at least one artifact.

## Common failure modes

- **"We're investigating X" in the paging message.** The paging message names the *signal shape*, not a theory of the incident. "An operator output reached an external party; champion preserved the prompt and output" is a signal-shape description; "the tool may have exposed PHI through a guardrail failure" is a pre-committed narrative. Posture-1 drift lives here; strip the theory and keep the observation.
- **An "approved" silent-brief that actually characterises the incident.** The silent-brief is specifically designed *not* to characterise. If your silent-brief contains a sentence an operator could paraphrase as "the enablement team said [X] about [what happened]", the brief has crossed. Chapter 04 is explicit — the message does not describe the incident, does not characterise severity, does not promise a timeline.
- **An operator script that over-promises resumption.** Tier 1 under pressure wants to reassure. "The tool will be back shortly" or "we expect to be back online within the hour" are specific posture-3 drifts: the enablement lead does not control the resumption time, and Tier 1 cannot either. The script holds to "we'll send the approved update as soon as we have it; please hold off on new sessions in the meantime".
- **A five-sentence exec informational that adds a cause.** Chapter 04's four-sentence shape is a specific discipline. Adding a fifth sentence — "we suspect it's a configuration issue" or "the team is working on a root-cause read" — is where posture-1 and posture-3 drift stack on the same artifact. Cut the fifth sentence.
- **The exec informational promises a specific hourly cadence.** Chapter 04 names this exactly: over-briefing at T+45 generates informal expectations. "I'll send you an update every hour" is the specific pull into substantive-communications the enablement side does not have.
- **Nothing sent (posture 2) because "everything will be approved after governance writes the message".** The three internal channels and the exec sponsor each receive something at T+20–T+30 or T+45 under Chapter 04. Silence is not an option — the specific sentence the chapter names as the fix is *"silence is not an option."* If any artifact has not landed by its timeline mark, that is the failure, not caution.

## What this lab prepares you for

Exercise 01 produces the triage log and first-hour timeline with these four artifacts present as timeline entries. The exercise's acceptance criterion names the exec informational as "four sentences or fewer, informational not substantive" and the champion-brief as "silent-brief default; the message does not describe the incident" — the artifact-level standard is assumed, not drilled. In production, the four messages are the enablement lead's first-hour voice: every incident uses them; the muscle is built once and reused. Running the sentence-level drill standalone, with the three posture failures as the red-team panel, is the cheapest way to build that voice before the full first-hour timeline needs it under 60 minutes of pressure. The four artifacts, once polished, become organisation-specific templates that drop into the kill-switch runbook (Chapter 02 Property 5) as pre-approved shells the governance-side owner fills in during a live incident.
