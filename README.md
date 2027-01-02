<div align="center">

![Project Singularity · SAPE · Singularity Autonomous Personality Engine](assets/sape.svg)

# Project Singularity

**Can an AI carry a lesson from one experience into a situation it has never seen?**

[Mission](#breaking-the-limits-of-ai) · [Research frontiers](#research-frontiers) · [Meet Ava](#meet-ava) · [SAPE in action](#sape-in-action) · [Evidence](#research-status) · [Roadmap](#research-roadmap) · [Care](#sape-care)

</div>

> **Research snapshot · 2 January 2027**
>
> Ava can retain a memory, revisit a decision and show the records behind it. In a separate experiment, a preference changed when the evidence reversed. Whether that preference improves a future choice remains an open question.

## Breaking the Limits of AI

**Project Singularity** is an independent research initiative inspired by advances in ChatGPT and other language models. We built the **Singularity Autonomous Personality Engine (SAPE)** to simulate how an individual might develop over time in real-world situations.

A language model can write a convincing account of a change of mind. Can we trace that change to an experience? Can the system revise its conclusion when the evidence changes? What happens when someone asks it to forget?

We study those questions by connecting memory, simulated emotions, attention and goals. We test what changes across different histories while keeping permission, privacy and human oversight in place. [Read the AGI research status and experimental results →](https://github.com/SkelleEspe/SAPE-Development/blob/main/AGI_RESEARCH.md)

## Research frontiers

| Horizon | The question we want to answer |
|:---|:---|
| **Sentience** | Could an artificial system have subjective experience? We can inspect memory, self-modeling and self-reports. None of these establishes that a system feels anything. |
| **Artificial general intelligence (AGI)** | Can the same system learn skills, reason across domains and solve unfamiliar problems without a purpose-built rule for each task? |
| **Artificial superintelligence (SI / ASI)** | Could a system reliably exceed human capabilities across many domains? How would people evaluate it, limit its authority and correct mistakes? |
| **Technological singularity** | What could happen if advances in intelligence accelerated further technological change? Which assumptions about that feedback would have to hold? |

These are separate research questions. Success on one would leave the others open. SAPE has demonstrated neither consciousness nor general or superhuman intelligence. We assign no countdown to a singularity.

## Meet Ava

Ava is SAPE’s first persistent digital personality. Her profile can carry a conversation, a question or an unfinished writing project across sessions. A later correction can change which account she uses while leaving the earlier interpretation available for review.

The longer-term aim is a small, photorealistic desktop presence with a natural voice, expressive movement, daily routines and continuity across devices. The current prototype focuses on the mind. It can run with the avatar disconnected.

## Inside SAPE

```mermaid
flowchart TD
    I["Conversation and world reports"] --> W["Shared cognitive workspace"]
    W <--> M["Memory and identity"]
    W <--> A["Emotion and goals"]
    M --> R["Attention and review"]
    A --> R
    R --> V["Companion · Observer · Research"]
    V --> B["Body preview and cues"]
    B -.-> F["Future voice and movement"]
```

*Conceptual map of the system.* The workspace connects records across modules. Companion displays body cues even when the avatar is offline. SAPE Brain visualizes those connections. Lights represent logged software events, and the capacity charts count retained records.

| System | What to look for |
|:---|:---|
| Memory and Selfhood | A remembered moment, its source and how it relates to an ongoing goal or a developing preference. |
| Emotion and personality | How two situations can produce different simulated reactions, and how the resting level changes over time. |
| Attention and agency | Why a question resurfaced, why a writing project paused, and whether a planned step actually happened. |
| World awareness and metacognition | Where a claim came from, what conflicts with it and which conclusions need another check. |
| Learning research | Whether measured outcomes can support a tentative preference. This experiment runs separately from conversation. |

## SAPE in action

### Follow one correction

A fictional visitor asks Ava to remember that a garden kite is ready. A setback and two corrections follow. Compare the saved note in **Chat**, the interpretation in **Life story** and the recorded event in **Brain**. A second fictional profile supplies the orchard, town and ethical examples.

**18 individual screenshots · 2 January 2027 · SAPE build `90a25d0`**

Both profiles used scripted replies. The model name in Chat identifies the configuration. No live model generated these examples. Select any image to open its full-size PNG.

**Companion** · [Chat](assets/readme/chat.png) · [Bond](assets/readme/bond.png) · [Body](assets/readme/body.png)

**Observer** · [Overview](assets/readme/overview.png) · [State](assets/readme/state.png) · [Emotions](assets/readme/emotions.png) · [Thoughts](assets/readme/thoughts.png) · [Agency](assets/readme/agency.png) · [Dreams](assets/readme/dreams.png) · [World](assets/readme/world.png) · [Philosophy](assets/readme/philosophy.png) · [Morals](assets/readme/morals.png) · [Personality](assets/readme/personality.png) · [Life story](assets/readme/life-story.png) · [Reports](assets/readme/reports.png)

**Research** · [Brain](assets/readme/brain.png) · [Review](assets/readme/review.png) · [Development](assets/readme/development.png)

### Companion

#### Chat

[![Companion · Chat view in SAPE](assets/readme/chat.png)](assets/readme/chat.png)

The kite note is saved for later. The garden suggestion has an expiry date. The visitor can forget either entry.

*Garden kite · Fictional profile · 2 January 2027 · `90a25d0`*

<details>
<summary><strong>Bond</strong> · Open screenshot</summary>

#### Bond

[![Companion · Bond view in SAPE](assets/readme/bond.png)](assets/readme/bond.png)

Five exchanges contribute to simulated trust, attachment and familiarity. The visitor can inspect and exclude a signal.

*Garden kite · Fictional profile · 2 January 2027 · `90a25d0`*

</details>

#### Body

[![Companion · Body view in SAPE](assets/readme/body.png)](assets/readme/body.png)

Ava_02 is a MetaHuman Creator still. The panel shows calculated motion targets with no avatar connected. Facial animation remains unverified.

*Garden kite · Fictional profile · 2 January 2027 · `90a25d0`*

### Observer

#### Overview

[![Observer · Overview view in SAPE](assets/readme/overview.png)](assets/readme/overview.png)

The current focus is clarification. The next writing step belongs to “Two views of one kite.” The history shows which work has already happened.

*Garden kite · Fictional profile · 2 January 2027 · `90a25d0`*

<details>
<summary><strong>State</strong> · Open screenshot</summary>

#### State

[![Observer · State view in SAPE](assets/readme/state.png)](assets/readme/state.png)

A simulated blend of connection and calm suggests a warmer, steadier reply. The bars separate emotions, needs and motivations.

*Garden kite · Fictional profile · 2 January 2027 · `90a25d0`*

</details>

#### Emotions

[![Observer · Emotions view in SAPE](assets/readme/emotions.png)](assets/readme/emotions.png)

The resting level for simulated awe moves from 21 to 23. Its current value is 27. The chart preserves the changes recorded at the time.

*Garden kite · Fictional profile · 2 January 2027 · `90a25d0`*

<details>
<summary><strong>Thoughts</strong> · Open screenshot</summary>

#### Thoughts

[![Observer · Thoughts view in SAPE](assets/readme/thoughts.png)](assets/readme/thoughts.png)

Which account of the kite is best supported? An open question links the initial report to feedback from a local writing task.

*Garden kite · Fictional profile · 2 January 2027 · `90a25d0`*

</details>

<details>
<summary><strong>Agency</strong> · Open screenshot</summary>

#### Agency

[![Observer · Agency view in SAPE](assets/readme/agency.png)](assets/readme/agency.png)

The writing project has a chosen intention, a draft and a planned next step. A scheduled session is still only a plan.

*Garden kite · Fictional profile · 2 January 2027 · `90a25d0`*

</details>

<details>
<summary><strong>Dreams</strong> · Open screenshot</summary>

#### Dreams

[![Observer · Dreams view in SAPE](assets/readme/dreams.png)](assets/readme/dreams.png)

A fictional council of trees draws on an orchard memory and a reading about a forest. The archive labels the scene as imagination.

*Orchard · Fictional profile · 2 January 2027 · `90a25d0`*

</details>

<details>
<summary><strong>World</strong> · Open screenshot</summary>

#### World

[![Observer · World view in SAPE](assets/readme/world.png)](assets/readme/world.png)

A fictional town is weighing forest protection against housing. The source report, Ava’s provisional opinion and a counterargument remain separate.

*Orchard · Fictional profile · 2 January 2027 · `90a25d0`*

</details>

<details>
<summary><strong>Philosophy</strong> · Open screenshot</summary>

#### Philosophy

[![Observer · Philosophy view in SAPE](assets/readme/philosophy.png)](assets/readme/philosophy.png)

“Who am I?” has a tentative answer grounded in one writing sample. The other seven questions remain open.

*Orchard · Fictional profile · 2 January 2027 · `90a25d0`*

</details>

<details>
<summary><strong>Morals</strong> · Open screenshot</summary>

#### Morals

[![Observer · Morals view in SAPE](assets/readme/morals.png)](assets/readme/morals.png)

A fictional hiring dilemma weighs a friend’s privacy against fairness to an applicant. The record includes an alternative and a reason to reconsider.

*Orchard · Fictional profile · 2 January 2027 · `90a25d0`*

</details>

<details>
<summary><strong>Personality</strong> · Open screenshot</summary>

#### Personality

[![Observer · Personality view in SAPE](assets/readme/personality.png)](assets/readme/personality.png)

Five observations suggest a leaning toward imagination. This short record cannot establish a lasting trait.

*Garden kite · Fictional profile · 2 January 2027 · `90a25d0`*

</details>

#### Life story

[![Observer · Life story view in SAPE](assets/readme/life-story.png)](assets/readme/life-story.png)

Compare the original kite note with the later interpretation. The suggestion to check the wind was scripted for this demonstration.

*Garden kite · Fictional profile · 2 January 2027 · `90a25d0`*

<details>
<summary><strong>Reports</strong> · Open screenshot</summary>

#### Reports

[![Observer · Reports view in SAPE](assets/readme/reports.png)](assets/readme/reports.png)

This daily report includes a reading, a memory and a reflection. It records zero completed projects and identifies the missing comparison period.

*Orchard · Fictional profile · 2 January 2027 · `90a25d0`*

</details>

### Research

#### SAPE Brain

[![Research · Brain view in SAPE](assets/readme/brain.png)](assets/readme/brain.png)

Follow event 10 through Bond, Memory and Emotion. Integrated Selfhood still has insufficient evidence for a broader conclusion.

*Garden kite · Fictional profile · 2 January 2027 · `90a25d0`*

<details>
<summary><strong>Review</strong> · Open screenshot</summary>

#### Review

[![Research · Review view in SAPE](assets/readme/review.png)](assets/readme/review.png)

Two visitors liked a garden. A scripted self-review challenges the leap from those two comments to support across the entire village.

*Orchard · Fictional profile · 2 January 2027 · `90a25d0`*

</details>

<details>
<summary><strong>Development</strong> · Open screenshot</summary>

#### Development

[![Research · Development view in SAPE](assets/readme/development.png)](assets/readme/development.png)

Twelve criteria compare retained observations across two daily windows. Missing evidence is visible. The counts cannot establish sentience.

*Garden kite · Fictional profile · 2 January 2027 · `90a25d0`*

</details>

[Explore the full repository guide →](GUIDE.md)

### Experiential learning research

Two displays agree that six items are in stock. They might be independent, or both might repeat the same error. We recorded a forecast, then checked the stock against an independent reconstruction of additions and removals.

Across four fictional histories, the comparison favored separate feeds when they were more reliable and shared feeds when the results reversed. It withheld a preference when results were tied or evidence was sparse. We supplied the comparison procedure without telling it which feed should win.

**The limit matters.** All 16 decisions deferred. Fourteen outcomes passed verification and two inconsistent counts were quarantined. A later study tested reliance on new readings, including a case where trusting the report was wrong. [Inspect the four histories and their measurements](https://github.com/SkelleEspe/SAPE-Development/blob/main/AGI_RESEARCH.md)

## Research status

| Area | Evidence through 2 January 2027 |
|:---|:---|
| Software regression checks | 285 isolated tests passed. These check implementation behavior. |
| Cognitive coordination | Scripted checks improved from 1/4 to 4/4 across four matched pairs. |
| Source integrity | 6/8 → 8/8 checks passed, including correction, expiry and forgetting. |
| Memory retrieval | Relevant results rose from 3/8 to 8/8. Misleading inclusions fell from 8/8 to 0/8. Retrieval latency remains unresolved. |
| Observation independence | 1,000 reads left a frozen state unchanged. Simulated schedules matched across viewing conditions. Sustained live concurrency needs testing. |
| Verified outcomes | 4/4 expected preference patterns appeared in an offline prototype. No integration into live conversation. |
| Transfer | An early test supplied the lesson. In the corrected baseline, retrieval failed on 16/16 unfamiliar probes. No supported decision followed, so downstream reasoning remains unassessed. |
| Long-term autonomy | Continuous, self-directed learning across unfamiliar tasks remains unverified. |

### From experience to intelligence

```mermaid
flowchart TD
    A["Experience"] --> B["Retained source evidence"]
    B --> C["Independent outcome check"]
    C --> D["Tentative preference"]
    D -.-> E["Unfamiliar situation"]
    E -.-> F["Evaluate the choice"]
    F -.-> D
```

*Solid arrows show the narrow offline pilot. Dotted arrows show the proposed transfer study.* An independent evaluator must prepare unseen cases. The study will compare baseline retrieval, the experience-based candidate and that same candidate with its learned influence switched off. The study is paused. No valid held-out results are available.

## Research roadmap

| Stage | Position |
|:---|:---|
| 01 · Foundation | Persistent identity, source-linked memories and simulated personality are implemented. |
| 02 · Cognitive integration | Shared attention and evidence routes passed bounded tests. |
| 03 · Independent runtime | Controlled tests separated observation from scheduled activity. |
| 04 · Experiential learning | In six scripted writing comparisons, one learned choice changed the prompt. Two local model drafts passed on the first attempt, leaving no comparison of writing quality. |
| 05 · Generalization | External evaluation paused. An exploratory run lacked the experience histories needed to test transfer. |
| 06 · Adaptive autonomy | Future work will test whether verified learning can improve sustained goals under human control. |
| 07 · Artificial individuality | Long-term work connects cognitive development with a body, a voice and daily life. |

[Explore the five development phases](https://github.com/SkelleEspe/SAPE-Development/blob/main/ROADMAP.md)

## SAPE Care

Could a person spending weeks in hospital choose a familiar conversational presence on a tablet or phone? SAPE Care explores optional conversation, shared activities and continuity with a human or animal avatar.

[![Concept artwork of a tablet with a human companion and a phone with an animal companion](https://raw.githubusercontent.com/SkelleEspe/SAPE-Development/main/assets/care-hero.png)](https://github.com/SkelleEspe/SAPE-Development/blob/main/care/README.md)

*Concept artwork only.* The idea is to complement human contact. People should be able to decline, pause or withdraw. SAPE Care is neither deployed nor clinically validated. It cannot provide diagnosis, treatment, clinical monitoring or emergency support.

[Visit the concept gallery, avatar options and 16 fictional cases →](https://github.com/SkelleEspe/SAPE-Development/blob/main/care/README.md)

## Research ethics and accountability

- **Human control.** Require permission for consequential actions and preserve pause, stop and withdrawal.
- **Privacy.** Keep personal histories out of demonstrations. Withdraw conclusions that lose essential support after deletion.
- **Reproducibility.** Freeze criteria before testing, use matched controls and report failures alongside successes.
- **Responsible ambition.** Increase oversight as capabilities grow. Keep simulated behavior distinct from evidence of subjective experience.

## Follow the development

[AGI research status](https://github.com/SkelleEspe/SAPE-Development/blob/main/AGI_RESEARCH.md) · [Development log](https://github.com/SkelleEspe/SAPE-Development/blob/main/CHANGELOG.md) · [Roadmap](https://github.com/SkelleEspe/SAPE-Development/blob/main/ROADMAP.md) · [SAPE Care](https://github.com/SkelleEspe/SAPE-Development/blob/main/care/README.md) · [Back to top](#project-singularity)

The public showcase documents experiments, interfaces and open questions. It distributes no software or public trials.
