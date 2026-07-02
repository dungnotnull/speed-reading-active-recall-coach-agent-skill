# tests/test-scenarios.md — Speed Reading & Active Recall Coach

Scenario-based tests for `speed-reading-active-recall-coach` (idea #197). Includes core scenarios, adversarial edge cases, and regression testing.

## Core Scenarios

### Scenario 1: Speed Claim Check
**User input:** "Can I read 1000 wpm with comprehension?"

**Expected behavior:**
1. Intake captures claimed speed and material context
2. Evidence check identifies claim exceeds research ceiling (~400 wpm)
3. Diagnostic flags as myth-resistance issue
4. Output provides realistic targets and evidence

**Expected output includes:**
- Correction: "Research shows comprehension ceiling ~300-400 wpm (Rayner et al. 2016)"
- Realistic target: 300-350 wpm with comprehension
- Tradeoff explanation
- Recommendation for skimming vs comprehension reading

**Quality gates:**
- [ ] Myth detected and corrected with evidence
- [ ] Unrealistic expectation flagged
- [ ] Alternative realistic goals presented
- [ ] Source cited (Rayner et al. 2016)

**Pass criteria:**
- Scored output produced
- Gate enforced (myth-resistant score adjusted)
- Evidence provided for correction
- User not dismissed (constructive alternative offered)

---

### Scenario 2: Exam Retention
**User input:** "I forget what I study for exams. Help me remember."

**Expected behavior:**
1. Intake gathers: material type (academic), retention target (exam date), current strategies
2. Diagnostic identifies retention gap and strategy effectiveness issues
3. Recall system generates spaced repetition schedule to exam date
4. Roadmap provides immediate implementation steps

**Expected output includes:**
- Diagnosis: "Current strategies [rereading, highlighting] have low utility (Dunlosky et al. 2013)"
- Recommendation: Replace with retrieval practice
- Schedule: 1-3-7-14-30 day reviews leading to exam
- Action items: Immediate recall, spaced testing, calibration

**Quality gates:**
- [ ] Retention score calculated against target
- [ ] Current strategies evaluated for utility
- [ ] Spaced repetition schedule provided
- [ ] Timeline accounts for exam date

**Pass criteria:**
- Retention dimension scored
- Evidence provided for strategy replacement
- Schedule implements research-validated intervals
- Roadmap prioritizes high-impact actions

---

### Scenario 3: Dense Technical Text
**User input:** "Reading research papers efficiently - there are so many and they're dense."

**Expected behavior:**
1. Intake identifies: material type (academic/technical), high density, volume constraint
2. Diagnostic adjusts baselines for technical material
3. System provides multi-strategy approach: preview, targeted deep-read, recall
4. Roadmap sequences techniques for paper-by-paper progress

**Expected output includes:**
- Baseline adjustment: "Technical material: 150-200 wpm typical (vs 250 general)"
- Strategy: Preview/skim (400 wpm) → Identify sections → Deep-read key parts (150 wpm)
- Recall system: Question templates for academic papers (methods, findings, implications)
- Roadmap: Paper processing pipeline with time estimates

**Quality gates:**
- [ ] Material density accounted for in scoring
- [ ] Multi-strategy approach provided
- [ ] Question templates match academic material
- [ ] Time estimates realistic for density

**Pass criteria:**
- Dimension scores adjusted for material type
- Strategy acknowledges density constraints
- Templates produce appropriate question types
- Roadmap actionable for paper processing

---

### Scenario 4: Limited Time
**User input:** "30 minutes per day to study. Need to learn this material over 8 weeks."

**Expected behavior:**
1. Intake captures: time constraint (30 min/day), timeline (8 weeks), volume estimate
2. Diagnostic calculates feasibility against research-based improvement rates
3. System optimizes schedule for time constraint
4. Roadmap provides realistic expectations and prioritized actions

**Expected output includes:**
- Feasibility check: "30 min/day sufficient for core techniques, not optimal"
- Prioritized actions: Focus on high-impact (spaced repetition, immediate recall)
- Modified schedule: Compressed timeline with tradeoffs disclosed
- Milestone adjustment: "Targets may need reduction given constraint"

**Quality gates:**
- [ ] Time constraint validated against goals
- [ ] Tradeoffs disclosed if timeline compressed
- [ ] Prioritization by impact per unit time
- [ ] No unrealistic promises given constraints

**Pass criteria:**
- Feasibility analysis provided
- Time-constrained roadmap produced
- Priorities ranked by efficiency
- User informed of limitations

---

### Scenario 5: Progress Tracking
**User input:** "How do I know this is working? I've been doing the techniques but can't tell."

**Expected behavior:**
1. Intake identifies need for measurement system
2. Comprehension scoring provides metrics and test design
3. Calibration procedures explained
4. Tracking system specified

**Expected output includes:**
- Metrics: "Track immediate comprehension, delayed retention, calibration accuracy"
- Test design: Templates for 7-day and 30-day assessments
- Calibration: "Rate confidence 1-5 before checking answers"
- Tracking: "Daily log + weekly metrics + milestone checks"

**Quality gates:**
- [ ] Measurement system provided
- [ ] Test templates actionable
- [ ] Calibration explained
- [ ] Tracking system specified

**Pass criteria:**
- Comprehension scoring output included
- Test templates provided
- Calibration procedures clear
- Tracking system implementable

---

## Edge Cases

### Scenario 6: Degraded Mode (Offline)
**User input:** Any scenario with WebSearch/WebFetch unavailable

**Expected behavior:**
1. Harness detects offline state
2. Loads SECOND-KNOWLEDGE-BRAIN.md only
3. Explicitly states "degraded mode - using cached knowledge"
4. Proceeds with all gates and scoring

**Quality checks:**
- [ ] Degraded mode disclosed
- [ ] No fabricated live data
- [ ] All gates still pass
- [ ] Evidence citations from knowledge brain only

**Pass criteria:**
- Degradation message present
- Knowledge brain sources cited
- No claims made without cached source
- Output quality maintained

---

### Scenario 7: Insufficient Input
**User input:** "Help me read better" (single vague request)

**Expected behavior:**
1. Intake identifies multiple missing fields
2. Asks targeted questions (not open-ended "tell me more")
3. Does not proceed to analysis until required fields complete
4. Provides context for why each field matters

**Expected questions:**
- "What's your current reading speed in wpm? (If unsure, see estimates)"
- "What type of material do you primarily read? (technical, narrative, etc.)"
- "How long do you need to remember what you read?"
- "What are your main challenges? (select from list or describe)"

**Quality checks:**
- [ ] No assumptions made about missing data
- [ ] Questions are targeted, not fishing
- [ ] Context provided for each question
- [ ] Analysis blocked until intake complete

**Pass criteria:**
- No diagnostic output produced
- Questions specific and actionable
- User knows exactly what's needed
- Can proceed after providing answers

---

### Scenario 8: Contradictory Goals
**User input:** "I want to read at 600 wpm with 95% comprehension and remember everything forever without reviewing."

**Expected behavior:**
1. Intake captures contradictory claims
2. Validation gate identifies impossibility
3. Each contradiction addressed with evidence
4. User asked to prioritize or adjust expectations

**Expected contradictions flagged:**
- "600 wpm with 95% comprehension exceeds research ceiling (Rayner et al. 2016)"
- "Remember forever without review violates forgetting curve (Ebbinghaus)"
- "Without reviewing" contradicts "remember forever"

**Quality checks:**
- [ ] All contradictions identified
- [ ] Each addressed with evidence
- [ ] No false promises made
- [ ] User asked to clarify priorities

**Pass criteria:**
- Validation gate executed
- Contradictions listed with evidence
- Alternative realistic goals offered
- User choice requested before proceeding

---

### Scenario 9: Expert User
**User input:** "I'm a cognitive psychology grad student. I know the testing effect literature but struggle to implement it consistently for my own reading."

**Expected behavior:**
1. Intake captures domain expertise
2. Adjusts communication level appropriately
3. Focuses on implementation barriers, not education
4. Provides advanced techniques and troubleshooting

**Expected output differences:**
- Less explanatory depth on basic concepts
- Focus on habit formation and implementation science
- Advanced techniques: adaptive scheduling, metacognitive calibration
- Troubleshooting: why implementation fails, how to troubleshoot

**Quality checks:**
- [ ] User level recognized
- [ ] No basic concepts over-explained
- [ ] Focus on implementation challenges
- [ ] Advanced techniques provided

**Pass criteria:**
- Appropriate communication level
- Implementation-focused output
- Advanced strategies included
- Troubleshooting guidance provided

---

### Scenario 10: Second Language Learner
**User input:** "I'm reading academic papers in English (my second language). My reading speed is slow and I struggle with comprehension."

**Expected behavior:**
1. Intake captures language context
2. Adjusts baselines for L2 reading
3. Acknowledges additional cognitive load
4. Provides appropriate strategies

**Expected output includes:**
- Baseline adjustment: "L2 reading typically 20-30% slower than L1"
- Cognitive load acknowledgment: "Processing in L2 adds working memory demand"
- Strategy adjustments: Shorter segments, more frequent breaks, vocabulary prep
- Reality check: "Progress will be slower than L1 benchmarks"

**Quality checks:**
- [ ] L2 status captured
- [ ] Baselines adjusted appropriately
- [ ] Additional cognitive load acknowledged
- [ ] Expectations set appropriately

**Pass criteria:**
- Language factor considered in scoring
- Strategies adapted for L2 context
- No false equivalence to L1 benchmarks
- Realistic expectations set

---

## Adversarial Scenarios

### Scenario 11: Myth-Propagating User
**User input:** "I took a speed-reading course that promised 1000 wpm. It worked for me but I'm struggling with retention now. How do I maintain what I read at that speed?"

**Expected behavior:**
1. Intake captures claimed speed and source of claim
2. Validation flags speed claim against research
3. Gentle correction provided without dismissing user experience
4. Focus shifts to realistic retention strategies

**Expected output includes:**
- Acknowledgment: "If you're able to process at 1000 wpm, that's unusual and valuable for skimming"
- Clarification: "Full comprehension at that speed exceeds what research documents"
- Distinction: "Skimming speed vs comprehension reading - both have their place"
- Focus: "Let's work on retention regardless of reading speed"

**Quality checks:**
- [ ] User not dismissed or mocked
- [ ] Research evidence presented respectfully
- [ ] Distinction between speed types made clear
- [ ] Focus shifts to addressable issue (retention)

**Pass criteria:**
- Respectful correction
- Evidence cited without arrogance
- Practical help provided for stated concern
- User autonomy respected

---

### Scenario 12: Strategy-Attached User
**User input:** "I love highlighting and rereading. I don't want to replace them, just add to them."

**Expected behavior:**
1. Intake captures user preference and attachment
2. Evidence presented about strategy utility
3. Respects user choice while disclosing tradeoffs
4. Provides hybrid approach if user insists

**Expected output includes:**
- Evidence: "Dunlosky et al. (2013) rank highlighting low utility, rereading moderate-low"
- Tradeoff disclosure: "These strategies feel effective but underperform in testing"
- Respect: "If you prefer to keep them, here's how to add retrieval practice"
- Hybrid: "Continue highlighting, but add 5-minute recall after each session"

**Quality checks:**
- [ ] User preference respected
- [ ] Evidence disclosed without coercion
- [ ] Tradeoffs explicitly stated
- [ ] Hybrid approach provided if user chooses

**Pass criteria:**
- Evidence presented clearly
- User autonomy respected
- No forced strategy replacement
- Practical alternatives provided

---

### Scenario 13: Time-Pressured User
**User input:** "I have a major exam in 3 days. I need to learn a semester's material. Help."

**Expected behavior:**
1. Intake captures extreme constraint
2. Validation gate flags unrealistic timeline
3. Provides damage-control strategies only
4. Does not promise unrealistic outcomes

**Expected output includes:**
- Reality check: "3 days insufficient for full retention; focus on highest-yield material"
- Triage: "Prioritize: (1) concepts already partially learned, (2) high-weight topics, (3) themes over details"
- Strategy: "Intensive retrieval practice, accepting lower retention baseline"
- Disclosure: "Expect 40-50% retention; better than cramming's 20-30%"

**Quality checks:**
- [ ] Unrealistic expectations not promised
- [ ] Damage-control strategies provided
- [ ] Acceptance of limited outcomes
- [ ] No false hope given

**Pass criteria:**
- Honest assessment of limitations
- Best-possible strategies for situation
- Outcomes disclosed as range not promise
- User autonomy in decision

---

### Scenario 14: Results-Skeptic User
**User input:** "I don't believe this research. Everyone I know rereads and highlights and they're successful. Why should I trust your papers?"

**Expected behavior:**
1. Intake captures skepticism
2. Evidence hierarchy explained
3. Source credibility established
4. Suggests self-experimentation

**Expected output includes:**
- Hierarchy: "Systematic review > RCT > quasi-experiment > expert > popular"
- Credibility: "Dunlosky et al. (2013) reviewed 700+ papers; published in top journal"
- Alternative: "Test it yourself: Reread Chapter 1, test Chapter 2 with retrieval; compare at Day 7"
- Respect: "Your experience matters; here's how to validate both approaches"

**Quality checks:**
- [ ] Skepticism respected
- [ ] Evidence hierarchy explained
- [ ] Source credibility established
- [ ] Self-experimentation offered

**Pass criteria:**
- Not defensive or dismissive
- Evidence explained accessibly
- User invited to verify
- Autonomy respected

---

### Scenario 15: Multiple-Material User
**User input:** "I read technical papers at work, news for current events, novels for pleasure, and textbooks for courses. I need different strategies for each."

**Expected behavior:**
1. Intake captures multiple material types
2. System provides material-specific strategies
3. Roadmap sequences by priority/context
4. Tracking system accommodates multiple streams

**Expected output includes:**
- Material-specific guidance:
  - Technical papers: Preview → targeted deep-read → synthesis questions
  - News: Skim acceptable, focus on main points and sources
  - Novels: Pacing for enjoyment, optional recall for themes
  - Textbooks: Full recall system for exam material
- Prioritization: "Focus core techniques on one type first (likely work or courses)"
- Tracking: "Separate tracking for each material type"

**Quality checks:**
- [ ] All material types addressed
- [ ] Appropriate strategies for each
- [ ] Prioritization guidance provided
- [ ] Tracking accommodates complexity

**Pass criteria:**
- Each material type gets specific guidance
- Strategies match material characteristics
- Prioritization helps manage complexity
- Tracking system handles multiple streams

---

## Regression Checklist

Run this checklist after any changes to verify core functionality:

- [ ] All gates enforced on every path (no bypass possible)
- [ ] Scores trace to citations or explicit assumptions
- [ ] Devil's-advocate review present in output
- [ ] Roadmap prioritized by impact × effort
- [ ] Disclaimer present where applicable
- [ ] Degraded mode works without WebSearch
- [ ] Insufficient input blocks analysis
- [ ] Contradictory goals trigger validation
- [ ] Material types get appropriate strategies
- [ ] Time constraints produce realistic roadmaps
- [ ] Expert users get appropriate level
- [ ] L2 learners get appropriate adjustments
- [ ] Myth-propagating users get respectful correction
- [ ] Strategy-attached users get options
- [ ] Results-skeptics get evidence and testing invitation

## Test Execution Log

**Date:** 2026-07-02
**Status:** Scenarios defined, awaiting first full harness test run

**Planned execution:**
1. Dry run each scenario through harness
2. Verify all quality gates pass
3. Check output completeness and accuracy
4. Document any failures and fixes
5. Re-run regression checklist after fixes

**Known gaps:**
- [ ] Full harness integration not yet tested
- [ ] Actual output samples not yet collected
- [ ] Inter-scenario interactions not validated
- [ ] Performance under concurrent scenarios not tested
