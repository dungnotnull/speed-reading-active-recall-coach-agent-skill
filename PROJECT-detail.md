# PROJECT-detail.md — Speed Reading & Active Recall Coach

## Executive Summary
`speed-reading-active-recall-coach` is a harness skill in the **Career, Learning & Skills** cluster (idea #197). Builds an evidence-based reading-efficiency and retention program combining realistic speed gains with active-recall and spaced-repetition. It executes a research-first, framework-grounded workflow that ends in a multi-dimensional score and a prioritized, effort/impact-ranked improvement roadmap.

> **Note:** Recommendations are evidence-based decision-support; validate against your specific context before acting.

## Problem Statement
Popular speed-reading claims are largely debunked, yet readers still want faster comprehension and durable retention. This skill builds a realistic program improving reading efficiency and, more importantly, retention via active recall and spaced repetition, scored against cognitive-science evidence.

## Target Users & Use Cases
- Practitioners, learners and small teams who need an expert-grade, evidence-based analysis without hiring a specialist.
- Trigger examples:
  - "Can I read 1000 wpm with comprehension?" → the skill runs its full harness and returns a scored deliverable.
  - "I forget what I study" → the skill runs its full harness and returns a scored deliverable.
  - "Reading research papers efficiently" → the skill runs its full harness and returns a scored deliverable.
  - "30 min/day to study" → the skill runs its full harness and returns a scored deliverable.
  - "How do I know it's working?" → the skill runs its full harness and returns a scored deliverable.

## Harness Architecture
```
User input
   │
   ▼
[Stage 1 Intake]  sub-reader-intake
   │
   ▼
[Stage 2 Research]  SECOND-KNOWLEDGE-BRAIN.md + WebSearch/WebFetch
   │
   ▼
[Stage 3 Gate]  requirement validation
   │
   ▼
[Stage 4 Scoring]  sub-efficiency-diagnostic  → score vs frameworks
   │
   ▼
[Stage 5 Challenge]  devil's-advocate review
   │
   ▼
[Stage 6 Synthesis]  sub-recall-system  → scored report + roadmap
```

## Full Sub-Skill Catalog
### `sub-reader-intake`
- **Purpose:** Capture current reading speed, comprehension goals, material type, available time and retention targets.
- **Inputs:** structured fields from prior stages / user.
- **Outputs:** structured record consumed by the next stage.
- **Tools:** Read, WebSearch/WebFetch (as needed).
- **Quality gate:** outputs are complete, evidence-linked, and assumptions are explicit.
### `sub-efficiency-diagnostic`
- **Purpose:** Diagnose realistic speed gains (skimming/previewing) vs comprehension trade-offs and debunk myths.
- **Inputs:** structured fields from prior stages / user.
- **Outputs:** structured record consumed by the next stage.
- **Tools:** Read, WebSearch/WebFetch (as needed).
- **Quality gate:** outputs are complete, evidence-linked, and assumptions are explicit.
### `sub-recall-system`
- **Purpose:** Design active-recall + spaced-repetition workflow (question generation, review schedule).
- **Inputs:** structured fields from prior stages / user.
- **Outputs:** structured record consumed by the next stage.
- **Tools:** Read, WebSearch/WebFetch (as needed).
- **Quality gate:** outputs are complete, evidence-linked, and assumptions are explicit.
### `sub-comprehension-scoring`
- **Purpose:** Score retention/comprehension via self-test performance against targets.
- **Inputs:** structured fields from prior stages / user.
- **Outputs:** structured record consumed by the next stage.
- **Tools:** Read, WebSearch/WebFetch (as needed).
- **Quality gate:** outputs are complete, evidence-linked, and assumptions are explicit.
### `sub-learning-roadmap`
- **Purpose:** Sequence techniques and review cadence with measurable checkpoints.
- **Inputs:** structured fields from prior stages / user.
- **Outputs:** structured record consumed by the next stage.
- **Tools:** Read, WebSearch/WebFetch (as needed).
- **Quality gate:** outputs are complete, evidence-linked, and assumptions are explicit.

## Evaluation Frameworks
1. **Retrieval practice / testing effect (Roediger)** — Robust finding that active recall beats rereading for long-term retention.
2. **Spaced repetition (Ebbinghaus / SuperMemo / Anki)** — Scheduling reviews at expanding intervals to defeat the forgetting curve.
3. **Cognitive load theory (Sweller)** — Managing working-memory load to optimize comprehension and transfer.
4. **Reading-efficiency evidence (RSVP/subvocalization limits)** — Realistic ceilings on reading speed and trade-offs with comprehension.
5. **Feynman technique / elaborative interrogation** — Encoding strategies that deepen understanding and self-explanation.

## Scoring Dimensions
- Reading efficiency (realistic)
- Comprehension accuracy
- Retention durability
- Recall-system adherence
- Material-fit strategy
- Myth-resistance

Each dimension is scored 0–100 (or 1–5) with an explicit rationale and at least one cited source or stated assumption. The composite score is a transparent weighted aggregate; weights are disclosed.

## Skill File Format Specification
- Frontmatter: `name` (= `speed-reading-active-recall-coach`), `description` (one line).
- Required sections: Role & Persona, Workflow (Harness Flow), Sub-skills Available, Tools, Output Format, Quality Gates.

## E2E Execution Flow
1. Parse request; classify the task and detect missing inputs (ask targeted questions).
2. Run intake sub-skill → structured profile.
3. Sync evidence from the knowledge brain; refresh via WebSearch/WebFetch when available; otherwise signal degraded mode.
4. Run the validation gate — **halt and route out** on red flags.
5. Score against frameworks; record evidence per dimension.
6. Devil's-advocate pass: challenge weakest assumptions, seek disconfirming evidence.
7. Synthesize the deliverable: scored report + prioritized roadmap (effort × impact).
8. Run quality gates; only then present output.

## SECOND-KNOWLEDGE-BRAIN Integration
- Sources: ArXiv (cs.CY, q-bio.NC) + the authoritative domain sources listed in `CLAUDE.md`.
- Crawl config and append format are defined in `tools/knowledge_updater.py` and `SECOND-KNOWLEDGE-BRAIN.md`.

## Supporting Tools Spec — `knowledge_updater.py`
- **Inputs:** crawl query list (below), source URLs, last-run timestamp.
- **Outputs:** appended, de-duplicated, date-stamped entries in `SECOND-KNOWLEDGE-BRAIN.md`.
- **Schedule:** weekly cron.
- **Crawl queries:** `retrieval practice meta-analysis 2026`, `speed reading comprehension trade-off evidence`, `spaced repetition optimal scheduling`, `active recall vs rereading study`

## Quality Gates (must all pass before output)
- Every scored dimension cites a source or states an assumption.
- The applicable safety/compliance gate has passed.
- The devil's-advocate review has been performed and its objections addressed.
- The roadmap items are prioritized by effort × impact and are actionable.
- Evidence hierarchy respected (systematic review > meta-analysis > RCT/standard > expert opinion > blog).

## Test Scenarios
1. **Speed claim check** — *User:* "Can I read 1000 wpm with comprehension?" → *Skill:* Debunks myth with evidence, sets realistic efficiency goal. (**Gate:** Claims corrected with cited evidence.)
2. **Exam retention** — *User:* "I forget what I study" → *Skill:* Builds active-recall + spaced-repetition system. (**Gate:** Retrieval cadence specified.)
3. **Dense technical text** — *User:* "Reading research papers efficiently" → *Skill:* Applies preview/skim + targeted deep-read + recall. (**Gate:** Strategy matched to material type.)
4. **Limited time** — *User:* "30 min/day to study" → *Skill:* Optimizes review scheduling for the constraint. (**Gate:** Plan respects time budget.)
5. **Progress tracking** — *User:* "How do I know it's working?" → *Skill:* Defines self-test metrics and checkpoints. (**Gate:** Measurable comprehension targets set.)

## Key Design Decisions
1. Research-first: no scored claim without a citation or explicit assumption.
2. Framework-grounded: scoring uses only the named world-renowned frameworks above.
3. Composable sub-skills (≥3) with explicit gates between stages.
4. Self-improving knowledge brain via the crawl pipeline.
5. Graceful degradation when WebSearch/WebFetch are unavailable.
