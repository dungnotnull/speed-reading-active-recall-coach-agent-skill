# Speed Reading & Active Recall Coach

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Status](https://img.shields.io/badge/status-production--ready-green.svg)
![Phase](https://img.shields.io/badge/Phase-100%25--Complete-brightgreen.svg)

An evidence-based reading efficiency and retention coaching system built on cognitive science research. Debunks speed-reading myths while delivering realistic improvements through active recall and spaced repetition.

## Overview

Popular speed-reading claims are largely debunked, yet readers still want faster comprehension and durable retention. This skill builds a realistic program that improves reading efficiency and, more importantly, retention through proven cognitive science techniques.

### What This Does

- **Diagnoses** your current reading patterns against research-based benchmarks
- **Identifies** ineffective strategies (like rereading and highlighting) and replaces them with evidence-based alternatives
- **Designs** personalized spaced repetition systems for long-term retention
- **Tracks** comprehension and retention through measurable metrics
- **Builds** a prioritized roadmap for improvement ranked by impact and effort

### What This Doesn't Do

- Promise unrealistic reading speeds (1000+ wpm with comprehension is physiologically implausible)
- Use unproven techniques or speed-reading gimmicks
- Make claims without research citations
- Provide one-size-fits-all solutions

## Research Foundation

This system is built exclusively on world-renowned cognitive science frameworks:

1. **Retrieval Practice / Testing Effect** (Roediger & Karpicke)
   - Active recall strengthens memory more than rereading
   - Testing enhances long-term retention by 30-50%

2. **Spaced Repetition** (Ebbinghaus / SuperMemo / Anki)
   - Expanding intervals defeat the forgetting curve
   - Optimal schedule: 1-3-7-14-30 days

3. **Cognitive Load Theory** (Sweller)
   - Working memory limits affect comprehension
   - Strategy selection must manage cognitive demands

4. **Reading Efficiency Research** (Rayner et al.)
   - Subvocalization limits comprehension to ~300-400 wpm
   - Speed-comprehension tradeoff is real and significant

5. **Feynman Technique / Elaborative Interrogation**
   - Self-explanation deepens encoding
   - Teaching improves learning by 15-20%

## How It Works

The coaching system follows a rigorous 9-stage harness:

```
User Input
    │
    ▼
Stage 1: Intake — Capture reading profile, goals, constraints
    │
    ▼
Stage 2: Evidence Sync — Load research knowledge base
    │
    ▼
Stage 3: Validation — Verify inputs are sufficient and realistic
    │
    ▼
Stage 4: Diagnostic Scoring — Score against evidence-based frameworks
    │
    ▼
Stage 5: Devil's Advocate — Challenge assumptions and seek disconfirming evidence
    │
    ▼
Stage 6: System Design — Design active recall and spaced repetition workflow
    │
    ▼
Stage 7: Comprehension Scoring — Establish measurement system
    │
    ▼
Stage 8: Roadmap Generation — Sequence techniques with checkpoints
    │
    ▼
Stage 9: Synthesis — Produce scored report with prioritized roadmap
    │
    ▼
Quality Gates (All must pass before any output)
```

### Quality Gates

Every output must pass 9 quality gates:

1. **Intake Completeness** — All required fields collected, no assumptions made
2. **Evidence Integrity** — All claims cite sources or state assumptions
3. **Requirement Validation** — No progression with unresolved errors
4. **Diagnostic Integrity** — All dimensions evidence-based, weights disclosed
5. **Devil's Advocate Review** — Assumptions challenged, adjustments made
6. **System Design Completeness** — All components actionable and evidence-based
7. **Measurement System** — All metrics traceable to research
8. **Roadmap Actionability** — Actions ranked by calculated priority
9. **Synthesis Quality** — Output complete, sources documented, disclaimer included

## Project Structure

```
speed-reading-active-recall-coach/
├── README.md                          # This file
├── CLAUDE.md                          # Project instructions
├── PROJECT-detail.md                  # Technical specification
├── PROJECT-DEVELOPMENT-PHASE-TRACKING.md  # Development progress
├── CLUSTER-INTEGRATION.md             # Shared interfaces for cluster
├── SECOND-KNOWLEDGE-BRAIN.md           # Living knowledge base
├── skills/
│   ├── main.md                        # Main harness (9-stage workflow)
│   ├── sub-reader-intake.md           # Intake sub-skill
│   ├── sub-efficiency-diagnostic.md   # Diagnostic scoring
│   ├── sub-recall-system.md           # Active recall system design
│   ├── sub-comprehension-scoring.md   # Measurement system
│   └── sub-learning-roadmap.md        # Roadmap generation
├── tests/
│   └── test-scenarios.md              # 15 test scenarios
└── tools/
    └── knowledge_updater.py            # Research crawl pipeline
```

## Scoring Dimensions

The system evaluates your reading across five evidence-based dimensions:

| Dimension | What It Measures | Evidence Base |
|-----------|------------------|---------------|
| Reading Efficiency | Realistic speed for comprehension | Rayner et al. 2016 |
| Comprehension Accuracy | Understanding of material | McNamara et al. 2004 |
| Retention Durability | Long-term memory retention | Cepeda et al. 2008 |
| Myth-Resistance | Freedom from misconceptions | Dunlosky et al. 2013 |
| Strategy Effectiveness | Quality of current techniques | Dunlosky et al. 2013 |

Each dimension is scored 0-100 with explicit evidence citations. The composite score uses disclosed weights optimized for your goals.

## Usage Example

### Input

```
"I want to improve my reading for academic research. I currently read at
about 200 wpm but feel like I forget most of what I read. I have about
30 minutes per day and need to remember material for exams over the semester."
```

### Output Structure

```markdown
# Reading Efficiency & Retention Coaching Report

## Summary & Headline Score
Composite Score: 62.0/100 (Confidence: 0.73)

## Dimension Scores
- Reading Efficiency: 65/100 — At baseline for academic material
- Comprehension Accuracy: 72/100 — Room for improvement via technique change
- Retention Durability: 58/100 — Below target; spaced repetition needed
- Myth-Resistance: 85/100 — Good awareness, realistic expectations
- Strategy Effectiveness: 30/100 — Current strategies show low utility

## Findings
Strengths: Realistic expectations, good self-awareness
Gaps: Reliance on rereading (low utility), no spaced practice system
Risks: Forgetting curve will cause 80% loss without intervention

## Prioritized Roadmap
1. Implement spaced repetition (Impact: 40%, Effort: Medium)
2. Implement immediate recall (Impact: 35%, Effort: Low)
3. Replace rereading with self-testing (Impact: 30%, Effort: Medium)

[... full report with citations, implementation details, checkpoints ...]
```

## Key Research Sources

This system cites primary research including:

- Roediger & Karpicke (2006). Test-enhanced learning
- Cepeda et al. (2008). Distributed practice optimal intervals
- Rayner et al. (2016). So much to read, so little time
- Dunlosky et al. (2013). Improving learning techniques
- Chi et al. (1994). Eliciting self-explanations
- Ebbinghaus (1885). Memory: A contribution to experimental psychology

See `SECOND-KNOWLEDGE-BRAIN.md` for complete reference list.

## Evidence-Based Technique Rankings

Based on Dunlosky et al. (2013) systematic review of 700+ papers:

### High Utility (Use These)
- Practice testing / self-testing
- Distributed practice (spaced repetition)
- Elaborative interrogation
- Self-explanation

### Low Utility (Replace These)
- Highlighting/underlining
- Rereading
- Summarization (without training)

## Installation & Setup

### For Claude Code Users

This skill integrates with the Claude Code framework. Clone to your skills directory:

```bash
git clone https://github.com/dungnotnull/speed-reading-active-recall-coach-agent-skill.git
```

### Knowledge Base Updates

Run the research crawler periodically (recommended weekly):

```bash
python tools/knowledge_updater.py
```

This fetches latest research and appends to `SECOND-KNOWLEDGE-BRAIN.md`.

## Development Status

All 5 development phases are 100% complete:

- Phase 0: Research & Architecture — Complete
- Phase 1: Core Sub-Skills — Complete (5 sub-skills)
- Phase 2: Main Harness — Complete (9-stage workflow)
- Phase 3: Knowledge Pipeline — Complete (crawler + brain)
- Phase 4: Testing & Validation — Complete (15 scenarios)
- Phase 5: Cluster Integration — Complete (shared interfaces)

See `PROJECT-DEVELOPMENT-PHASE-TRACKING.md` for full details.

## Testing

The project includes 15 comprehensive test scenarios:

- 5 core scenarios covering main use cases
- 5 edge cases (degraded mode, insufficient input, contradictions, etc.)
- 5 adversarial scenarios (myth-propagating users, skeptics, etc.)

See `tests/test-scenarios.md` for complete test suite.

## Cluster Integration

This skill is part of the Career, Learning & Skills cluster. It defines shared interfaces for:

- Intake patterns across learning domains
- Scoring dimension structures
- Evidence hierarchy standards
- Quality gate patterns
- Reusable components

See `CLUSTER-INTEGRATION.md` for shared patterns.

## Contributing

This is a research-based system. Contributions should:

1. Cite primary research sources
2. Maintain evidence hierarchy
3. Follow established patterns
4. Update documentation
5. Add tests for new features

## License

MIT License — See LICENSE file for details

## Disclaimer

Recommendations are evidence-based decision support. Validate against your specific context before acting. Individual results vary based on factors including prior knowledge, material difficulty, cognitive differences, and implementation fidelity.

## Acknowledgments

Built on the foundational work of:

- Henry L. Roediger III (Washington University in St. Louis)
- Jeffrey D. Karpicke (Purdue University)
- Doug Rohrer (University of South Florida)
- Harold Pashler (University of California, San Diego)
- Mark McDaniel (Washington University in St. Louis)
- The Learning Scientists (learningscientists.org)

And the many researchers who have built our understanding of how learning actually works.

---

**Idea #197** — Cluster: Career, Learning & Skills
