# CLAUDE.md — Speed Reading & Active Recall Coach

**Skill name:** `speed-reading-active-recall-coach`
**Source idea:** #197 (ideas.md)
**Cluster:** Career, Learning & Skills (`career-education`)
**Tagline:** Builds an evidence-based reading-efficiency and retention program combining realistic speed gains with active-recall and spaced-repetition.
**Current phase:** Phase 4 — Testing & Validation (initial build complete)

## Problem This Skill Solves
Popular speed-reading claims are largely debunked, yet readers still want faster comprehension and durable retention. This skill builds a realistic program improving reading efficiency and, more importantly, retention via active recall and spaced repetition, scored against cognitive-science evidence.

## Harness Flow Summary
1. **Intake** → `sub-reader-intake` gathers structured inputs.
2. **Research / evidence sync** → consult `SECOND-KNOWLEDGE-BRAIN.md`; refresh via WebSearch/WebFetch when available.
3. **Gate** → requirement validation runs before analysis.
4. **Analysis / scoring** → `sub-efficiency-diagnostic` scores against the named frameworks.
5. **Challenge** → devil's-advocate review stress-tests assumptions and evidence.
6. **Synthesize** → `sub-recall-system` produces the scored deliverable + prioritized roadmap.

**Quality gate:** the devil's-advocate review (`sub` quality step) MUST pass before output; every scored claim must trace to a cited source or stated assumption.

## Sub-skills
- `skills/sub-reader-intake.md` — Capture current reading speed, comprehension goals, material type, available time and retention targets.
- `skills/sub-efficiency-diagnostic.md` — Diagnose realistic speed gains (skimming/previewing) vs comprehension trade-offs and debunk myths.
- `skills/sub-recall-system.md` — Design active-recall + spaced-repetition workflow (question generation, review schedule).
- `skills/sub-comprehension-scoring.md` — Score retention/comprehension via self-test performance against targets.
- `skills/sub-learning-roadmap.md` — Sequence techniques and review cadence with measurable checkpoints.

## Evaluation Frameworks (world-renowned, citable)
- **Retrieval practice / testing effect (Roediger)** — Robust finding that active recall beats rereading for long-term retention.
- **Spaced repetition (Ebbinghaus / SuperMemo / Anki)** — Scheduling reviews at expanding intervals to defeat the forgetting curve.
- **Cognitive load theory (Sweller)** — Managing working-memory load to optimize comprehension and transfer.
- **Reading-efficiency evidence (RSVP/subvocalization limits)** — Realistic ceilings on reading speed and trade-offs with comprehension.
- **Feynman technique / elaborative interrogation** — Encoding strategies that deepen understanding and self-explanation.

## Tools Required
- `WebSearch`, `WebFetch` — live evidence and trend updates (graceful degradation to the knowledge brain when unavailable).
- `Read`, `Write` — load the knowledge brain; emit the deliverable.
- `Bash` — run `tools/knowledge_updater.py` (crawl4ai pipeline).

## Knowledge Sources
- **ArXiv / academic categories:** cs.CY, q-bio.NC
- [PubMed / cognitive psychology journals](https://pubmed.ncbi.nlm.nih.gov/) — Retrieval-practice and memory research.
- [Learning Scientists](https://www.learningscientists.org/) — Evidence-based study strategies.
- [Psychological Science](https://journals.sagepub.com/home/pss) — Peer-reviewed memory and reading studies.
- [Anki / SuperMemo documentation](https://docs.ankiweb.net/) — Spaced-repetition implementation.
- [Dunlosky et al. learning-techniques review](https://journals.sagepub.com/doi/10.1177/1529100612453266) — Authoritative ranking of study techniques.

## Supporting Tools
- `tools/knowledge_updater.py` — crawl4ai + WebSearch pipeline that grows `SECOND-KNOWLEDGE-BRAIN.md` (recommended weekly cron).

## Active Development Tasks
- [x] Scaffold all required deliverables
- [x] Define frameworks, sub-skills and scoring dimensions
- [x] Author knowledge brain v1 and crawl pipeline
- [ ] Expand knowledge brain via first scheduled crawl
- [ ] Add adversarial/edge-case test scenarios beyond the initial 5

## Related Root Docs
- `PROJECT-detail.md` — full technical spec
- `PROJECT-DEVELOPMENT-PHASE-TRACKING.md` — phase roadmap
- `SECOND-KNOWLEDGE-BRAIN.md` — living domain knowledge base
